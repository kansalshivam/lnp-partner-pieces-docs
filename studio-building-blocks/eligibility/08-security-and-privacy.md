# 08. Security and privacy

**Host:** DIGIT Studio on DIGIT 3.0. Studio owns the login, the roles and the case; it decides who may take an action and what is kept. This part
is the eligibility block: what data it sees and uses, who may call it, and the threats to it.

## Data protection and privacy

| Data | What happens to it |
|---|---|
| Form answers the rules read | used for the check, then forgotten |
| Other answers Studio sends | dropped before any rule runs |
| Name, phone, email, also of an owner, a contact or a family member | never read; a rule set that reads one is refused |
| Identity numbers, home address or location, health facts | read only when the rule set lists the field in `sensitiveFields` with the reason, and someone with an approver role publishes it |
| Who pressed the action | from `requestInfo` only the token (for look-ups) and the user's id are read; never name, phone or email |
| The id of whoever publishes rules | saved with that version and in the log (who, which role, when); never their name, phone or email |
| The user's token | passed on to the Registry and LnP for yes/no look-ups; never kept or logged |
| The answer | which rules are met and why; no values from the form |
| The log | one line per check: account, application number, action, outcome, stopped or not, rule set and version; also errors. No answers, names or tokens |

- **No database.** Nothing about anyone is stored by the block.
- **Nothing leaves DIGIT.** No outside service is called. No AI is used.
- **The host keeps the result.** Where Studio keeps it must be out of the applicant's reach (Planned, Studio).

## Roles and access

| Who | May | How it is checked |
|---|---|---|
| Studio's application service | call the step address | Studio's trusted host list; inside a cluster, the network policy lets in only Studio's application service and the gateway |
| Any signed-in user, through the gateway | read rule sets, validate, try, the plain check | the gateway checks the token; look-ups use that user's own access |
| A rule writer with a publishing role | publish a new rule set version | the block checks the login itself: signature against the realm's keys, account from the login, a role in `ELIGIBILITY_PUBLISH_ROLES`; an ID token is refused |
| A rule writer with an approver role | publish rules that read a sensitive field | a role in `ELIGIBILITY_SENSITIVE_APPROVER_ROLES` |
| A host's page | frame the two screens | only addresses in `ELIGIBILITY_UI_ALLOWED_HOST_ORIGINS` (`frame-ancestors`); messages from others are ignored |

Logins are read as on DIGIT 3.0: the account is the sign-in realm, roles are realm roles. Publishing is off until roles and the login server are
set.

**On the demo**, only the step address is open from outside; the screens, rule sets and publishing are not reachable. Rules there are a made-up
demo rule set in a folder.

## Privacy screening (DPIA)

| Question | Answer |
|---|---|
| Is personal data processed? | Only the form answers the rules read, during one check. Names, phones and emails never |
| Is any of it sensitive? | Only if a rule set lists a sensitive field, with a reason, approved by a separate role |
| Is it stored? | No. The host keeps the result, which holds rule results, not form values |
| Does it leave the platform? | No |
| Lawful basis | the host's: the office's service the applicant applies to |
| Retention | none in the block; the host's rules for the case |
| Can it be explained? | Yes: each rule's plain label, source, reason and the exact rule set version |
| Automated decision? | No by default: a "no" is a flag for the officer. A stop is a designer's choice per step; the officer and the applicant should see the reason (Planned, Studio) |

## Trust boundaries

1. Studio's application service → the block (the step call). The block treats the body as untrusted: it checks the step's settings and reads
   only named fields.
2. A browser → the gateway → the block (screens, rule sets, publish, plain check). The gateway checks the token; the block checks publishing
   itself.
3. The block → MDMS, Registry, LnP (inside the cluster). Each call has a time limit; failures never decide.
4. A host's page → the framed screens. Only allowed origins may frame them or send them messages.

## Threat model (STRIDE, the block only)

| Threat | Example | Protection in the block | Checked by |
|---|---|---|---|
| **S**poofing | a forged login publishes rules | signature checked against the realm's keys; issuer must be this installation; ID tokens refused | `PublishLoginTest` |
| **S**poofing | another account's login publishes to this account | the account is taken from the login, not only a header | `PublishLoginTest` |
| **T**ampering | a published version is changed | versions are only added, never edited; concurrent publishes refused | `PublishAndInfoTest`, `MdmsRuleSetStoreTest` |
| **T**ampering | a kept result is edited to put code on the officer's panel | every part of a result is shown as plain text | screens browser test |
| **R**epudiation | nobody knows who changed a rule | publisher id, role and time saved with the version and logged | `PublishLoginTest` |
| **I**nformation disclosure | the block reads or logs personal data | field policy; answers dropped before rules run; the log has no answers or names | `FieldPolicyTest`, `PluginInputsTest` |
| **I**nformation disclosure | a look-up returns someone's record | only yes or no is asked, with the caller's own access | `DigitRegistryLookupTest`, `LnpLicenceLookupTest` |
| **I**nformation disclosure | a stop message leaks internals | the stop's `message` is the plain reasons, no codes or addresses | `PluginModeTest` |
| **D**enial of service | a slow register holds the officer | 2.5 s budget for all look-ups; MDMS and register time limits | `LookupBudgetTest`, `PluginSlowRegisterTest` |
| **D**enial of service | the block is down at a required step | Studio stops the action; so required is a designer's choice, and the block has no state to lose | Studio's development environment |
| **E**levation of privilege | a weak setting opens publishing | settings that would weaken the block stop it at start, naming the setting | `SettingsAtStartTest`, `PublishOffTest` |
| **E**levation of privilege | another page frames the rules screen | `frame-ancestors` and origin checks | browser test |

## Before any account uses it
- The image scanned for critical and high findings, and the library list kept with the release (release checklist).
- Publishing and approver roles named per account, and given only to the right people.
- The hosts that may frame the screens set per environment, and nothing else.
- Any rule set that reads a sensitive field says why and was approved.
