# Compliance Event Sourcing Pattern

Building immutable audit trails that satisfy regulators and enable powerful debugging.

---

## Problem

Regulators ask: "Show me exactly what happened to this transaction at 14:32:07 on March 15th."

Traditional CRUD databases can't answer this because:
- Updates overwrite previous state
- Deletes remove evidence
- No record of who changed what and why

---

## Context

- Regulated environment (banking, payments, trading)
- Audit requirements (SOX, MiFID II, GDPR Article 30)
- Need for complete transaction history
- Debugging production issues requires time-travel

---

## Solution

Store every state change as an immutable event. Current state is derived by replaying events.

### Core Principle

```
Traditional: Store current state, lose history
Event Sourcing: Store all events, derive current state

Account Balance (Traditional):
  balance = 1000  ← That's all you know

Account Balance (Event Sourced):
  Event 1: AccountOpened(amount=0)
  Event 2: MoneyDeposited(amount=500)
  Event 3: MoneyDeposited(amount=700)
  Event 4: MoneyWithdrawn(amount=200)
  Current balance = replay(events) = 1000
```

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         Command Side                            │
│  ┌─────────────┐    ┌──────────────┐    ┌─────────────────┐    │
│  │   Command   │───▶│   Aggregate  │───▶│   Event Store   │    │
│  │   Handler   │    │   (Domain)   │    │   (Immutable)   │    │
│  └─────────────┘    └──────────────┘    └────────┬────────┘    │
│                                                   │             │
└───────────────────────────────────────────────────┼─────────────┘
                                                    │
                                                    ▼ Events
┌───────────────────────────────────────────────────┴─────────────┐
│                         Query Side                              │
│  ┌─────────────┐    ┌──────────────┐    ┌─────────────────┐    │
│  │   Event     │───▶│  Projections │───▶│   Read Models   │    │
│  │   Consumer  │    │              │    │   (Queryable)   │    │
│  └─────────────┘    └──────────────┘    └─────────────────┘    │
│                                                                 │
│  Projections:                                                   │
│  - Current balance view                                         │
│  - Transaction history view                                     │
│  - Compliance audit view                                        │
│  - Fraud detection view                                         │
└─────────────────────────────────────────────────────────────────┘
```

---

## Event Structure

```json
{
  "eventId": "uuid",
  "eventType": "MoneyTransferred",
  "aggregateId": "account-123",
  "aggregateType": "Account",
  "version": 42,
  "timestamp": "2024-03-15T14:32:07.123Z",
  "payload": {
    "fromAccount": "account-123",
    "toAccount": "account-456",
    "amount": 500.00,
    "currency": "EUR",
    "reference": "Invoice #1234"
  },
  "metadata": {
    "correlationId": "request-789",
    "causationId": "event-41",
    "userId": "user-abc",
    "ipAddress": "192.168.1.1",
    "userAgent": "Mozilla/5.0..."
  }
}
```

---

## Key Components

### 1. Event Store

```
Requirements:
- Append-only (no updates, no deletes)
- Ordered per aggregate
- Global ordering for projections
- Optimistic concurrency (version check)

Technologies:
- EventStoreDB (purpose-built)
- PostgreSQL with append-only table
- Kafka (with careful design)
```

### 2. Aggregates

```
Aggregate responsibilities:
1. Validate commands against business rules
2. Emit events (not mutate state directly)
3. Rebuild state from events

Example:
  Command: WithdrawMoney(amount=200)

  Validation:
    - Is account active?
    - Sufficient balance?
    - Within daily limit?

  If valid → emit MoneyWithdrawn event
  If invalid → reject command with reason
```

### 3. Projections

```
Projection = Event → Read Model transformation

Examples:
  - AccountBalanceProjection: Sum all deposits/withdrawals
  - TransactionHistoryProjection: List of transactions
  - AuditLogProjection: Who did what when (for regulators)
  - FraudScoreProjection: Real-time risk calculation
```

---

## Compliance Benefits

| Requirement | How Event Sourcing Helps |
|-------------|--------------------------|
| Complete audit trail | Every change is an immutable event |
| Point-in-time queries | Replay events up to any timestamp |
| Tamper evidence | Append-only store; changes are detectable |
| Data lineage | Metadata tracks who/what/when/why |
| Retention policies | Events can be archived, not deleted |

---

## Trade-offs

| Benefit | Cost |
|---------|------|
| Complete history | Storage grows over time |
| Time-travel debugging | Eventual consistency (read models lag) |
| Flexible projections | More complex than CRUD |
| Audit compliance | Learning curve for team |

---

## Implementation Considerations

### Event Versioning
Events are forever. When schema changes:
- Add new fields as optional
- Create new event types (v2)
- Write upcasters to transform old → new

### Snapshots
For aggregates with many events:
- Periodically save current state
- Replay only from last snapshot
- Balance snapshot frequency vs storage

### GDPR Right to Erasure
Events are immutable, but GDPR requires deletion. Solutions:
- Crypto-shredding: Encrypt PII, delete key
- Pseudonymization: Replace PII with tokens
- Separate PII store with references

### Idempotent Projections
Events may be replayed (recovery, new projections):
- Projections must handle duplicates
- Use event ID for deduplication

---

## Checklist

- [ ] Event store is append-only (verified)
- [ ] Events include correlation/causation IDs
- [ ] Events include actor (user/system) identity
- [ ] Event schema versioning strategy defined
- [ ] Snapshot strategy for long-lived aggregates
- [ ] GDPR compliance approach documented
- [ ] Projections are idempotent
- [ ] Event retention policy defined
- [ ] Disaster recovery tested (replay all events)
- [ ] Monitoring for projection lag

---

## Related Patterns

- [Regulatory Audit Trail](../regulatory-audit-trail/) — Specialized for regulator reporting
- [Payment Orchestration](../payment-orchestration/) — Uses events for payment state
