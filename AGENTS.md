# FlowReplay: contributor and coding-agent guide

## Repository purpose
Show exactly where an AI workflow changed before a release takes action.

**Audience:** Engineer maintaining one AI workflow; first interviews with n8n builders who change production prompts or routing.

## Current state and authority
This is a private planning repository; implementation is not authorized by this file. Follow the latest explicit project-owner direction and official event rules. Rack It Up planning only. No entry code, workflows, executable fixtures, or implementation artifacts before Dec 11, 2026, 6 p.m. IST. Use a fresh implementation history within the window and confirm sponsor requirements before coding. Do not assume teammates, data access, credential access, or release permission.

## Read in this order
1. [README](README.md) for the problem and navigation.
2. [Roadmap](docs/ROADMAP.md) for the current gate and first deliverable.
3. [MVP scope](docs/MVP.md) for boundaries.
4. [Jury review](docs/JURY-REVIEW.md) and [test plan](docs/TEST-PLAN.md) for known failure modes.

## If implementation becomes authorized
- Start with exactly one use case: Capture one good and one faulty trace from an isolated invoice-triage workflow using the same synthetic input. Display the first policy-relevant routing difference.
- No live connectors or arbitrary workflow execution.
- Use synthetic or rights-cleared inputs. Keep secrets and private raw data out of Git. Explain uncertainty and fail conservatively.
- Verify the public-facing or local entry point from a clean environment and record commands, observed results, revision, and unresolved failures. Do not report unrun tests as passes.
- Do not publish, deploy externally, submit to an organizer, or invite collaborators solely because this plan exists.

## Current check
No app build command or runtime suite exists yet. For documentation, verify Markdown links, preserve the README navigation, and keep roadmap status consistent with the evidence.
