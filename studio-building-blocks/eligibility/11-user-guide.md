# 11. User guide

**Host:** DIGIT Studio on DIGIT 3.0. This part is the eligibility block, seen by three people: the rule writer (in the block's rules screen), the
service designer (in Studio's service set-up) and the officer (on Studio's case page).

## For the rule writer

**Where:** the block's rules screen (`/eligibility/ui/rules.html`). Opening it from Studio's designer is Planned; today it opens on its own.

1. **Pick or start a rule set.** Each service has one rule set, with a code (for example `MY_SERVICE_ELIGIBILITY`) and versions.
2. **Write each rule in one plain sentence**, the way an applicant would read it: "The business has at most 10 employees."
3. **Say where it comes from** (the law or notice). Every number and date comes from there, never from a guess.
4. **Choose who can decide it:** the form (`ANSWER`), a record another office keeps (`RECORD`), or a person (`PERSON`). Not sure? Choose a person.
5. **Write the reason and the next step** for an applicant who doesn't meet it.
6. **Check.** The screen lists any mistake: a field the form does not have, a missing reason, a field that needs approval.
7. **Try** with sample answers. Nothing is saved.
8. **Publish.** A new version is added; earlier versions stay as they were. You need a publishing role; a rule set that reads an identity
   number, a home address or a health fact also needs an approver.
9. **Tell the designer the version.** (The screen also sends it to a host that frames it; Studio handling that is Planned.)

To change a rule later, publish again and point the step at the new version. More: [14-how-to-add-a-rule.md](14-how-to-add-a-rule.md).

## For the service designer

**Today (Demo):** the step is added by hand to the service's `events`, with the rule set's code and version and the mode
([../how-to-add-a-block.md](../how-to-add-a-block.md)). Publishing the service again from the designer removes it.

**Planned (Studio):** in the designer, at an action, add "Eligibility", pick the rule set and version from a list, and choose:

| Choose | When | What happens on a "no" |
|---|---|---|
| **Flag** | the officer should decide | the case goes on; the officer sees the reasons |
| **Stop** | the rule can't be waived | the action stops; the case stays |

- Put a stop at an officer's action, not at apply (a stop at apply clears the citizen's form today).
- Put Studio's fee step last in an action.
- In stop mode, a fault in the rules lets the case go on unless you choose "also stop when not checked".

## For the officer

**Today (Demo):**
- **Flag mode:** the case goes on. The result is not on the case page yet.
- **Stop mode:** pressing the action shows an error code (`WF_UPDATE_ERROR_...`) and the case stays where it was. It means the applicant does not
  meet a rule. The reason is in the server's answer, not on the screen yet.

**Planned (Studio keeps and shows the result):** a panel on the case page, "Eligibility":

| The panel says | Means | What to do |
|---|---|---|
| **Eligible** | every rule that applies is met | go on |
| **Not eligible**, with the rules not met and why | at least one rule is not met | decide; tell the applicant the reason and the next step |
| **Check these**, with the points | nothing failed, but a person must look | look at each point, then decide |
| **Not checked**, with why | the rules could not be run | check by hand; "Check now" runs it again |

The panel never decides. It shows which rule set version it used, so an old result can be explained.

## For the applicant (Planned, Studio)
On a stop, the applicant should see the plain reason and the next step from the rule (for example "A small trade licence is only for businesses
with at most 10 employees."). Today they still see the stage they were at.
