# FlowReplay roadmap

**Current state: planned, not implemented.** Role names below are suggestions, not assignments. Deliverable status is tracked in [DELIVERABLES.md](DELIVERABLES.md).

## Goal and scope
A plausible final answer can mask a wrong tool call, skipped approval, or duplicate action. Teams need the first meaningful difference with reproducible inputs.

**MVP:** One synthetic invoice-triage n8n workflow with three versions: baseline, intentionally faulty routing, and corrected. Compare sanitized, independently captured execution traces using the same case and mock tool responses. Show the first policy-relevant difference by step and an explanation. Judge opens a no-login browser demo with bundled synthetic examples. Support only the documented trace format.

## Milestones and exit gates

### M0 · Hold for Rack It Up [current]
**Proposed owner:** project lead. Read the official final brief and confirm entry choice, tool rules, and build-window start. No entry source, workflow exports, executable tests or fixtures before Dec 11, 2026, 6 p.m. IST; use fresh implementation history.

**Exit:** written scope decision, constraints confirmed, and a named owner for implementation and QA.

### M1 · First end-to-end slice
**Proposed owner:** builder. Capture one good and one faulty trace from an isolated invoice-triage workflow using the same synthetic input. Display the first policy-relevant routing difference.

**Exit:** a teammate can reproduce the first slice, including one failure case, from documented steps.

### M2 · Baseline and held-out evaluation
**Proposed owner:** QA/data reviewer. Validate the 20-case suite; compare against final-output-only evaluation and a human reading execution logs. Distinguish replay from capture-only comparison; record zero live side effects.

**Exit gate:** Catch all seeded critical failures, report false blocks on harmless controls, and assert zero live side effects. A corrected version must clear the identical suite. Report baseline versus review time, not a guarantee of all regressions being caught.

### M3 · Demo package and release review
**Proposed owner:** release/demo lead. Verify the signed-out demo, exact public entry revision, and video within three minutes. Aim for review by Dec 13, 3 p.m. IST; do not submit without authorization.

**Exit:** exact revision, observed QA, limitations, and deliverables agree. An organizer receipt is a separate item, not implied by release readiness.

## Decisions to record
- **In scope:** one end-to-end use case in the [MVP](MVP.md).
- **Hard boundary:** No live connectors or arbitrary workflow execution.
- **Open:** who owns each milestone, data access, and the smallest stack that can meet M1.
- **Pause if:** M0 cannot clear, the baseline is not reproducible, or the dominant risk in [JURY-REVIEW.md](JURY-REVIEW.md) cannot be tested.

## Event reference
[Rack It Up rules](https://api.unstop.com/hackathons/rack-it-up-2026-48-hour-online-hackathon-by-rackem-karma-enterprises-1777639): live link, public source, video up to three minutes; prebuilt projects are excluded.
