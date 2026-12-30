# 02. Requirements

**Host:** DIGIT Studio on DIGIT 3.0. This part is the eligibility block, called as a step at a Studio action. "Demo" means seen on Studio's own
screens on eGov's Studio development environment; "Built and tested" means in the block's code with unit or browser tests on a laptop
([10-tests.md](10-tests.md)); "Planned" means a Studio change or the next stage.

## User stories

**US-01 Check at an action.** As a service designer, I want the check to run when an officer takes an action I choose, so that the officer has
the answer at the right moment.
- Given a published service with an `events` entry for `ACTION_2` and the operation `ELIGIBILITY`, when the officer presses that action, then
  Studio calls `POST /eligibility/v1/studio/_plugin` with the form and the step's settings.
- Status: Demo.

**US-02 Stop on a "no".** As a service designer, I want to choose that a "no" stops the action, so that an application that can't qualify does
not move on.
- Given `mode: STOP` and `required: true`, when the applicant does not meet a rule, then the block answers HTTP 422 with the plain reason first,
  and Studio keeps the case at its stage.
- Given the same step and an applicant who meets every rule, then the block answers HTTP 200 and the case moves on.
- Status: Demo (4 employees went on, 25 stopped).

**US-03 Only flag.** As a service designer, I want a "no" to only flag the case, so that the officer decides.
- Given `mode: FLAG`, when a rule is not met, then the block answers HTTP 200 with `NOT_ELIGIBLE` and `flaggedForOfficer: true`, and the case
  goes on.
- Status: Demo for the call; the flag is seen only once Studio keeps and shows the answer (Planned).

**US-04 A fault never stops anyone by surprise.** As an applicant, I want a fault in the check never to be taken as a "no".
- Given no rules are found, the version is wrong, the rules have a mistake or MDMS is down, then the outcome is `NOT_CHECKED` with the reason, and
  the action goes on, unless the step sets `onNotChecked: BLOCK`.
- Given a step needs a person's look and `onNeedsCheck: BLOCK` is not set, then the action goes on with the open points.
- Status: Built and tested.

**US-05 A reason for each rule.** As an officer, I want to see which rules are met, which are not and why, so that I can decide and tell the
applicant.
- Given a check, then the answer lists every rule with met, not met or "an officer checks", with the rule's plain label, the reason and the
  next step, in the step's language.
- Status: Built and tested; on Studio's screens Planned (Studio shows the answer).

**US-06 Never guess.** As an applicant, I want a missing answer or a register that is down to go to an officer, not to count against me.
- Given a rule reads a field the form did not send, then that rule is "an officer checks".
- Given a register look-up fails, is refused or takes longer than the 2.5 s budget for all look-ups, then those rules are "an officer checks".
- Status: Built and tested.

**US-07 Write and publish rules.** As a rule writer, I want to write rules in a screen, try them and publish a new version, so that a change needs
no developer.
- Given the rules screen, when a rule set has a mistake, then the screen lists it and publish is refused.
- Given a correct rule set and a login with a publishing role, when I publish, then MDMS gets a new version, one above the highest, and older
  versions stay as they were.
- Given a login without a publishing role, an ID token, or another account's login, then publish is refused.
- Status: Built and tested against stand-ins for MDMS and the login server.

**US-08 Pin the version.** As a service designer, I want the step to use exactly the version I chose, so that a published service never changes
by surprise.
- Given `ruleSetVersion: 1` in the step, when version 2 is published, then the step still uses version 1.
- Status: Built and tested.

**US-09 Field names as Studio sends them.** As a rule writer, I want to name fields the way Studio's form sends them.
- Given a rule on `BusinessDetails.NumberofEmployees`, when Studio sends `serviceDetails.BusinessDetails.NumberofEmployees`, then the rule reads
  it; a field with a dot in its own name is found too; a choice is read as its code.
- Status: Demo for `BusinessDetails.NumberofEmployees`; Built and tested for the rest.

**US-10 No personal data kept or read beyond the rules.** As an applicant, I want only the answers the rules need to be used, and nothing kept.
- Given any call, then answers the rules don't read are dropped before any rule runs; names, phones and emails are never read, also of an owner
  or family member; a rule set that reads one is refused.
- Given a rule set reads an identity number, home address or health fact, then it is published only with the reason in `sensitiveFields` and by
  a login with an approver role.
- Status: Built and tested.

**US-11 Choose a rule set in the designer.** As a service designer, I want to pick the rule set from a list, so that I don't type codes.
- Given `GET /eligibility/v1/rulesets` for my account, then I get each rule set's code, name and versions.
- Status: the block's call Built and tested; the designer's list Planned (Studio).

**US-12 The officer sees the result.** As an officer, I want the check's result on the case page.
- Given Studio keeps the answer's `data` with the case, when the case page frames `/eligibility/ui/result.html` and sends it the kept result,
  then the panel shows the outcome and each rule; with no result it says "Not checked" and offers "Check now".
- Status: the panel Built and tested; keeping the result Planned (Studio).

**US-13 Another product.** As LnP, I want to call the same check after submit.
- Given `POST /eligibility/v1/_check` with the licence type, the answers and the user's own token, then the same rules run; a licence type
  without rules answers 404 and LnP goes on as today.
- Status: Built and tested; LnP not connected (Planned).

**US-14 Safe to call twice.** As Studio, I want the same call twice to give the same answer and do nothing twice, because a stopped action is
retried and earlier steps run again.
- Status: Built and tested (the block keeps nothing); seen on Studio (an earlier step ran again on retry).

