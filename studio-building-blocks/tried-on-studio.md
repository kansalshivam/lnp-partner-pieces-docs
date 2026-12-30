# What was tried on Studio's own screens

**Host:** DIGIT Studio on DIGIT 3.0, on eGov's Studio development environment. Every run below used one test service (a published copy of a
trade-licence service: apply, document verification, field inspection, approval, payment), test applications with made-up details, and real
logins of the account: an admin, a field inspector and a citizen, each typed by a person. Studio's code was not changed. After every round the
service's configuration was put back exactly as it was (compared field by field).

**State: Demo.** Tried on 30 Dec 2026. The blocks used were the real eligibility block (0.2.5) and two small stand-in blocks made only for these
runs: a **probe** that answers whatever a test asks (pass, fail, down, silent, odd answers, emit an event) and a **risk score** that scores a
map point against made-up zones.

## 1. Plugging a block in

| What | Result |
|---|---|
| Add a block: one `PluginRegistry` record, one `OperationMaster` record, one entry in the service's `events` | works; in force after Studio's cache, about 10 minutes |
| A block at the apply action, at verify, at inspect, at approve | works at every action |
| Two blocks at one action, each with its own operation | both run, in order |
| A block step beside Studio's own fee step at approve | both run; the bill stays right (one line, the fixed fee) |
| `emits` in the registry record | refused by the registry's schema (HTTP 400); the answer's `emits` works anyway (see chain) |

## 2. Stop or go on: every combination

Eligibility, an application with 25 employees (the made-up rule allows at most 10):

| `required` | `mode` | The block answered | Studio |
|---|---|---|---|
| true | STOP | HTTP 422, not eligible | **stops**; the case stays at its stage |
| true | FLAG | HTTP 200, not eligible, flagged | goes on; the answer is kept nowhere |
| false | STOP | HTTP 422 | goes on; Studio only logs it |
| false | FLAG | HTTP 200 | goes on |

The same application with **4** employees went on in every combination. In these runs the eligibility steps took 356 to 484 ms (time of the officer's whole action call).

**What the people see on a stop:**
- **The officer** sees Studio's error code for the action (`WF_UPDATE_ERROR_<SERVICE>_<ACTION>`), not the block's reason. The reason is inside the
  server's answer, which the screen does not read.
- **The citizen** still sees "Pending for Verification": no sign that the action was stopped, and no reason.
- **At apply**, the citizen or counter sees "Application Creation Failed", with no reason, and the filled form is gone. No half-made case is
  saved.

## 3. When the block misbehaves

| The block | Required step | Optional step |
|---|---|---|
| is down (HTTP 503) | stops | goes on |
| is silent | stops after about 25 s (cut by the demo's gate; Studio's own limit is longer) | goes on after the same wait: the person waits |
| answers HTTP 200 with `"status": "FAILURE"` | **goes on**: Studio reads only the HTTP status | goes on |
| answers bad JSON, an empty 200, 401, 400, 422 or 503 at apply | all stop the same way, with the same error | skipped, the case is made |

- **Every earlier step runs again** when a later step stops the action and the person retries. So every block must give the same answer twice
  and do nothing twice.
- **A stopped required step skips the steps after it** in the same action, the fee included.
- **An optional step that failed leaves no mark** on the case.

## 4. Chains

| What | Result |
|---|---|
| The probe answered `emits: ["probe.done"]`; an `ON_TRANSITION` entry for `probe.done` existed | Studio ran the chained step at once, in the same request, with the first answer's `data` as `emitData` |
| The risk block answered `emits: ["risk.high"]`; the chained step was the **real eligibility block** | worked: one block started another |
| The chained call | still says the original `action`; only `emitData` shows it was chained |
| The chained answer | not kept |

## 5. What a step call carries

Read from the probe's own log (keys only; values not kept):
- `context`: account, service code, application number, current stage, action, and `triggeredBy: EVENT_RUNNER`. No run id.
- `application`: the form answers (`serviceDetails`, by section), the address with the map point as numbers (`0, 0` when none was picked),
  each document's type and file id, and the officer's comment for this action.
- On apply, the case's id is not set yet, but its number is.
- A chained call adds `emitData`.

## 6. Use case runs

| Use case | What ran | Result |
|---|---|---|
| Risk score at inspection | risk stand-in at the inspect action, required, stop | high score: stopped; medium and low: went on with the score; no map point: "not checked (input missing)", went on |
| Inspector's location | an inspection action sent with a photo carrying latitude, longitude and time | the steps **at that action** got the position, so a block can compare it with the case's map point today; the workflow history keeps the photo but **not** its position |
| Inspection checklist | a checklist for the inspect action (made for the test, then switched off) | Studio opens it before the action; answers are kept and shown on the case page; **the block step at the same action gets none of the answers**; the only question types offered are single-choice and text, so the location is typed text |
| Inspector's app | Studio's own calls with the **inspector's own login**: pending work, one case, upload a photo, take the action (checklists read with the admin's login) | all work; Studio's role limits hold (the inspector could not verify or approve); pending items carry no map point or address |
| One case for one inspector | an action sent with `workflow.assignees` naming the inspector | the case is assigned; "Assigned to me" lists it; Studio's own screen has no "assign to" choice |
| Citizen applies | the account's citizen login (mobile and one-time code), Studio's own screens | the case is made; the citizen sees only their own cases; a stop at verify is not shown to them |
| Citizen picks an inspection date | a date question added to the form for the test, then taken out | a real date picker; stored with the case and shown on its page; **not in the inbox**; a past date is accepted; the citizen can't change it after applying |
| Fee from a block | a fee slab pointed at a block's address | refused: Studio's fee calculator keeps its own allowed list of hosts, apart from the step list |
| Document check | not run on DIGIT 3.0 | a block can't open an applicant's uploaded files there yet |

## 7. Things a block or an app must know

- **Take the stage from the workflow**, not from the application's own row: the row can lag the workflow for some minutes.
- **A form change reaches open cases.** After a field was taken out of the form, a case filed with that field could not take its next action
  until the field was dropped from the case.
- **A new question shows its raw key** (for example `..._PREFERREDINSPECTIONDATE`) until a localisation entry exists.
- **One mobile is one applicant**: a second application under the same test mobile with other details was refused.
- **An app on its own address can't use the account's sign-in yet**: the sign-in accepts return addresses on the Studio host only.

## 8. Not tried
- A block deployed inside eGov's cluster.
- A block taking its own workflow action (S3), a block writing a list (S6), a block listening (S7).
- A block reading uploaded files on DIGIT 3.0.
- A fee from an outside block (needs the calculator's own allowed list).
- An app at its own address with the account's sign-in.
