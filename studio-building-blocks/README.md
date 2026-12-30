# Studio building blocks

**Host:** DIGIT Studio on DIGIT 3.0, eGov's low-code builder for public services. Studio owns the service, the form, the workflow, who may do
what, every screen and the decision. A building block is one small service that plugs into a Studio service at a defined place, beside
Studio's own steps (such as its fee calculator) and beside other blocks. It is never the whole product.

**State: Demo** for the first block (eligibility) on eGov's Studio development environment; the way of plugging in is **Planned** as a whole
(see [architecture](architecture.md)). Studio's code was not changed for any of it.

## Overview

**What a building block is.** A separate service, in any technology, that does one job Studio does not do itself: check eligibility, read a
document, score a risk, plan an inspector's day. Studio calls it, or a person opens it, at a place Studio offers. Studio stays in charge.

**Why.** Partners ask for the same few extras again and again. Today each one would need a Studio release. With blocks, an extra is built
once, outside Studio, and any account switches it on for any service with a few records.

**How a block plugs in today, with no Studio code change** (tried on Studio's own screens):

```mermaid
flowchart LR
  officer[Officer presses an action, e.g. Verify Doc] --> studio[Studio's application service]
  studio -->|reads the service's events| step{a block step at this action?}
  step -->|yes: the form and the step's settings| block[Building block]
  block -->|HTTP 200: go on, or HTTP 422: stop| studio
  studio -->|go on| moved[Case moves to the next stage]
  studio -->|stop| stays[Case stays, the officer sees an error]
```

1. Studio trusts the block's host (one setting of Studio's application service, set by DevOps once).
2. Two master-data records name the block and give its address.
3. One entry in the service's `events` puts the block at an action, with its settings.

The full guide: [how-to-add-a-block.md](how-to-add-a-block.md).

**Worked example (Demo).** A made-up rule says a small trade licence is only for a business with at most 10 employees. The eligibility block
sits at the officer's **Verify Doc** action of a test service, in stop mode.
- An application with **4** employees: the officer presses Verify Doc, Studio calls the block, the block answers "eligible", and the case
  moves to **Field Inspection Pending**.
- An application with **25** employees: the block answers "not eligible" with HTTP 422, Studio stops the action, and the case stays at
  **Pending for Verification**. The officer sees an error code; the reason is not on the screen yet (a Studio change, see
  [what Studio would add](what-studio-would-add.md)).

## The blocks

| Block | What it does | Place in Studio | State |
|---|---|---|---|
| [Eligibility](eligibility/README.md) | Checks the form's answers against the service's rules and gives a plain reason for each | a step at any workflow action; stop or flag | **Demo** on Studio's development environment. Built and tested locally |
| Document check | Reads an uploaded document and compares it with what was typed; never stops a case | a step at the action into verification | **Local only.** Waits for a way for blocks to open files on DIGIT 3.0 |
| Risk score | Scores an application from its map point at inspection | a step at the inspection action | **Planned.** Tried on Studio with a stand-in block |
| Field inspection app | An inspector's own app: pending work, map, checklist, photo, action | the person's app, using Studio's own calls with the inspector's login | **Planned.** Studio's calls tried with an inspector's own login |
| Inspection booking | A citizen picks a visit time; the inspector sees it | the person's app, with one calendar shared with the inspection app | **Planned.** Parts tried with a citizen's own login |

The five use cases behind these, and what each needs: [use-cases.md](use-cases.md). Every run on Studio: [tried-on-studio.md](tried-on-studio.md).

## Read only your part

| I am | Open |
|---|---|
| Product manager | this page, [use-cases.md](use-cases.md), [what-studio-would-add.md](what-studio-would-add.md), [eligibility/README.md](eligibility/README.md) |
| Studio developer | [architecture.md](architecture.md), [what-studio-would-add.md](what-studio-would-add.md), [tried-on-studio.md](tried-on-studio.md) |
| Block developer | [architecture.md](architecture.md), [how-to-add-a-block.md](how-to-add-a-block.md), then a block's `05-low-level-design.md` and `09-api.md` |
| DevOps | [how-to-add-a-block.md](how-to-add-a-block.md) step 1, a block's `12-operations.md` and `deployments/` |
| Service designer | [how-to-add-a-block.md](how-to-add-a-block.md), [eligibility/11-user-guide.md](eligibility/11-user-guide.md) |
| Security or privacy reviewer | [architecture.md](architecture.md) "Never harm Studio", a block's `08-security-and-privacy.md` |

## Where is everything?

| I want | Open |
|---|---|
| The idea, the places a block can plug in, the rules for every block | [architecture.md](architecture.md) |
| To add a block to a Studio service, step by step | [how-to-add-a-block.md](how-to-add-a-block.md) |
| The five use cases and what each needs | [use-cases.md](use-cases.md) |
| What was tried on Studio's own screens, with which logins | [tried-on-studio.md](tried-on-studio.md) |
| The Studio-side changes, most useful first | [what-studio-would-add.md](what-studio-would-add.md) |
| The eligibility block, all of it | [eligibility/](eligibility/README.md) |

## Where the code is

Each block's code runs today from a build outside eGov's repos. **Bringing it into an eGov repo, with an eGov-built image, chart and release
route, is the next stage** ([eligibility/13-status-and-roadmap.md](eligibility/13-status-and-roadmap.md)). Studio's own code is eGov's and was
not changed.
