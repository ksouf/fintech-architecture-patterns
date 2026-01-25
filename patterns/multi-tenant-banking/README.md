# Multi-Tenant Banking Pattern

Safely isolating customer data in Banking-as-a-Service (BaaS) platforms.

---

## Problem

You're building a BaaS platform where multiple businesses (tenants) share infrastructure:

- Bank A's customers must never see Bank B's data
- A bug in Bank A's integration shouldn't affect Bank B
- Regulators require provable data isolation
- You need to scale efficiently (not N separate deployments)

---

## Context

- Banking-as-a-Service or embedded finance platform
- Multiple tenants (neobanks, fintechs) on shared infrastructure
- Strict regulatory requirements for data isolation
- Need for tenant-specific customization
- Cost efficiency through shared resources

---

## Solution

Implement layered isolation with defense in depth:

```
┌─────────────────────────────────────────────────────────────────┐
│                    Layer 1: API Gateway                         │
│         Tenant identification, rate limiting, routing           │
└─────────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│                 Layer 2: Application Context                    │
│        Tenant context propagation, permission enforcement       │
└─────────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│                  Layer 3: Data Isolation                        │
│    Schema separation, row-level security, encryption keys       │
└─────────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│                 Layer 4: Infrastructure                         │
│      Network isolation, separate secrets, audit logging         │
└─────────────────────────────────────────────────────────────────┘
```

---

## Isolation Models

### Model A: Shared Database, Tenant Column

```sql
CREATE TABLE accounts (
  id UUID PRIMARY KEY,
  tenant_id UUID NOT NULL,  -- Every table has this
  account_number VARCHAR(20),
  balance DECIMAL(15,2),
  ...
);

-- Row-Level Security
CREATE POLICY tenant_isolation ON accounts
  USING (tenant_id = current_setting('app.current_tenant')::uuid);
```

**Pros:** Simple, cost-effective
**Cons:** One misconfigured query = data leak
**Use when:** Lower regulatory burden, cost-sensitive

### Model B: Schema Per Tenant

```sql
-- Tenant A
CREATE SCHEMA tenant_a;
CREATE TABLE tenant_a.accounts (...);

-- Tenant B
CREATE SCHEMA tenant_b;
CREATE TABLE tenant_b.accounts (...);
```

**Pros:** Stronger isolation, easier to reason about
**Cons:** Schema migrations across all tenants, connection pooling complexity
**Use when:** Medium regulatory requirements

### Model C: Database Per Tenant

```
┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│  Tenant A   │  │  Tenant B   │  │  Tenant C   │
│  Database   │  │  Database   │  │  Database   │
└─────────────┘  └─────────────┘  └─────────────┘
```

**Pros:** Maximum isolation, easy compliance proof
**Cons:** Expensive, operational overhead
**Use when:** High-value tenants, strict regulatory requirements

---

## Implementation Components

### 1. Tenant Context

```
Every request must establish tenant context:

1. Extract tenant from JWT/API key
2. Validate tenant is active
3. Set tenant context for entire request
4. Log tenant ID with every action

// Middleware example
function tenantMiddleware(req, res, next) {
  const tenantId = extractTenant(req);
  if (!tenantId) return res.status(401).send('Tenant required');

  // Set for database queries
  db.query("SET app.current_tenant = $1", [tenantId]);

  // Set for logging
  req.tenantId = tenantId;
  logger.setContext({ tenantId });

  next();
}
```

### 2. Encryption Key Isolation

```
Each tenant has separate encryption keys:

tenant_a_data_key → encrypts tenant A's sensitive data
tenant_b_data_key → encrypts tenant B's sensitive data

Benefits:
- Tenant offboarding = delete their key (crypto-shredding)
- Key rotation per tenant
- One compromised key doesn't affect others
```

### 3. Network Isolation

```
┌─────────────────────────────────────────┐
│             Shared Services             │
│  (API Gateway, Auth, Rate Limiting)     │
└─────────────────────────────────────────┘
                    │
        ┌───────────┴───────────┐
        ▼                       ▼
┌───────────────┐       ┌───────────────┐
│   Tenant A    │       │   Tenant B    │
│   VPC/Subnet  │       │   VPC/Subnet  │
│               │       │               │
│  ┌─────────┐  │       │  ┌─────────┐  │
│  │ Workers │  │       │  │ Workers │  │
│  └─────────┘  │       │  └─────────┘  │
│  ┌─────────┐  │       │  ┌─────────┐  │
│  │   DB    │  │       │  │   DB    │  │
│  └─────────┘  │       │  └─────────┘  │
└───────────────┘       └───────────────┘
```

---

## Trade-offs by Model

| Aspect | Shared DB | Schema/Tenant | DB/Tenant |
|--------|-----------|---------------|-----------|
| Isolation strength | Low | Medium | High |
| Cost efficiency | High | Medium | Low |
| Operational complexity | Low | Medium | High |
| Compliance proof | Hard | Medium | Easy |
| Tenant customization | Limited | Moderate | Full |
| Onboarding speed | Fast | Medium | Slow |

---

## Regulatory Considerations

| Requirement | Implementation |
|-------------|----------------|
| Data residency | Database/tenant with regional deployment |
| Audit trail | Tenant ID in every log entry |
| Right to deletion | Crypto-shredding with tenant keys |
| Data portability | Export API scoped to tenant |
| Breach notification | Tenant-aware incident detection |

---

## Checklist

- [ ] Tenant identification at API gateway
- [ ] Tenant context propagated through all layers
- [ ] Row-level security (if shared DB)
- [ ] Tenant ID in all log entries
- [ ] Separate encryption keys per tenant
- [ ] Tenant-scoped rate limiting
- [ ] Cross-tenant query prevention (tested)
- [ ] Tenant offboarding procedure documented
- [ ] Data residency compliance verified
- [ ] Penetration test for tenant isolation

---

## Common Mistakes

1. **Forgetting tenant filter in one query** → Data leak
2. **Shared cache without tenant key** → Data leak
3. **Background jobs without tenant context** → Wrong tenant affected
4. **Error messages exposing other tenant data** → Information disclosure
5. **Logs without tenant ID** → Impossible to audit

---

## Related Patterns

- [Compliance Event Sourcing](../compliance-event-sourcing/) — Tenant-aware audit trails
- [Regulatory Audit Trail](../regulatory-audit-trail/) — Per-tenant compliance reporting