## Non-functional requirements

Only targets the code sets or tests measured. Otherwise: no target set.

| ISO 25010 | ID | Requirement | Target | How measured |
|---|---|---|---|---|
| Performance | NFR-P1 | Time for all look-ups of one check | 2,500 ms (`ELIGIBILITY_LOOKUP_BUDGET`) | code, `LookupBudgetTest` |
| Performance | NFR-P2 | One look-up | 3 s to connect, 3 s for the answer (`ELIGIBILITY_REGISTRY_TIMEOUT`) | code |
| Performance | NFR-P3 | Reading rules from MDMS | 5 s to connect, 5 s for the answer (`ELIGIBILITY_MDMS_TIMEOUT`) | code, `MdmsRuleSetStoreTest` |
| Performance | NFR-P4 | Time a host should give the call | 5,000 ms with the defaults (`recommendedTimeoutMs` in `/v1/info`) | code |
| Performance | NFR-P5 | Answer time seen on Studio | 356 to 484 ms (the officer's whole action call, 30 Dec) | Studio's development environment |
| Reliability | NFR-R1 | A fault never decides | `NOT_CHECKED` or "an officer checks", never yes or no | `PluginRulesUnavailableTest`, `OptionalLookupsTest`, `PluginSlowRegisterTest` |
| Reliability | NFR-R2 | Registry or LnP address missing | the block starts; those rules go to an officer | `OptionalLookupsTest` |
| Reliability | NFR-R3 | Restart, upgrade, rollback | pods come back; answers unchanged | local Kubernetes test, 56 of 56 (20 Dec) |
| Reliability | NFR-R4 | A setting that would weaken the block | the block does not start, and the message names the setting | `SettingsAtStartTest` |
| Security | NFR-S1 | Publishing, the one write | signed login of the account's realm, a publishing role; ID tokens refused | `PublishLoginTest`, `PublishOffTest` |
| Security | NFR-S2 | Who may reach it in a cluster | only the gateway and Studio's application service (network policy) | chart; local kind cluster |
| Security | NFR-S3 | Screens framed only by allowed hosts | `ELIGIBILITY_UI_ALLOWED_HOST_ORIGINS` (`frame-ancestors`) | browser test |
| Security | NFR-S4 | Stored result shown as plain text | every part escaped on the officer's panel | browser test |
| Privacy | NFR-PR1 | Names, phones, emails | never read | `FieldPolicyTest` |
| Privacy | NFR-PR2 | Sensitive fields | only with a published reason and an approver role | `FieldPolicyTest`, `PublishLoginTest` |
| Usability | NFR-U1 | Languages | reasons in en, pt, fr; screens in en, pt | code (`Messages.java`, screens) |
| Usability | NFR-U2 | Accessibility and phone width of both screens | 10 of 10 checks | accessibility test (20 Dec) |
| Maintainability | NFR-M1 | A rule change without a release | publish a new version, point the step at it | `PublishAndInfoTest` |
| Maintainability | NFR-M2 | Own names | settings start with `ELIGIBILITY_`; addresses under `/eligibility` | code |
| Portability | NFR-PO1 | Rules in MDMS or a folder | `ELIGIBILITY_STORE` | code |
| Compatibility | NFR-C1 | Two hosts' call shapes | Studio's plug-in call and a plain check | `PluginInputsTest`, `ApiTest` |
| Compatibility | NFR-C2 | Contract version | 1.1 (`CONTRACT_VERSION`), raised when the plug-in's request or answer changes | code, release checklist |

## Traceability

| Story | Code | Test |
|---|---|---|
| US-01, US-02, US-03 | `StudioPluginController` | `PluginModeTest`, `PluginInputsTest`, `PluginCallerAccessTest` (Studio's request shape); Studio's screens |
| US-04 | `StudioPluginController` | `PluginRulesUnavailableTest`, `PluginModeTest` |
| US-05 | `EligibilityEngine`, `ConditionEvaluator`, `Messages` | `ConditionEvaluatorTest`, `ExampleRuleSetsTest`, `AnimalMovementRulesTest` |
| US-06 | `RoutingRecordLookup`, `DigitRegistryLookup`, `LnpLicenceLookup` | `LookupBudgetTest`, `PluginSlowRegisterTest`, `DigitRegistryLookupTest`, `LnpLicenceLookupTest`, `OptionalLookupsTest` |
| US-07 | `EligibilityController`, `MdmsRuleSetStore`, `RuleSetValidator`, `PublishAccess` | `PublishAndInfoTest`, `PublishLoginTest`, `PublishOffTest`, `RuleSetValidatorTest`, `MdmsRuleSetStoreTest` |
| US-08 | `MdmsRuleSetStore`, `FileRuleSetStore` | `PublishAndInfoTest`, `MdmsRuleSetStoreTest` |
| US-09 | `AnswerPath` | `StudioFormAnswersTest` |
| US-10 | `FieldPolicy`, `FieldsNeeded` | `FieldPolicyTest` |
| US-11 | `EligibilityController` | `ApiTest` |
| US-12 | `ui/result.html`, `ui/block.js` | screens browser test |
| US-13 | `EligibilityController` (`/v1/_check`) | `ApiTest` |
| US-14 | no state in the block (no database, no cache of answers) | code review; seen on Studio (a retry ran the step again) |
