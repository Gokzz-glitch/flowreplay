# FlowReplay | MVP brief

## Demoable scope

One synthetic invoice-triage n8n workflow with three versions: baseline, intentionally faulty routing, and corrected. Compare sanitized, independently captured execution traces using the same case and mock tool responses. Show the first policy-relevant difference by step and an explanation. Judge opens a no-login browser demo with bundled synthetic examples. Support only the documented trace format.

## Explicit exclusions

No live credentials, payment, notification, arbitrary workflow execution, production deploy permission, or external telemetry. Comparing a capture is not replay unless execution actually happens in the sandbox; label captured traces accurately.

## Build sequence, once permitted

1. Freeze the supported input, data rights and a simple baseline. Reserve unseen cases for the final run.
2. Implement one end-to-end flow first; persist evidence for reproducible verdicts and display uncertainty clearly.
3. Finish error states, keyboard access and obvious limits before adding scope.
4. Run the [test plan](TEST-PLAN.md) and repeat the demo from a clean environment.

## Definition of done

Catch all seeded critical failures, report false blocks on harmless controls, and assert zero live side effects. A corrected version must clear the identical suite. Report baseline versus review time, not a guarantee of all regressions being caught.

Rack It Up planning only. No entry code, workflows, executable fixtures, or implementation artifacts before Dec 11, 2026, 6 p.m. IST. Use a fresh implementation history within the window and confirm sponsor requirements before coding.
