# Eligibility block

**Host:** DIGIT Studio on DIGIT 3.0. Studio owns the service, the form, the workflow, the login and the decision. At one action the designer
chooses, Studio calls this block as a step, beside its own steps (such as the fee calculator) and beside other blocks, and acts on the answer.
The same block can also be called by another DIGIT product, such as LnP. If it is switched off or removed, the host works as before without this
check. How any block plugs in: [../architecture.md](../architecture.md).

**State: Demo.** It runs at a demo address outside eGov's cluster and is called by Studio's own screens and steps on eGov's Studio development
environment. The code is built and tested locally (122 of 122 unit tests on 31 Dec 2026). Not yet in an eGov repo or on eGov's cluster.

## Overview

**What it does.** It answers one question: **does this applicant qualify, and if not, why?** It checks the form's answers against the service's
rules and gives a plain reason for each rule.

- **It never refuses anyone by itself.** A "no" is a flag for the officer. Stopping the action is a setting the designer chooses per step.
- **It stores nothing about anyone.** No database. Name, phone and email are never read. An identity number, home address or health fact is read
  only when the rules give the reason and someone with an approver role publishes them.
- **It never guesses.** A missing answer, or a register that is down, means "an officer checks this", never yes or no.
- **The rules belong to the block.** They are written, tried and published in the block's own rules screen, and saved in MDMS as versioned data
  (a folder is used only for the demo). A published version never changes.

**What it does not do.** It does not decide (the officer or the workflow does), keep the result (the host does), show a screen inside Studio's
pages (its own screens open in a frame), or read uploaded files.

**Worked example (Demo).** A made-up rule: "a small trade licence is only for a business with at most 10 employees", reading the form field
`BusinessDetails.NumberofEmployees`. The step sits at the officer's **Verify Doc** action, in stop mode.

| Application | Block's answer | Studio | The case |
|---|---|---|---|
| 4 employees | HTTP 200, `ELIGIBLE` | "Successfully Verify Doc" | moves to Field Inspection Pending |
| 25 employees | HTTP 422, `NOT_ELIGIBLE`, "A small trade licence is only for businesses with at most 10 employees." | stops the action | stays at Pending for Verification |

The officer sees an error code on the stop, not the reason: showing the reason is a Studio change ([../what-studio-would-add.md](../what-studio-would-add.md)).

A richer example the block also handles (Built and tested): a person of 76 applies for an old-age benefit and a grandson in the household can
work. Age 60 or over: met. Nobody else in the household can work: **not met**. Household verified as poor (asks a register yes or no): met. The
community identified the household: an officer checks. Answer: `NOT_ELIGIBLE`, flagged, with the reasons.

## Variants

| | A. On Studio at a demo address | B. Inside eGov's cluster | C. In LnP on DIGIT 3.0 |
|---|---|---|---|
| Called by | Studio's application service, at a workflow step (`POST /eligibility/v1/studio/_plugin`) | the same, inside the cluster | LnP after submit (`POST /eligibility/v1/_check`) |
| Rules saved in | a folder in the demo (only the made-up demo rule set) | MDMS | MDMS |
| Register look-ups | made-up records | DIGIT Registry and LnP, with the caller's own access | the same |
| Screens | not reachable from outside: only the step's address is open | behind the gateway, framed by Studio | framed by LnP's employee app |
| State | **Demo** | **Planned** ([deployments/egov-release-route.md](deployments/egov-release-route.md)) | **Planned**: the call is built and tested locally; LnP is not connected |

## Pre-requisites
- Studio on DIGIT 3.0 with a published service, and the action where the check runs.
- Studio's application service trusting the block's host (DevOps, once).
- MDMS for the block's rule sets (schema `Eligibility.RuleSet`) and Studio's two registry records.
- Optional: the DIGIT Registry and LnP's certificate service, for rules that ask "is there such a record?". Without them, those rules go to the
  officer.

## Key functionalities

| Function | State |
|---|---|
| A check at any Studio action, stop or flag, chosen per step | Demo |
| Four outcomes: eligible, not eligible, needs a check, not checked; a plain reason per rule, in English, Portuguese or French | Built and tested; eligible and not eligible seen on Studio |
| Stop mode answers HTTP 422 with the plain reason first | Demo |
| A fault in the rules never stops an applicant unless the step says so | Built and tested |
| Checks its own step settings and falls back to the safe choice, naming the mistake | Built and tested |
| Rules screen: write, check, try on sample answers, publish a new version | Built and tested (locally) |
| Rules saved in MDMS as versions; publishing needs a signed login with a publishing role | Built and tested against stand-ins |
| Yes/no look-ups in the DIGIT Registry and LnP with the caller's own access, inside a 2.5 s time budget | Built and tested against stand-ins |
| Officer's result panel, framed by the host, showing a kept result and "check now" | Built and tested; waits for Studio keeping the result |
| `GET /eligibility/v1/rulesets`: the rule sets a designer can choose from | Built and tested; the designer's list is Planned (Studio) |
| Field policy: names, phones and emails never read; sensitive fields only with a published reason | Built and tested |
| One log line per check, with no answers and no names | Demo |
| The result kept with the case and shown to the officer | Planned (Studio) |
| The rule set chosen in the designer, the step added on publish | Planned (Studio) |
| The reason shown to the officer and the citizen on a stop | Planned (Studio) |
| LnP calling the check after submit | Planned |

