# 10. Tests and results

**Host:** DIGIT Studio on DIGIT 3.0. This part is the eligibility block. Tests run at four levels, from the rule engine on a laptop to Studio's own
screens on eGov's Studio development environment.

## Strategy

| Level | What it proves | Where |
|---|---|---|
| Unit and API | every rule kind, every setting, every error, the field policy, publishing and its login, look-up budgets, Studio's request shape | laptop, `./mvnw test` |
| Screens in a real browser | the rules screen and the officer's panel: write, check, try, publish, show a result, escape a changed result | laptop, Playwright |
| Accessibility and phone width | both screens | laptop, Playwright |
| Local Kubernetes | install, restart, upgrade, roll back with the chart; the network policy | laptop, kind |
| Studio's own application service | Studio's real code calling the block's image, with stand-ins for login, workflow and MDMS | laptop |
| Studio's own screens | the block as a step on a published Studio service, real logins | eGov's Studio development environment |

**Gates before a release:** all unit tests pass; both screens pass; no critical or high finding in the block's own libraries; no secret in the
image; the same version in every file; the change list written.

## Results

| Test | Result | Date |
|---|---|---|
| Unit and API tests (21 test classes) | **122 of 122** | 31 Dec 2026 |
| Unit tests, the same code inside a copy of Studio's repo | 122 of 122 | 20 Dec |
| Screens in a browser | 24 of 24 | 20 Dec |
| Accessibility and phone width | 10 of 10 | 20 Dec |
| Own chart on a local cluster, with upgrade and rollback | 56 of 56 | 20 Dec |
| Studio's real application service calling the image | 39 of 39 | 20 Dec |
| The chart with the development environment's settings | starts; Studio's application service gets an answer; another pod can't connect | 20 Dec |
| Image scan | nothing critical; nothing in the block's own libraries; no secrets | 20 Dec |
| Security review of the code | two faults found and fixed (a changed kept result could put code on the officer's panel; an ID token counted as a login for publishing); each has a test | 20 Dec |

## On Studio's own screens (30 Dec, Demo)

| Run | Result |
|---|---|
| Stop mode at Verify Doc, 4 employees | "Successfully Verify Doc", case to Field Inspection Pending |
| Stop mode at Verify Doc, 25 employees | stopped, case unchanged; repeated many times |
| required true / FLAG; false / STOP; false / FLAG, 25 employees | went on; the block's answer was right each time (422 logged as stopped where STOP) |
| A citizen's own application (25 employees) | stopped at Verify Doc; the citizen still saw "Pending for Verification" |
| Eligibility at apply, required, stop, 25 employees | no case made; the next block in the same action was not called |
| Eligibility as a chained step started by another block | ran at once, inside the same request |
| Eligibility beside Studio's own fee at approve | both ran; one bill line, the fixed fee |
| Answer time | 266 to 484 ms per block step |

Every run is listed in [../tried-on-studio.md](../tried-on-studio.md). After every round the service's configuration was put back exactly.

## Test data
Made-up only: the demo rule (at most 10 employees), example rule sets for an old-age benefit, a cashew licence, live animal movement and a higher
education programme, and made-up register records. On Studio: test applications with made-up details, on a test service.

## Not tested
- A real MDMS (publishing is tested against a fake MDMS that answers in the live shape).
- The real DIGIT Registry and LnP (tested against fakes in their shapes).
- The real gateway and login server for publishing (tested with a local key server).
- Inside eGov's cluster, with eGov's chart and release route.
- LnP calling the check.
- Rules in languages other than English on Studio's screens.
