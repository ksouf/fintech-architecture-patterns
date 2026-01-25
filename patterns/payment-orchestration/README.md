# Payment Orchestration Pattern

Coordinating multi-provider payment flows with intelligent routing, fallback, and retry mechanisms.

---

## Problem

You need to process payments reliably, but:
- Single payment providers have downtime
- Different providers have different success rates by region/card type
- Failed payments need intelligent retry without duplicate charges
- Customers expect instant feedback, but payments are async

## Context

- Multiple payment providers (Stripe, Adyen, Checkout.com, etc.)
- High transaction volume requiring reliability
- Regulatory requirements for transaction logging
- Need for provider-agnostic business logic

---

## Solution

Implement a Payment Orchestrator that:

1. **Abstracts provider details** — Business logic doesn't know about Stripe vs Adyen
2. **Routes intelligently** — Choose provider based on success rates, cost, region
3. **Handles failures gracefully** — Automatic fallback to secondary provider
4. **Ensures idempotency** — Same request = same result (no double charges)
5. **Maintains audit trail** — Every decision is logged for compliance

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Payment Service                          │
│  ┌─────────────┐    ┌──────────────┐    ┌─────────────────┐    │
│  │   Payment   │───▶│  Orchestrator │───▶│  Provider       │    │
│  │   Request   │    │              │    │  Router         │    │
│  └─────────────┘    └──────────────┘    └────────┬────────┘    │
│                            │                      │             │
│                            ▼                      ▼             │
│                     ┌──────────────┐    ┌─────────────────┐    │
│                     │  Idempotency │    │  Provider       │    │
│                     │  Store       │    │  Adapters       │    │
│                     └──────────────┘    └────────┬────────┘    │
│                                                  │             │
└──────────────────────────────────────────────────┼─────────────┘
                                                   │
                    ┌──────────────────────────────┼──────────────────────┐
                    │                              │                      │
                    ▼                              ▼                      ▼
             ┌──────────┐                   ┌──────────┐           ┌──────────┐
             │  Stripe  │                   │  Adyen   │           │ Checkout │
             └──────────┘                   └──────────┘           └──────────┘
```

---

## Key Components

### 1. Idempotency Store

```
IdempotencyKey = hash(merchant_id + order_id + amount + currency)

Before processing:
  1. Check if IdempotencyKey exists
  2. If exists AND completed → return cached result
  3. If exists AND in_progress → wait or reject
  4. If not exists → create entry, proceed
```

### 2. Provider Router

```
Route selection criteria:
  1. Provider health (circuit breaker status)
  2. Historical success rate for card type/region
  3. Cost optimization (interchange fees)
  4. Customer preference (saved payment methods)
  5. Regulatory requirements (data residency)
```

### 3. Retry Strategy

```
On failure:
  1. Check if retryable (network error vs. card declined)
  2. If retryable → exponential backoff with same provider
  3. If provider-level failure → failover to secondary
  4. Max 3 attempts total
  5. Log every attempt for audit
```

---

## Trade-offs

| Benefit | Cost |
|---------|------|
| High availability | Complexity of multi-provider integration |
| Optimized success rates | Need to maintain provider adapters |
| Vendor independence | More infrastructure to operate |
| Complete audit trail | Storage costs for logging |

---

## Implementation Considerations

### Idempotency Window
- How long to keep idempotency keys? (24h is common)
- What happens after expiry? (Allow re-submission)

### Circuit Breaker Thresholds
- Error rate threshold (e.g., 50% over 10 requests)
- Recovery time (e.g., 30 seconds)
- Half-open state testing

### Webhook Handling
- Providers send async status updates
- Must handle out-of-order delivery
- Must deduplicate webhooks

### Reconciliation
- Daily reconciliation between your records and provider
- Alert on discrepancies
- Automated dispute detection

---

## Regulatory Implications

| Regulation | Requirement |
|------------|-------------|
| PCI DSS | Never log full card numbers; use tokens |
| PSD2 (EU) | Strong Customer Authentication for certain transactions |
| Open Banking | Support for bank-initiated payments |
| GDPR | Right to deletion (but keep transaction records) |

---

## Checklist

- [ ] Idempotency implemented and tested
- [ ] At least 2 payment providers integrated
- [ ] Circuit breaker for each provider
- [ ] Retry logic with exponential backoff
- [ ] Webhook handlers for async updates
- [ ] Reconciliation process defined
- [ ] PCI DSS compliance verified
- [ ] Audit logging for all payment events
- [ ] Alerting for elevated failure rates
- [ ] Runbook for provider outages

---

## Related Patterns

- [Compliance Event Sourcing](../compliance-event-sourcing/) — For immutable audit trails
- [Regulatory Audit Trail](../regulatory-audit-trail/) — For complete transaction lineage