## Deployment details
- **Demo:** one container (Java 25, Spring Boot 4.1.1) with the rules in a folder, behind a small gate that opens only `POST
  /eligibility/v1/studio/_plugin`, at a public `https` address Studio's application service trusts. See [deployments/studio-dev.md](deployments/studio-dev.md).
- **Inside eGov's cluster (Planned):** an eGov-built image, a Helm chart on eGov's common chart with a network policy that lets in only Studio's
  application service and the gateway, rules in MDMS. See [deployments/egov-release-route.md](deployments/egov-release-route.md).

## Configuration details
Every setting, its default and its meaning: [05-low-level-design.md](05-low-level-design.md#settings). The step's own settings (rule set,
version, mode): [05-low-level-design.md](05-low-level-design.md#step-settings).

## Integration details

**Scope.** Any Studio service, at any action after apply (a stop at apply clears the citizen's form today). Any rule that reads the form's
answers, asks a register yes or no, or sends a point to an officer.

**Benefits.**
- A rule changes without a release: publish a new version and point the step at it.
- An old result can always be explained: published versions never change.
- The officer sees why, not just yes or no.
- No personal data is kept, and none leaves DIGIT. No AI is used.

**Steps (Studio).**
1. DevOps adds the block's host to Studio's trusted list.
2. Two MDMS records: `Studio.PluginRegistry` (`eligibility.check`, its address) and `Studio.OperationMaster` (`ELIGIBILITY`).
3. A rule set in MDMS, published from the rules screen.
4. One entry in the service's `events` at the chosen action, with `ruleSetCode`, `ruleSetVersion` and `mode`.
5. After about 10 minutes, try one passing and one failing application.

The full guide: [../how-to-add-a-block.md](../how-to-add-a-block.md). The flows: [06-flows.md](06-flows.md).

**Removing it.** Take the `events` entry out, wait about 10 minutes, then remove the two records and the host. The service works as before.

## Reference docs
- The calls: [09-api.md](09-api.md). Writing rules: [14-how-to-add-a-rule.md](14-how-to-add-a-rule.md).
- The OpenAPI file, the rule-writing guide and the release checklist stay with the code.

## Read only your part

| I am | Open |
|---|---|
| Product manager | this page, [01-problem-and-scope.md](01-problem-and-scope.md), [11-user-guide.md](11-user-guide.md), [13-status-and-roadmap.md](13-status-and-roadmap.md) |
| Service designer or rule writer | [11-user-guide.md](11-user-guide.md), [14-how-to-add-a-rule.md](14-how-to-add-a-rule.md) |
| DevOps | [12-operations.md](12-operations.md), [deployments/](deployments/studio-dev.md) |
| Frontend developer | [05-low-level-design.md](05-low-level-design.md#the-two-screens), [09-api.md](09-api.md) |
| Backend developer | [04-high-level-design.md](04-high-level-design.md), [05-low-level-design.md](05-low-level-design.md), [06-flows.md](06-flows.md), [07-decisions.md](07-decisions.md), [10-tests.md](10-tests.md) |
| Security or privacy reviewer | [08-security-and-privacy.md](08-security-and-privacy.md) |

## Where is everything?

| I want | Open |
|---|---|
| Who it is for, what is in and out | [01-problem-and-scope.md](01-problem-and-scope.md) |
| Stories, acceptance criteria, non-functional needs | [02-requirements.md](02-requirements.md) |
| How to know it works | [03-success-measures.md](03-success-measures.md) |
| Where it sits in Studio, its parts, how data moves | [04-high-level-design.md](04-high-level-design.md) |
| Folders, errors, settings, the screens' messages | [05-low-level-design.md](05-low-level-design.md) |
| Pass, stop, a fault, publishing rules, the officer's panel | [06-flows.md](06-flows.md) |
| Why it is built this way | [07-decisions.md](07-decisions.md) |
| Data, roles, privacy screening, threats | [08-security-and-privacy.md](08-security-and-privacy.md) |
| Every call | [09-api.md](09-api.md) |
| Tests and results | [10-tests.md](10-tests.md) |
| For the rule writer, the designer, the officer | [11-user-guide.md](11-user-guide.md) |
| Health, logs, runbooks, switching off | [12-operations.md](12-operations.md) |
| Where it stands, what comes next | [13-status-and-roadmap.md](13-status-and-roadmap.md) |
| Writing a rule | [14-how-to-add-a-rule.md](14-how-to-add-a-rule.md) |

## Where the code is

The code runs today from a build outside eGov's repos. **Bringing it into an eGov repo, with an eGov-built image, chart and release route, is the
next stage** ([13-status-and-roadmap.md](13-status-and-roadmap.md)).
