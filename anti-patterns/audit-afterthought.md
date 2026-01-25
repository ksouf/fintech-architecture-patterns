# Anti-Pattern: Audit Logs as Afterthought

## The Mistake

Adding audit logging after the system is built, as a compliance checkbox.

```javascript
// Typical afterthought approach
function updateAccountLimit(accountId, newLimit) {
  db.update('accounts', { limit: newLimit }, { id: accountId });

  // Added later: "Oh, we need audit logs"
  logger.info(`Limit updated for ${accountId}`);
}
```

## Why It's Dangerous

1. **Incomplete Information**
   - Who made the change? Unknown
   - What was the previous value? Unknown
   - Why was it changed? Unknown

2. **Inconsistent Coverage**
   - Some endpoints logged, others not
   - Background jobs often missed
   - Edge cases forgotten

3. **Easy to Bypass**
   - Direct database access skips logs
   - Bulk operations not captured

4. **Wrong Storage**
   - Same database as data (can be modified)
   - Deleted when data is deleted

## The Fix

Design audit logging into the architecture from day one:

```javascript
// Better: Audit-first design
function updateAccountLimit(accountId, newLimit, context) {
  const previousState = db.get('accounts', accountId);

  // Audit BEFORE the action (fail-safe)
  await auditLog.write({
    action: 'ACCOUNT_LIMIT_CHANGE',
    resourceId: accountId,
    previousState: { limit: previousState.limit },
    newState: { limit: newLimit },
    actor: context.user,
    reason: context.reason,
    authorization: context.approvalId
  });

  db.update('accounts', { limit: newLimit }, { id: accountId });
}
```

## Related Pattern

See: [Regulatory Audit Trail](../patterns/regulatory-audit-trail/)
