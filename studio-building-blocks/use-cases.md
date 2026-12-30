# Five use cases: what building blocks make possible

**Host:** DIGIT Studio on DIGIT 3.0. Partners ask for these five extras again and again; today each would need a Studio release. This page says
how each plugs into a Studio service as a block, what was tried on Studio's own screens, and what is still needed. Socket and type numbers are
from [architecture.md](architecture.md).

## In short

| Use case | Type | Possible? | Main thing it needs |
|---|---|---|---|
| 1. AI document verifier at verification | T1 now, T2 if slow | **Yes, same step as eligibility** | a way for blocks to open files on DIGIT 3.0; Studio keeping and showing the answer |
| 2. Risk score from zoning or GIS at inspection | T1 | **Yes, same step as eligibility** (Demo with a stand-in) | a real zoning map and approved scoring rules; Studio keeping and showing the score |
| 3. Inspector's location in the inspection checklist | T4 | **Partly** | a location question type in Studio's checklist; the checklist's answers given to the block step |
| 4. Field inspector app with a daily schedule | T3 + T9 | **Yes, as its own app** (Studio's calls Demo) | the app's sign-in at its own address; the map point in pending work; a place for the visit date |
| 5. Citizens schedule their inspection | T9 | **Partly** | one calendar shared with use case 4; a booking screen; the date carried to the inspector |

- **1 and 2 are checks.** They plug in exactly like eligibility: two records and one `events` entry, no Studio code change.
- **4 and 5 are apps.** They need screens of their own and one calendar both use.
- **The one Studio change that helps 1, 2 and 3 most:** keep a block's answer with the case and show it to the officer.
- **Order of work:** the document verifier, then the risk score, then the location question, then the calendar with the inspector app and the
  booking together.

## 1. AI document verifier at the verification stage

**How it plugs in.** A step (S1) on the action that brings the case into verification, so the officer has the result before deciding. Studio sends
each document's id and type and the typed answers. The block reads the document, compares it with the form and answers "no issue", "look at
this, and why" or "not checked, and why". It informs; the officer decides. It never stops a case.

**Tried.** On one computer, with Studio's own application service: the document check block read a made-up document with a real AI reader and
answered. On Studio's development environment, the officer opened the citizen's uploaded file from the case page.

**Needed.**
- A way for a trusted block to open the case's files on DIGIT 3.0, chosen by Studio and DevOps: the person's access passed to trusted hosts
  only, or a short-lived link per document.
- Studio keeping and showing the answer (until then the result reaches nobody).
- If the reading takes long, slow advice (T2): the case waits in a stage of its own while the block works.

## 2. Risk score from zoning or GIS at the inspection stage

**How it plugs in.** A step (S1) at the inspection action. Studio already sends the case's map point. The block looks it up on a zoning map and
answers low, medium or high. A high score can stop the action or start another step through a chain (S2).

**Tried (Demo, stand-in block).** High: stopped. Medium and low: went on with the score. No map point: "not checked (input missing)", went on,
never "low risk". High as a chain: the risk block named an event and Studio at once ran the real eligibility block.

**Needed.** A real zoning or GIS map, scoring rules someone approves, and Studio keeping and showing the score.

## 3. Inspector's location in the inspection checklist

**How it plugs in.** A location question in Studio's checklist (S9a) captures where the inspector is. A block step at the same action (S1)
checks how far that is from the case's map point.

**Tried (Demo).**
- A position sent with the inspection action, as a photo's details, reaches the steps at that action today, so the check itself works.
- Studio's checklist opens before the inspection action and keeps the answers, but offers only single-choice and text questions, and gives the
  block step none of the answers.
- The workflow history keeps the photo but not its position.

**Needed (Studio).** A location and a photo question type; the checklist's answers in the step call; the position kept with the photo.

## 4. Field inspector app with a daily schedule

**How it plugs in.** An app of its own (S4), opened by the inspector, signed in with the account's own sign-in. It calls Studio's public APIs
with the inspector's own login: pending work, one case, the checklist, a photo upload and the action. The day plan is the app's own.

**Tried (Demo, the inspector's own login).** Pending work, one case, a photo upload and the action all work, and Studio's role limits hold: the inspector could inspect but not verify or
approve. A case can be given to one inspector with `workflow.assignees`, and their "Assigned to me" lists it.

**Needed.**
- The account's existing sign-in allowing the app at its own address, or the app served under the Studio host.
- The map point and locality in pending work, so the app can plan a route without opening each case.
- A place for the visit date that pending work carries.
- An "assign to" choice on Studio's own screen.

## 5. Citizens schedule their inspection

**How it plugs in.** A booking screen (S4) where the citizen picks a free slot; the slot is kept with the case; the inspector sees it in the app
from use case 4. One calendar service, shared by both.

**Tried (Demo, a citizen's own login).** The citizen applied on Studio's screens and saw only their own case. A plain date question added to the
form for the test was a real date picker, kept with the case and shown on its page, but did not reach the inbox, accepted a past date and
could not be changed after applying.

**Needed.** A calendar that knows free slots per inspector and day (so two people can't take the same one), a way to reschedule, a booking screen
for citizens, and the chosen slot carried to the inspector's pending work.
