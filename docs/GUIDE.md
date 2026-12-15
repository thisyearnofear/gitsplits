# GitSplits Guide

How a sponsor runs a funding case. The product is the Maestro case described in
`docs/HACKATHON.md` and `docs/maestro/case-definition.yaml`. Chat commands
(`@gitsplits pay …`) and the Farcaster bot are retired.

## Open a case

A sponsor submits a request by email, web form, or Slack. Intake captures:

- sponsor id and email
- repository URL
- amount (USD)
- why this repo is on the funding list

The case then:

1. Analyzes the repo and recommends a retainer allocation.
2. Checks which maintainers are already verified.
3. Looks up the vendor master (`payee_onboarded`).
4. Screens sanctions and routes approvers.
5. Records the allocation and issues a payout instruction.
6. Files the receipt on the case.

## Approval tiers

| Tier | When | Who signs |
|---|---|---|
| T0 | Renewal ≤ $500, payee already onboarded, no risk flags | Nobody new |
| T1 | $501–$5,000, payee onboarded | Finance |
| T2 | $5,001–$25,000, a warning flag, or any first payment | Finance and compliance |
| T3 | Over $25,000, high criticality, or a blocker flag | Finance, compliance, and an exec sponsor |

A first payment to someone not in the vendor master is always T2 or higher.
That step is beneficiary onboarding: tax form, sanctions, payment instructions.

## Rails

Default instruction is the sponsor's existing AP rail: ACH, wire, Open Collective, or Polar.

If the payee record already requests a wallet, the controller can execute the optional NEAR / Ping Pay / HOT Pay path and attach that receipt to the same case.

## Where to look

| Need | Doc |
|---|---|
| Why this product, who buys it | `docs/HACKATHON.md` |
| Wire the case into UiPath | `docs/MAESTRO.md` |
| Stage-by-stage spec | `docs/maestro/case-definition.yaml` |
| Run the controller locally | `README.md` quick start |
