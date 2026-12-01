# FlowReplay | Test plan

**Planned, not run.** Assign a reviewer who did not tune the MVP. Record fixture/dataset version and rights, build revision, device/browser if applicable, baseline results, observed result, and reproduction notes.

## Test cases and controls

20 labeled cases: 5 normal, 5 invalid/missing inputs, 5 route/action changes, 5 harmless wording/timestamp variations. Also test unmatched fixture versions, absent trace steps, and unavailable mock via separate contract checks.

## Acceptance criteria

Catch all seeded critical failures, report false blocks on harmless controls, and assert zero live side effects. A corrected version must clear the identical suite. Report baseline versus review time, not a guarantee of all regressions being caught.

## Release checks

- [ ] Negative case and unsupported inputs fail cleanly.
- [ ] Demo interaction works from a clean browser or local setup.
- [ ] Independent reviewer can reproduce at least one positive and one negative case.
- [ ] Baseline, limitations and failure examples are visible in the evidence.
