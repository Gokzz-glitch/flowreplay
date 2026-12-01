# FlowReplay | Simulated 40-judge review

**Basis:** an AI simulation using 40 roles across eight groups, not an external panel, independent votes, a scored competition result, or organizer approval.

| Roles | Review group | Rejection question |
|---|---|---|
| 1–5 | User need | Is there a specific operator and a painful repeated task? |
| 6–10 | Market | Would an existing product or a spreadsheet do this well enough? |
| 11–15 | Technical design | Is the core result reproducible, with uncertain inputs handled explicitly? |
| 16–20 | Data quality | Are rights, representative data and holdouts documented? |
| 21–25 | Evaluation | Could a negative result be seen, or does the benchmark only support the pitch? |
| 26–30 | Safety and trust | Could a suggested result cause harm, data exposure or an unintended action? |
| 31–35 | Demo and delivery | Can a judge independently reproduce the important workflow? |
| 36–40 | Rules and claims | Do event rules and independent evidence support the claims? |

## Round 1: Reject original concept as submitted

A trace diff looks like a Promptfoo or n8n feature; a curated capture could fake the behavior; supposed release gating is unconvincing if mocks can write.

## Correction made to the plan

Require a held-out, judge-supplied synthetic fixture in the sandbox, call out the first policy-relevant step, persist a reproducible run receipt, and instrument side-effect attempts. Keep the UI from claiming capture-only comparisons are executed replays.

See the revised [MVP](MVP.md), [tests](TEST-PLAN.md) and [demo](DEMO.md).

## Round 2: Revised plan, conditional green light to test only

Catch all seeded critical failures, report false blocks on harmless controls, and assert zero live side effects. A corrected version must clear the identical suite. Report baseline versus review time, not a guarantee of all regressions being caught.

Do not mark finalist-ready until this is measured, unfavorable outcomes are shown, and the repository, live demo, and pitch agree. See the [deliverables](DELIVERABLES.md). No code, product or demo was tested as part of this review.
