# Regulatory Audit Trail Pattern

Building complete transaction lineage that satisfies regulators and survives audits.

---

## Problem

The regulator calls. They want to know:
- Every action taken on customer account X in the last 2 years
- Who approved this transaction and when
- Why was this limit changed
- Complete chain of custody for this payment

Can you produce this in 24 hours?

---

## Context

- Regulated financial services (banking, payments, trading)
- Regulatory frameworks: SOX, MiFID II, GDPR Art 30, PCI DSS
- Internal audit requirements
- Fraud investigation support
- Customer dispute resolution

---

## Solution

Implement comprehensive audit logging that captures the 5 W's:
- **Who** performed the action
- **What** action was performed
- **When** it happened
- **Where** (system, IP, location)
- **Why** (business reason, authorization)

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                      Application Layer                          │
│                                                                 │
│   ┌──────────┐    ┌──────────┐    ┌──────────┐                │
│   │ Service  │    │ Service  │    │ Service  │                │
│   │    A     │    │    B     │    │    C     │                │
│   └────┬─────┘    └────┬─────┘    └────┬─────┘                │
│        │               │               │                       │
│        └───────────────┼───────────────┘                       │
│                        │                                        │
│                        ▼                                        │
│              ┌──────────────────┐                              │
│              │  Audit Logger    │                              │
│              │  (Centralized)   │                              │
│              └────────┬─────────┘                              │
└───────────────────────┼─────────────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Audit Event Stream                           │
│               (Kafka / Event Store / Queue)                     │
└───────────────────────┬─────────────────────────────────────────┘
                        │
          ┌─────────────┼─────────────┐
          ▼             ▼             ▼
   ┌────────────┐ ┌────────────┐ ┌────────────┐
   │  Hot Store │ │ Cold Store │ │  SIEM /    │
   │ (30 days)  │ │ (7 years)  │ │ Analytics  │
   │ PostgreSQL │ │    S3      │ │  Splunk    │
   └────────────┘ └────────────┘ └────────────┘
```

---

## Audit Event Structure

```json
{
  "auditId": "uuid",
  "timestamp": "2024-03-15T14:32:07.123456Z",

  "who": {
    "userId": "user-123",
    "userEmail": "agent@bank.com",
    "userRole": "CustomerServiceAgent",
    "impersonatedBy": null,
    "authMethod": "SSO",
    "sessionId": "session-456"
  },

  "what": {
    "action": "ACCOUNT_LIMIT_CHANGED",
    "resource": "Account",
    "resourceId": "account-789",
    "previousState": { "dailyLimit": 5000 },
    "newState": { "dailyLimit": 10000 },
    "delta": { "dailyLimit": "+5000" }
  },

  "when": {
    "timestamp": "2024-03-15T14:32:07.123456Z",
    "timezone": "Europe/Paris",
    "businessDate": "2024-03-15"
  },

  "where": {
    "service": "account-service",
    "version": "2.3.1",
    "environment": "production",
    "region": "eu-west-1",
    "ipAddress": "192.168.1.100",
    "userAgent": "InternalPortal/1.0",
    "requestId": "req-abc-123"
  },

  "why": {
    "reason": "Customer request via phone",
    "ticketId": "SUPPORT-4567",
    "authorization": {
      "policy": "limit-change-policy",
      "approvedBy": "supervisor-456",
      "approvalTimestamp": "2024-03-15T14:30:00Z"
    }
  },

  "context": {
    "correlationId": "flow-xyz",
    "customerId": "customer-111",
    "tenantId": "bank-a"
  }
}
```

---

## Key Requirements

### 1. Immutability

```
Audit logs must be immutable:
- Write-once storage (append-only)
- No UPDATE or DELETE operations
- Cryptographic chaining (optional, for tamper evidence)
- Separate from operational database
```

### 2. Completeness

```
Every significant action must be logged:
- User authentication (login, logout, failed attempts)
- Data access (read sensitive data)
- Data modification (create, update, delete)
- Configuration changes
- Permission changes
- Export/download operations
```

### 3. Non-Repudiation

```
Actor cannot deny performing action:
- Strong authentication (MFA)
- Session binding
- Timestamp from trusted source (NTP)
- Digital signatures (for high-value actions)
```

### 4. Retention

```
Retention periods by regulation:
- PCI DSS: 1 year readily available, 7 years archived
- SOX: 7 years
- MiFID II: 5-7 years
- GDPR: Duration of processing + legal requirements
- Internal: As defined by policy
```

---

## Implementation Patterns

### Synchronous Logging (Critical Actions)

```
For actions that must have audit trail before proceeding:

1. Begin transaction
2. Write audit log entry
3. Perform action
4. Commit transaction

If audit fails → action fails (safe)
```

### Asynchronous Logging (High Volume)

```
For high-volume, lower-criticality actions:

1. Perform action
2. Queue audit event
3. Background worker writes to audit store

Risk: Small window of potential loss
Mitigation: Persistent queue with acknowledgment
```

### Dual-Write Pattern

```
For critical + high-volume:

1. Write to local audit table (same transaction)
2. Async replicate to central audit store
3. Reconciliation job verifies completeness
```

---

## Query Patterns

### By Customer

```sql
-- All actions on a customer in date range
SELECT * FROM audit_log
WHERE context->>'customerId' = 'customer-111'
  AND timestamp BETWEEN '2024-01-01' AND '2024-03-31'
ORDER BY timestamp;
```

### By Actor

```sql
-- All actions by a user
SELECT * FROM audit_log
WHERE who->>'userId' = 'user-123'
ORDER BY timestamp DESC
LIMIT 1000;
```

### By Action Type

```sql
-- All limit changes requiring investigation
SELECT * FROM audit_log
WHERE what->>'action' = 'ACCOUNT_LIMIT_CHANGED'
  AND (what->'delta'->>'dailyLimit')::int > 50000
ORDER BY timestamp DESC;
```

---

## Regulatory Mapping

| Regulation | Key Requirements |
|------------|------------------|
| PCI DSS 10 | Track access to cardholder data, log all actions |
| SOX 404 | Internal controls evidence, change management |
| MiFID II | Transaction reporting, best execution proof |
| GDPR Art 30 | Records of processing activities |
| Basel III | Operational risk evidence |

---

## Checklist

- [ ] Audit events are immutable (verified)
- [ ] All sensitive data access is logged
- [ ] All data modifications are logged
- [ ] Actor identity is cryptographically verified
- [ ] Timestamps from trusted NTP source
- [ ] Retention policy implemented and tested
- [ ] Query performance acceptable for investigations
- [ ] Audit log backup and disaster recovery
- [ ] Access to audit logs is itself audited
- [ ] Regular audit log integrity verification
- [ ] Export capability for regulators

---

## Anti-Patterns

1. **Logging to same DB as data** → Can be modified together
2. **Insufficient detail** → "User changed something" is useless
3. **Missing actor on batch jobs** → "System" did it, but who triggered it?
4. **Logging PII unnecessarily** → Creates GDPR liability
5. **No log retention policy** → Either deleted too soon or kept forever

---

## Related Patterns

- [Compliance Event Sourcing](../compliance-event-sourcing/) — Events as audit trail
- [Multi-Tenant Banking](../multi-tenant-banking/) — Tenant-scoped audit trails
