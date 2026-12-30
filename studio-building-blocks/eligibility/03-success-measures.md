# 03. Success measures

**Host:** DIGIT Studio on DIGIT 3.0. This part is the eligibility block. Measures are written as goal, question, measure. No target has been agreed
for any of them yet; where a number exists, it says where it comes from.

## Goal 1. Officers decide faster and the same way every time

| Question | Measure | Where it comes from |
|---|---|---|
| How many checks run, per service and action? | checks per day, per account, service and action | the block's one log line per check (`checked account=... application=... action=... outcome=...`) |
| How are outcomes spread? | share of `ELIGIBLE`, `NOT_ELIGIBLE`, `NEEDS_CHECK`, `NOT_CHECKED` | the same log line |
| How often does an officer still need to look? | share of checks with at least one "an officer checks" rule | the answer's `data`, once Studio keeps it (Planned) |
| How long from the action to the officer's decision? | median time at the stage, before and after the check | Studio's workflow history (Planned: needs Studio's own counts) |

## Goal 2. Applicants are never refused by a fault

| Question | Measure | Where it comes from |
|---|---|---|
| How often could the rules not run? | share of `NOT_CHECKED`, by reason (no rules, wrong version, MDMS down, a mistake in the rules) | the log line |
| Did a fault ever stop an action? | stops with outcome `NOT_CHECKED` and `onNotChecked: BLOCK` | the log line (`stopped=true`) |
| Do look-ups finish in time? | share of rules sent to the officer because a register was slow or down | the answer's `data` (Planned to be counted by Studio) |

## Goal 3. Rules change without a release

| Question | Measure | Where it comes from |
|---|---|---|
| How quickly does a new rule reach a service? | time from publish to the first check with the new version | MDMS version record and the log line's `rules=` |
| Do published rules stay right? | publishes refused by the checks, per month | the publish call's answers |

## Goal 4. Studio keeps working

| Question | Measure | Where it comes from |
|---|---|---|
| Does the block slow the officer's action? | answer time per check | Studio's development environment: 356 to 484 ms for the whole action call (30 Dec); a counter per step is Planned (Studio) |
| Does a block failure stop actions it should not? | stops of optional steps (should be none) | Studio's logs |

## What the block can't measure itself
It keeps nothing, so every count over time needs either the logs collected by the platform, or Studio keeping each answer and counting per block
per account (Planned, [../what-studio-would-add.md](../what-studio-would-add.md) change 1).
