# Anti-Pattern: Shared Database Without Isolation

## The Mistake

Using a single database for multiple tenants without proper row-level security.

```sql
-- Dangerous: No tenant isolation
SELECT * FROM accounts WHERE balance > 10000;
-- Returns ALL accounts from ALL tenants
```

## Why It's Dangerous

1. **One bug = catastrophic data leak**
   - Forgot WHERE tenant_id = ? in one query
   - Exposed all customers from all tenants

2. **Compliance nightmare**
   - Cannot prove data isolation to regulators
   - One tenant's audit affects all tenants

3. **Noisy neighbor**
   - One tenant's heavy query slows everyone

## The Fix

At minimum, implement Row-Level Security:

```sql
-- PostgreSQL RLS
ALTER TABLE accounts ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON accounts
  USING (tenant_id = current_setting('app.current_tenant')::uuid);

-- Now queries automatically filter by tenant
SET app.current_tenant = 'tenant-123';
SELECT * FROM accounts WHERE balance > 10000;
-- Only returns tenant-123's accounts
```

## Related Pattern

See: [Multi-Tenant Banking](../patterns/multi-tenant-banking/)
