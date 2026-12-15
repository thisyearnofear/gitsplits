# GitSplits — UiPath AgentHack 2026 Submission

> **Track 1: UiPath Maestro Case**
> *The control plane for an enterprise open-source funding program*

---

## The product

GitSplits is the control plane an Open Source Program Office uses to run a
dependency-weighted funding program inside procurement. A sponsor's request
becomes a case: what to fund, who gets paid, which approvers must sign, whether
the payee is already in the vendor master, and the audit export finance will
file.

**UiPath Maestro is the orchestrator in this submission.** The product is the
case, the policy, and the audit trail. The sponsor's existing accounts-payable
rail is the system of record for the money: ACH, wire, Open Collective, or
Polar. A wallet payout runs only when the payee record already asks for one.
The Farcaster bot and the `@gitsplits pay` chat surface are retired. They are
not part of this submission.

What a case funds is a **project or a named maintainer, for a term** (typically
a year), sized by how heavily the sponsor depends on the repo and how critical
that repo is. Commit history is evidence the analysis stage can flag. It is
not the allocation.

## The problem

Companies that consume open source already know they should pay for it. The
[Open Source Pledge](https://opensourcepledge.com/members/) has recorded
**$9.2M** paid to maintainers since launch and **$4.6M** in the past year.
Sentry's January 2026 cycle put **$375k of a $750k** budget through
[thanks.dev](https://blog.sentry.io/another-year-another-750-000-to-open-source-maintainers/),
which disburses from the dependency tree, plus foundation checks. The
[Open Source Endowment](https://opensourcepledge.com/blog/welcoming-the-open-source-endowment/)
launched in February 2026 as a long-term pool beside those direct payments.

The machinery those companies use stops at the easy case:

| What exists | What it does | What a regulated OSPO still does by hand |
|---|---|---|
| **Open Source Pledge** | A public norm. Members blog their $/developer. | No case file, no sanctions step, no approval matrix. |
| **thanks.dev** | Dependency-weighted disbursement. Sentry calls it the easy button. | No vendor master, no tiered approval, no audit export a bank will sign. |
| **Sonar / Tidelift** | Sonar agreed to acquire Tidelift on 17 Dec 2024. The product pays maintainers to follow secure-development practices and sells that assurance. | Covers popular packages under a security contract. It does not fund one firm's actual tree. |
| **GitHub Sponsors** | Pay-per-account. Sentry's 2026 write-up describes it as mothballed: no Universe announcements, no new feature work. | No dependency-graph awareness, no procurement workflow. |
| **Open Collective and foundations** | Project-level and foundation checks (Django, Rust Foundation, NumFOCUS, PostgreSQL in Sentry's 2026 list). | Manual selection, spreadsheets, email. |

The blockers are operational:

- **Finance and compliance have no case.** Paying a new maintainer in another
  jurisdiction needs a vendor record, a tax form, sanctions screening, and an
  audit trail with the same posture as a vendor invoice. That work is email.
- **The funding unit is a retainer, and the inputs are messy.** Usage comes
  from the dependency graph. Criticality comes from the CMDB. Maintainer
  identity is fuzzy: bots inflate commits, review and release work is
  invisible, and a new payee has no vendor record yet. A spreadsheet cannot
  turn those inputs into a recommendation finance will approve.
- **Approvals depend on amount, criticality, and whether the payee is new.**
  A renewal to someone already on file and a first payment to a stranger are
  different cases, even at the same dollar amount.
- **Exceptions are the norm.** Payouts fail. Maintainers dispute an
  allocation. Screening hits. Real funding programs are exception-heavy.

That is a Maestro case: stages, handoffs between agents and people, humans
accountable for high-impact decisions, agents running the rest.

## The persona

**Maya, Director of Open Source Program Office (OSPO) at a Fortune 500 fintech.**
Comparable real-world OSPOs: Bloomberg, JPMorgan Chase, Capital One, Goldman Sachs, GitHub itself.

- Has a board mandate to fund the top dependencies of the core platform — `tokio`, `serde`, `ring`, `axios`, `pino` — as annual retainers sized by usage and criticality.
- Reports quarterly to Finance, Legal, and Risk on what was funded, to whom, and why.
- Has a budget and no operational machinery. Every request is a bespoke procurement thread.
- Needs the same audit posture as a vendor invoice: vendor master, sanctions, approver, payment advice. A wallet is available only when the payee record requests that rail.

**Concrete pain Maya brought to us:**

> "Last quarter I funded eight projects. It took 47 days from request to first
> payment. Most of that time was finance and compliance bouncing emails. The
> analysis took 90 seconds. The wire transfers took 24 hours. The wait was
> entirely orchestration."

GitSplits turns that cycle into one case template. A **renewal to a payee
already in the vendor master** can clear on the fast tier. A **first payment
to a new payee** is an onboarding case with a human, because beneficiary setup
is where the 47 days actually go. A **$50,000 retainer** goes through finance,
compliance, and an exec sponsor, and closes with an audit export.

## The solution in one sentence

A sponsor's funding request becomes a UiPath Maestro Case that sizes a
retainer from dependency usage and criticality, checks whether the payee is
onboarded, runs sanctions screening and tiered approval, issues a payout
instruction on the sponsor's AP rail, and files the reconciliation — with
every step logged for audit.

## Autonomy profile — agents where appropriate, humans where it matters

The Approval Routing Agent picks one of four tiers. Dollar amount is one
input. Payee status and risk flags move a case up a tier on their own.

| Tier | Trigger | Approvers needed | Typical outcome |
|---|---|---|---|
| **T0 · renewal** | ≤ $500, payee already in the vendor master, sanctions clear, no risk flags | **None** | Renewal completes without a new human approval |
| **T1 · finance only** | $501–$5,000, payee onboarded, no warning flags | 1 finance signature (24h SLA) | Same-day completion |
| **T2 · finance + compliance** | $5,001–$25,000, or any warning flag, or a **first payment** to a payee not yet in the vendor master | 2 approvers in parallel | 1–2 day completion, including beneficiary onboarding |
| **T3 · finance + compliance + exec** | > $25,000, high-criticality repo, or any blocker flag | 3 approvers in chain | Multi-day, board-grade audit export |

**Always human, regardless of tier:**

- Any sanctions screening hit (`compliance_blocked`)
- Any first payment to a payee who is not yet in the vendor master (lands in T2 even under $500)
- Any maintainer dispute (`dispute_raised`)
- Any payout that fails the retry budget (`payout_failed`)

`docs/maestro/case-definition.yaml` wires that gate. Auto-approve runs only when
`autonomy_tier == "T0"` and `payee_onboarded == true` and sanctions are clear.
`lookup_vendor_master` sets `payee_onboarded` before the routing agent runs,
and a false value forces T2.

Consumer Sponsors and Open Collective data (most public donations under
$1,000) describes a different population. Maya's book is annual retainers.
Human time goes to new payees and to T3, not to every renewal.

## Why this maps to Track 1 (Maestro Case)

The hackathon brief calls out "dynamic, exception-heavy work that moves through
stages, involves handoffs between agents, robots, and people, and keeps humans
in charge at key decision points."

| Brief calls for... | We deliver... |
|---|---|
| Dynamic stages | 7 stages with conditional transitions on amount, risk flags, verification, and (per the policy above) payee onboarding state |
| Handoffs between agents, robots, people | UiPath Agent Builder agents + LangChain external agent + Action Center humans + the GitSplits controller as the tool plane |
| Humans in charge at key decision points | Action Center tasks for Finance, Compliance, Disputes, and Payout Recovery. First-time payees always land on a human. |
| Exception-heavy work | 5 exception lanes: malformed intake, no payable maintainers, compliance blocks, payout failures, disputes |
| Real-world business problem | Running an OSS funding program through procurement is a board-level operating problem. The norm exists. The control plane does not. |

A BPMN process (Track 2) is the wrong fit: verification timing, disputes, and
payout retries are unpredictable. Test Cloud (Track 3) is not the primary
lens. The test approach validates the AI-backed stages in passing.

## How we hit each judging criterion

### Business Impact & Adoption Potential

- The pain is specific: Pledge members and thanks.dev users can pay, and a regulated OSPO still runs the program in spreadsheets and Slack. GitSplits is the case layer between a dependency graph and accounts payable.
- Buyer: OSPO plus procurement. Land with a Pledge member that has outgrown a spreadsheet, or a fintech OSPO whose vendor-master rules rule out a consumer disbursement button.
- Commercial model: an annual fee to run the program (intake, screening, approval tiers, audit export). A take-rate only if GitSplits operates disbursement. Maintainers are not the customer.
- The controller in this repo can already execute an optional on-chain rail (NEAR splits, Ping Pay, HOT Pay) and attach a TEE-signed attestation. In the product those are a payee-selected rail and an extra evidence artifact. The case's system of record is the payout instruction and the receipt on the sponsor's AP rail.

### Platform Usage

- **Maestro Case** is the orchestration backbone, not a screenshot.
- **Two Agent Builder agents** handle intake triage and approval routing.
- **Twelve API Workflows** auto-import from the OpenAPI spec; integration-service stubs cover email, sanctions, sponsor notifications, and receipt verification.
- **Action Center** owns every human decision.

### Technical Execution, Feasibility & Versatility

- Typed `/v1` REST adapter with Zod validation returns field-level errors to Maestro.
- Payout retry policy with an explicit `payout_failed` exception lane.
- Parallel sub-case for maintainers who still need identity verification, with an SLA-bounded wait.
- The reconciliation stage binds the payout receipt to the case. A TEE signature can sit on that timeline as additional evidence. The artifact finance files is the case export: who was paid, on which rail, under which approval.

### Completeness of Delivery

- Public MIT-licensed repo with README, MAESTRO.md, ARCHITECTURE.md, and this file.
- Working backend (`packages/controller-phala`) and external agent (`packages/insight-agent`) with smoke-tested endpoints.
- Maestro specs in `docs/maestro/*.yaml` that translate onto Studio Web screens.

### Creativity & Innovation

- One case coordinates a UiPath routing agent, an external LangChain reasoning agent, and a dependency-and-criticality recommendation, then stops at a procurement gate.
- Allocation starts from usage and criticality. The agent flags bot inflation, concentration, and missing review credit for a human to accept or override.
- Default payout task is an instruction to the sponsor's AP rail. The on-chain tools in the controller run when the payee record selects that rail.

### Presentation

- 5-minute video walks one case from intake to reconciliation, with on-camera Claude Code usage.
- Another developer can clone, follow MAESTRO.md, and reproduce the wire-up.

### Coding Agents Bonus (UiPath for Coding Agents)

- Artifacts in `packages/controller-phala/src/http/v1/`, `packages/insight-agent/`, and `docs/maestro/*.yaml` were scaffolded by Claude Code (Opus 4.7).
- The demo video shows Claude Code generating one of these artifacts live.

## What's in this repo for the judges

1. **`README.md`** — Track positioning, components, coding-agent disclosure, quick start.
2. **`docs/MAESTRO.md`** — Wire-up from a fresh UiPath tenant to a running case.
3. **`docs/maestro/case-definition.yaml`** — The case, including the vendor-master gate on T0.
4. **`docs/maestro/api-workflows.yaml`** — Every API workflow, grouped by source.
5. **`docs/maestro/agent-builder-agents.yaml`** — The two native UiPath agents.
6. **`packages/controller-phala/openapi.yaml`** — Import once, get 12 API workflows.
7. **`packages/insight-agent/`** — Python LangChain agent (external framework).
8. **`packages/controller-phala/src/http/v1/`** — Typed REST adapter.
9. **`src/app/orchestration/page.tsx`** — Visual demo surface.

Farcaster, Neynar, and the natural-language pay commands are retired. The
case in `docs/maestro/` is the submission.

## What we'd build next

- **Sponsor portal** — Intake UI that opens a Maestro case, replacing the demo's curl invocation. The case already requires `payee_onboarded` for T0; the portal is where a sponsor files the request and where a new payee completes vendor setup.
- **Dependency and CMDB criticality** — `lookup_repo_criticality` backed by the sponsor's dependency graph, so the routing agent grades retainers by usage and criticality.
- **AP-rail payouts as the default** — ACH, wire, Open Collective, and Polar instructions, with receipt capture. The existing NEAR / Ping Pay / HOT Pay tools stay as the optional rail.
- **Payment advice for maintainers** — History tied to the case, in a form that supports their tax filing.
- **Multi-sponsor pooling** — One payout cycle funded by N sponsors, with each sponsor's share attributed on the case.
