# Fintech Architecture Patterns

Battle-tested architecture patterns for building regulated financial systems.

Distilled from 17 years of building payment systems, trading platforms, and fintech scale-ups at BNP Paribas, Société Générale, Crédit Agricole, and startups across Europe and the Middle East.

---

## Patterns

### Core Patterns

| Pattern | Description | Regulations |
|---------|-------------|-------------|
| [Payment Orchestration](./patterns/payment-orchestration/) | Coordinating multi-provider payment flows with fallback and retry | PCI DSS, PSD2 |
| [Compliance Event Sourcing](./patterns/compliance-event-sourcing/) | Immutable audit trails for regulatory reporting | GDPR, SOX, MiFID II |
| [Multi-Tenant Banking](./patterns/multi-tenant-banking/) | Isolating customer data in BaaS platforms | Data residency, GDPR |
| [Regulatory Audit Trail](./patterns/regulatory-audit-trail/) | Complete transaction lineage for regulators | All |

### Coming Soon

- Fraud Detection Pipeline
- KYC/AML Integration
- Real-Time Balance Management
- Cross-Border Payment Routing

---

## Anti-Patterns

Common mistakes I've seen (and made) in fintech systems:

| Anti-Pattern | Why It's Dangerous |
|--------------|-------------------|
| [Shared Database for Tenants](./anti-patterns/shared-database.md) | One breach exposes all customers |
| [Synchronous Payment Processing](./anti-patterns/sync-payments.md) | Timeout = lost transaction = angry customer |
| [Audit Logs as Afterthought](./anti-patterns/audit-afterthought.md) | Regulators will find gaps |
| [Homegrown Encryption](./anti-patterns/homegrown-crypto.md) | You will get it wrong |

---

## How to Use This Repository

### For CTOs & Architects
Use these patterns as starting points for architectural discussions. Each pattern includes:
- Problem context
- Solution overview
- Trade-offs
- Implementation considerations
- Regulatory implications

### For Engineers
Each pattern includes diagrams and pseudocode. Adapt to your stack and context.

### For Due Diligence
Reference these patterns when evaluating fintech technical architecture.

---

## Pattern Template

Each pattern follows this structure:

```
patterns/[pattern-name]/
├── README.md           # Full pattern documentation
├── diagram.md          # Mermaid diagrams
├── implementation.md   # Pseudocode and considerations
└── checklist.md        # Validation checklist
```

---

## Contributing

Found a pattern missing? Have a war story to share?

- Open an issue to discuss new patterns
- PRs welcome for improvements and corrections
- Share your anonymized case studies

---

## About

Created by **[Khaled Souf](https://ksouf.com)** — Fractional CTO for Fintech.

I help fintech founders build systems that scale and pass regulatory scrutiny.

[![Book a Discovery Call](https://img.shields.io/badge/Book%20a%20Discovery%20Call-4285F4?style=for-the-badge)](https://cal.com/khaled-souf-wthqet)

---

## Related Resources

- [Fintech CTO Checklist](https://github.com/ksouf/fintech-cto-checklist) — Pre-seed to Series A readiness
- [DDD Europe Workshop](https://github.com/ksouf/dddeu22-let-me-be-free-typescript) — Domain-Driven Design in practice

---

## License

MIT — Use freely, attribution appreciated.

---

*"The best architecture is the one that lets you sleep at night — especially when you're processing other people's money."*
