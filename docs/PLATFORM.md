# GitSplits Platform

GitSplits is the control plane an OSPO uses to run a dependency-weighted funding
program inside procurement. UiPath Maestro is the orchestrator in this repo.
The sponsor's accounts-payable rail is the system of record for the money.

```
Sponsor → Maestro Case → analysis → vendor master → approval → payout instruction → receipt
```

**What:** Annual retainers for projects and named maintainers, sized by dependency usage and criticality.
**Who buys it:** OSPO plus procurement. Maintainers are payees, not customers.
**How money moves:** ACH, wire, Open Collective, or Polar. A wallet rail runs only when the payee record asks for it.

The Farcaster bot, the `@gitsplits pay` chat, and the private-code-review TEE marketplace are retired. They are not on the roadmap.

## What the case already specifies

- Intake, repo analysis, verification, sanctions, tiered approval, allocation, payout, reconciliation.
- T0 only when the amount is a small renewal and `payee_onboarded` is true.
- A first payment routes to finance and compliance.
- Optional controller tools for a NEAR split registry and Ping Pay / HOT Pay when a payee selects that rail.

See `docs/HACKATHON.md` for the buyer, the tiers, and the commercial model.

## Next

1. **Sponsor portal** — open a Maestro case from this Next.js app.
2. **Dependency and CMDB criticality** — grade retainers by usage, not by commit share.
3. **AP-rail payouts as the default instruction** — ACH, wire, Open Collective, Polar, with receipt capture.
4. **Payee payment advice** — history tied to the case, suitable for the maintainer's tax filing.
5. **Multi-sponsor pooling** — one payout cycle, each sponsor's share attributed on the case.
