# 01. Problem and scope

**Host:** DIGIT Studio on DIGIT 3.0. This part is the eligibility block: a step Studio calls at an action a designer chooses, beside Studio's own
steps and other blocks. LnP on DIGIT 3.0 can call the same check.

## The users and their need

| User | Need |
|---|---|
| **Rule writer** (the person who sets up a service for an office) | to write the service's eligibility rules in plain words, try them on sample answers and publish them, without a developer or a release |
| **Service designer** | to put the check at the right action and choose what a "no" does: stop the action, or only flag it |
| **Officer** | to see, for each application, which rules are met, which are not and why, and what still needs a person's look |
| **Applicant** | to be told plainly why they don't qualify, and never to be refused by a guess or a fault |

**Insight.** Every benefit, licence and permit has its own conditions, and they change with each notice. Written into each service's code, every
change needs a release, and the officer still checks by hand. Written once as data, with a reason for each rule, the same check serves every
service and every product.

**Need statement:** a service on Studio needs its eligibility conditions checked the same way every time, with a plain reason for each, at the
action the designer picks, because hand checks are slow and uneven, and code changes for each new rule don't scale.

## The broader problem

- **Context.** Studio lets an office build a service without code. It has no place for eligibility rules: a condition can only be a required form
  field, or an officer's judgement.
- **Problem.** Partners ask for the same extras again and again (eligibility, document reading, risk scoring, inspection planning). Each would
  need a Studio release.
- **Impact.** Offices wait for releases, officers check by hand, and applicants hear "rejected" without a reason.

## The goal

A designer adds an eligibility check to any Studio service with records and settings only; the rule writer keeps the rules up to date in the
block's own screen; the officer sees the reason for each rule; and Studio keeps working whatever happens to the block.

## Scope

**Must**

| Item | Status |
|---|---|
| A check at any Studio action, called by Studio's own step runner | Demo |
| Stop or flag, chosen per step | Demo |
| A fault in the rules never stops an applicant unless the step says so | Built and tested |
| Four outcomes and a plain reason per rule | Built and tested; eligible and not eligible seen on Studio |
| Rules as versioned data in MDMS; a published version never changes | Built and tested against stand-ins |
| No database; names, phones and emails never read | Built and tested |
| Never a guess: a missing answer or a register that is down goes to the officer | Built and tested |
| Off or removed: Studio works as before | Demo (step removed) |

**Should**

| Item | Status |
|---|---|
| Rules screen: write, check, try, publish | Built and tested (locally) |
| Officer's result panel framed by the host | Built and tested; shown once Studio keeps the result |
| Yes/no look-ups in the DIGIT Registry and LnP with the caller's own access | Built and tested against stand-ins |
| The designer lists the block's rule sets and keeps the step on publish | Planned (Studio); the block's list call is built |
| Studio keeps the result with the case and shows it | Planned (Studio) |
| The reason shown on a stop | Planned (Studio) |

**Could**

| Item | Status |
|---|---|
| Reasons in English, Portuguese and French; screens in English and Portuguese | Built and tested |
| Sensitive fields (identity number, home address, health) with a published reason and an approver's role | Built and tested |
| A check on the form after a republish, finding rules that read a field the form no longer has | Built and tested |
| LnP calling the check after submit | Planned |
| A check before the officer presses the action, in a pop-up | Planned (Studio's action screen) |

**Won't (now)**

| Item | Why |
|---|---|
| Deciding the case | the officer and the workflow decide |
| Keeping results | the host keeps them; the block has no database |
| Reading uploaded files | that is the document check block |
| Stopping at apply | the citizen loses the form today; a stop sits at an officer's action until Studio keeps the form |
| AI | rules are plain conditions; every answer must be explainable |
