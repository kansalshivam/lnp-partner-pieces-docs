# What Studio would add so any block can plug in

**Host:** DIGIT Studio on DIGIT 3.0. This page lists the changes on Studio's side that let every kind of block plug in through the sockets in
[architecture.md](architecture.md), most useful first. Each one comes from a run on Studio's own screens ([tried-on-studio.md](tried-on-studio.md))
or from the design. The blocks themselves need no Studio change to run as a step today.

**State: Planned.** These are Studio's to decide, size and build. Nothing here is built.

## Most useful first

| # | Change | Why (what was seen) | Unlocks |
|---|---|---|---|
| 1 | **Keep every block answer with the case**, where the applicant can't change it: block, version, action, time, result. Also for optional and chained steps, one record per run | Studio reads the answer and drops it. A flag, a risk score or a "not checked" reaches nobody | S8; use cases 1, 2, 3; eligibility in flag mode |
| 2 | **Show the kept answer to the officer**: one plain panel per block on the case page, and a mark in the inbox | No place on the case page or inbox shows a block's result | S9b; use cases 1, 2, 3 |
| 3 | **On a stop, show the block's reason** to the officer and to the citizen; tell a block's "no" apart from a broken block | The officer sees only an error code; the citizen sees nothing; every block failure looks the same | every stop |
| 4 | **The designer adds and keeps block steps**; a change applies without the 10-minute wait | Steps are added by hand to `events`; the designer has no place for them, and its publish rebuilds `events` | every step; the designer chooses the rule set from the block's list (`GET` rule sets) |
| 5 | **Keep the citizen's form when a step stops apply** | At apply, a stop clears the filled form | stops at apply |
| 6 | **Read the answer's `status`** as well as the HTTP code | HTTP 200 with `status: FAILURE` passes a required step | every check |
| 7 | **A short time limit per step, also for optional ones** | A silent block holds the person until Studio's own limit (about 30 s; our demo's gate cut it at 25 s), even when the step is optional | every step |
| 8 | **A run id in the call**, the same on a retry, and a mark on a chained call | A block can't tell a retry from a new run, or a chained call from a direct one | blocks that keep or count |
| 9 | **Let the registry say what a block emits**, check answers against it, keep the chained answer (with 1) | The registry refuses `emits`; a chained answer is dropped | S2; use case 2 |
| 10 | **A way for a trusted block to open the case's files** on DIGIT 3.0: the person's access to trusted hosts only, or a short-lived link per document | The document verifier can't read an uploaded file on 3.0 | use case 1 |
| 11 | **One trusted list of block addresses, per account**, read without a restart | The step list and the fee calculator each keep their own list, set at deploy time | S1, S5; a fee block |
| 12 | **Location and photo question types** in forms and checklists (and the multi-choice type the store already knows) | The designer offers single-choice and text only | S9a; use case 3 |
| 13 | **Give a block step the checklist answers of its own action** | The checklist is saved before the action, but the step gets none of it | use case 3 |
| 14 | **Keep a document's details** (position, time) when an action carries a photo | The history keeps the photo, not its position | use cases 3, 4 |
| 15 | **Pending work carries the map point and locality; an "assign to" choice on the officer's screen** | Inbox items carry number, status and timer only; assigning works only by call | S4; use cases 4, 5 |
| 16 | **A booking for a visit**: slots per inspector and day, the chosen slot kept with the case and carried to pending work, reschedule | A plain date question works on the form but never reaches the inbox and can't be changed | use cases 4, 5 |
| 17 | **The account's existing sign-in allows a block's own app** at its own address (one login, as agreed; how is Studio's choice) | The account's sign-in accepts return addresses on the Studio host only | S4; use cases 4, 5 |
| 18 | **Open cases keep working when a form changes** | After a field is taken out, a case filed with it can't take its next action | every service a designer edits |

## Smaller, nice to have
- Timelines show raw stage codes until a localisation entry exists; a new question and checklist options show raw keys.
- Screens a role can't use (designer, branding, users) still show in that role's menu.
- A failed apply says "Application Creation Failed" with no reason.
- Put a fee step last in an action: a failed required step ends the whole action, other steps included.

## Later sockets (named, not asked now)
Official output (S10), open or link a case (S11), a system reader (S12) and a step while the form is filled (S13). See
[architecture.md](architecture.md).

## What needs no Studio change (Demo)
- Adding a block: two records and one `events` entry.
- A check at any action; stop where required, go on where optional or flagged.
- The call carries the form answers, map point, documents' ids, the officer's comment and the action.
- A block down or silent: required stops, optional goes on.
- A chain, also from one block to another.
- Block steps beside Studio's own fee.
- A person's app reading pending work, one case and checklists, uploading a photo and acting through Studio's own calls with that person's own
  login; Studio's role limits hold.

## How many blocks each change unlocks

| Change | Eligibility | Document verifier | Risk score | Location | Inspector app | Booking |
|---|---|---|---|---|---|---|
| 1-2 keep and show | flag mode seen | seen | seen | seen | | |
| 3 reason on a stop | stop explained | | stop explained | | | |
| 4 designer keeps steps | stays after publish | stays | stays | stays | | |
| 10 files on 3.0 | | **needed** | | | | |
| 12-14 question types, answers, position | | | | **needed** | photo position | |
| 15-17 pending work, booking, sign-in | | | | | **needed** | **needed** |
