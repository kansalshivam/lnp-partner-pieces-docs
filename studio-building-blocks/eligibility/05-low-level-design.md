# 05. Low-level design

**Host:** DIGIT Studio on DIGIT 3.0. This part is the eligibility block's inside: its folders, how it answers a step, its errors, its screens and
every setting. Everything here is from the block's code, version 0.2.5.

## Overview

One Java service under the package `org.egov.eligibility`, no database. Requests come in through three controllers; one engine decides the rules;
one store reads and publishes rule sets; one router sends look-ups to the right register.

## Folders

| Folder | What it does | Key classes |
|---|---|---|
| `controller` | the calls | `StudioPluginController` (Studio's step), `EligibilityController` (plain check, rule sets, publish, try, validate), `BlockInfoController` (`/v1/info`) |
| `engine` | decides each rule; finds mistakes in rules; keeps the field policy | `EligibilityEngine`, `ConditionEvaluator`, `AnswerPath`, `FieldPolicy`, `FieldsNeeded`, `RuleSetValidator`, `Messages` |
| `client` | asks the DIGIT Registry and LnP yes or no | `RoutingRecordLookup`, `DigitRegistryLookup`, `LnpLicenceLookup`, `StandInRecordLookup` |
| `repository` | reads and publishes rule sets | `MdmsRuleSetStore`, `FileRuleSetStore` |
| `config` | settings; the login check for publishing; the frame header | `EligibilityProperties`, `PublishAccess`, `FrameOrigins` |
| `dto` | the shapes of rule sets, requests and answers | `Model` |
| `exception` | errors in DIGIT's shape | `ApiException`, `GlobalExceptionHandler` |
| `resources/static/ui` | the two screens | `rules.html`, `result.html`, `block.js`, `block.css` |

## How the step answers

`StudioPluginController` takes Studio's body (`requestInfo`, `context`, `config`, `application`, and optional `inputs`, `enteredFees`,
`emitData`):
1. **Checks the step's settings.** A wrong value falls back to the safe choice and is listed in `data.settingsNotes`. A wrong `ruleSetVersion`
   gives `NOT_CHECKED` (`ELIGIBILITY_SETTINGS_INVALID`).
2. **Finds the rule set** by `ruleSetCode` (or the service's own rules) and version. None: `NOT_CHECKED` (`ELIGIBILITY_RULESET_NOT_FOUND`).
   MDMS down: `NOT_CHECKED` (`ELIGIBILITY_RULES_UNAVAILABLE`).
3. **Keeps only the answers the rules name**, from `application.serviceDetails` (by `<Section>.<Field>`), `application.address` and `inputs`.
4. **Runs the rules.** Look-ups use the caller's access: the `Authorization` header, else `requestInfo.authToken`; from `requestInfo` only that
   and `userInfo.uuid` are read.
5. **Answers.** `flaggedForOfficer` is true when the action goes on but an officer must look; false on a stop and on `ELIGIBLE`.

| Outcome | `mode: FLAG` | `mode: STOP` |
|---|---|---|
| `ELIGIBLE` | 200 | 200 |
| `NOT_ELIGIBLE` | 200, `flaggedForOfficer: true` | **422**, `status: FAILURE`, `message` = the reasons, error `ELIGIBILITY_NOT_ELIGIBLE` |
| `NEEDS_CHECK` | 200, flagged | 200; **422** only with `onNeedsCheck: BLOCK` |
| `NOT_CHECKED` | 200, flagged, with the reason | 200; **422** only with `onNotChecked: BLOCK` |

With `blockAs: STATUS`, a stop is HTTP 200 with `status: FAILURE`; Studio does not read that today, so leave the default. A stop's `message`
comes first and is plain: the reasons, no codes or addresses.

6. **Logs one line:** `checked account=<tenant> application=<number> action=<action> outcome=<outcome> stopped=<true|false> rules=<code> v<version>` (a not-checked run: `outcome=NOT_CHECKED (<error code>) rules=-`).
   No answers, no names, no tokens.

**Example answer, stop mode, not eligible (HTTP 422):**

```json
{ "message": "A small trade licence is only for businesses with at most 10 employees.",
  "status": "FAILURE",
  "reasons": ["A small trade licence is only for businesses with at most 10 employees."],
  "Errors": [ { "code": "ELIGIBILITY_NOT_ELIGIBLE", "message": "...", "description": "..." } ],
  "emits": [], "responseInfo": {},
  "data": { "operation": "ELIGIBILITY", "applicationNumber": "...", "action": "ACTION_2", "outcome": "NOT_ELIGIBLE",
            "flaggedForOfficer": false, "blockVersion": "0.2.5", "checkedAt": "...",
            "ruleSet": { "...": "code and version" }, "reasons": ["..."],
            "eligibility": { "...": "every rule's result" } } }
```

`data.settingsNotes` is added when a step setting was wrong.

## Step settings

Set in the service's `events` entry, under `config`.

| Setting | Default | Meaning |
|---|---|---|
| `ruleSetCode` | the rules of the service | which rules |
| `ruleSetVersion` | the newest | exactly this version (`2`, `"2"` and `"2.0"` are the same). Set it, so a published service never changes by surprise |
| `mode` | `FLAG` | `FLAG`: go on and flag for the officer. `STOP`: stop the action when the applicant is not eligible. Pair `FLAG` with `required: false` and `STOP` with `required: true` |
| `onNeedsCheck` | `CONTINUE` | stop mode only. `BLOCK`: also stop when an officer has to look at something |
| `onNotChecked` | `CONTINUE` | stop mode only. `BLOCK`: also stop when the rules could not be run |
| `blockAs` | `HTTP_ERROR` | `HTTP_ERROR`: a stop is HTTP 422. `STATUS`: HTTP 200 with `status: FAILURE` |
| `onNotEligible` | `FLAG` | the older form of `mode` (`BLOCK` = `STOP`), read only when `mode` is not given |
| `locale` | `en` | language of the reasons (`en`, `pt`, `fr`) |

`GET /eligibility/v1/info` lists the step modes (`stepModes`) with the `required` value each needs.

**Field names.** Studio sends the form by section, so a rule names `<Section>.<Field>`, for example `BusinessDetails.NumberofEmployees`. A field
with a dot in its own name is found. A choice is its code (`YES`). An empty answer is not sent, so its rule goes to the officer. The area is
`address.boundaryCode`; the map point is `address.latitude`, `address.longitude` (a location: it needs `sensitiveFields` and an approver).

## Errors

DIGIT's shape: `{ "Errors": [ { "code", "message", "description" } ] }`.

| HTTP | Code | When |
|---|---|---|
| 400 | `ELIGIBILITY_BAD_REQUEST` | the body or a value can't be read |
| 400 | `ELIGIBILITY_HEADER_MISSING` | a call needs `X-Tenant-ID` and has none |
| 400 | `ELIGIBILITY_RULESET_REQUIRED` | no rule set given to publish, try or check |
| 400 | `ELIGIBILITY_RULESET_INVALID` | the rule set has mistakes (each listed) |
| 401 | `ELIGIBILITY_LOGIN_REQUIRED` | publish without a valid, unexpired login of this installation |
| 403 | `ELIGIBILITY_TENANT_MISMATCH` | the login's account is not the account named |
| 403 | `ELIGIBILITY_NOT_ALLOWED` | the login has no publishing role |
| 403 | `ELIGIBILITY_APPROVAL_NEEDED` | the rules read a sensitive field and the login has no approver role |
| 404 | `ELIGIBILITY_RULESET_NOT_FOUND` | no such rule set or version (plain calls); on the step: `NOT_CHECKED` |
| 404 | `ELIGIBILITY_NOT_FOUND` | no such address |
| 405 | `ELIGIBILITY_METHOD_NOT_ALLOWED` | wrong method |
| 409 | `ELIGIBILITY_PUBLISH_OFF` | publishing is switched off in this installation |
| 409 | `ELIGIBILITY_PUBLISH_CONFLICT` | two publishes of the same rule set at once; one is refused |
| 415 | `ELIGIBILITY_BAD_REQUEST` | the body is not sent as JSON |
| 422 | `ELIGIBILITY_NOT_ELIGIBLE`, `ELIGIBILITY_NEEDS_CHECK`, or the fault's own code when `onNotChecked: BLOCK` | a stop on the step |
| 503 | `ELIGIBILITY_RULES_UNAVAILABLE` | MDMS can't be read (plain calls); on the step: `NOT_CHECKED` |
| 503 | `ELIGIBILITY_PUBLISH_FAILED` | MDMS refused to save; nothing was saved |
| 503 | `ELIGIBILITY_LOGIN_UNAVAILABLE` | the login's keys could not be read |
| 500 | `ELIGIBILITY_INTERNAL_ERROR` | anything else; on the step: `NOT_CHECKED` |

## Rule engine

- **`ANSWER`**: decided from the form: comparisons (equal, greater than, in a list, before a date and more), with functions such as `ageYears`;
  conditions over every item of a list (household members); `when` to apply a rule only in some cases.
- **`RECORD`**: asks a register yes or no (`registry:` the DIGIT Registry; `lnp:` LnP's issued licences), with the caller's access, inside the
  2.5 s budget for all look-ups. A refusal, a fault or the end of the budget means "an officer checks".
- **`PERSON`**: always "an officer checks".
- `onFail: NEEDS_CHECK` sends a failed rule to the officer instead of counting as "not met".
- Each rule ends `PASS`, `FAIL`, `NEEDS_CHECK` or `NOT_APPLICABLE` (its `when` is false). A missing answer, a wrong type or a register that
  can't be reached always becomes `NEEDS_CHECK`.
- Overall: any rule failed → `NOT_ELIGIBLE`; else any rule for an officer → `NEEDS_CHECK`; else `ELIGIBLE`. `NOT_CHECKED` is given only on the
  step address, when the rules could not be run at all.

## Field policy

| Field | Rule |
|---|---|
| Name, phone, email, also of an owner, contact or family member (`IndividualName`, `ownerEmail`) | never read; a rule set that reads one is refused |
| Identity numbers, home address or location, health facts | read only if the rule set lists the field in `sensitiveFields` with the reason, and a login with an approver role publishes it |
| Fields an installation adds | `ELIGIBILITY_FIELDS_DENIED` (never), `ELIGIBILITY_FIELDS_SENSITIVE` (approval) |
| Every other answer the rules don't name | dropped before any rule runs |

## The two screens

| Screen | For | Address |
|---|---|---|
| Rules | the rule writer | `/eligibility/ui/rules.html`, full screen |
| Result | the officer | `/eligibility/ui/result.html`, a panel on the case page |

The host puts the page in a frame, waits for it to say it is ready, then sends the details. Messages from any address not in
`ELIGIBILITY_UI_ALLOWED_HOST_ORIGINS` are ignored, and only those addresses may frame the screens.

| The host sends (`ELIGIBILITY_CONTEXT`) | For | Meaning |
|---|---|---|
| `tenantId`, `locale` | both | account and language (`en`, `pt`) |
| `token` | both | the signed-in user's DIGIT token, without "Bearer"; used only for calls to this block |
| `serviceCode`, `ruleSetCode`, `ruleSetVersion` | both | which rules |
| `formFields` | rules | the form's field names, so the screen offers them |
| `result` | result | the kept `data`, or `null`: the panel then says "Not checked" |
| `application` | result | `{ serviceDetails, address }`, for the "Check now" button |

| The screen sends | Meaning |
|---|---|
| `ELIGIBILITY_READY` | send the details now |
| `ELIGIBILITY_HEIGHT` `{ height }` | make the frame this high |
| `ELIGIBILITY_RULES_PUBLISHED` `{ ruleSetCode, version }` | keep this version in the service's step |
| `ELIGIBILITY_OFFICER_NOTE` `{ text }` | add this text to the officer's comment |

Every part of a kept result is shown as plain text.

## Settings

Nothing here sets an age, an amount or a deadline: those come only from the rules.

| Setting | Default | In the chart | Meaning |
|---|---|---|---|
| `ELIGIBILITY_STORE` | `file` | `mdms` | where the rules are: a folder (one computer) or MDMS |
| `MDMS_SERVICE_HOST` | `http://mdms-v2.egov:8080` | from `egov-service-host` | MDMS address |
| `ELIGIBILITY_MDMS_CLIENT_ID`, `ELIGIBILITY_MDMS_USER_ID` | `eligibility-service` | | the headers MDMS asks for |
| `ELIGIBILITY_MDMS_TIMEOUT` | `5s` | | longest wait to connect to MDMS, and again for its answer |
| `ELIGIBILITY_REGISTRY_MODE` | `standin` | `digit` | `standin`: made-up records. `digit`: the real Registry and LnP |
| `REGISTRY_SERVICE_HOST` | empty | from `egov-service-host`, if it has the key | Registry address. Empty: off, an officer checks |
| `LNP_SERVICE_HOST` | empty | `lnpServiceHost` | LnP's certificate service. Empty: off, an officer checks |
| `ELIGIBILITY_REGISTRY_TIMEOUT` | `3s` | | longest wait to connect for one look-up, and again for its answer |
| `ELIGIBILITY_LOOKUP_BUDGET` | `2500ms` | | longest wait for all look-ups of one check together |
| `ELIGIBILITY_UI_ALLOWED_HOST_ORIGINS` | empty | `uiAllowedHostOrigins` | web addresses that may show the screens, comma-separated. Empty: only the block's own |
| `ELIGIBILITY_PUBLISH_DIR` | empty | | folder for rules published from the screen, only with `file`. Empty: publishing is off |
| `ELIGIBILITY_PUBLISH_ROLES` | empty | `publishRoles` | roles that may publish rules. Empty: nobody can publish |
| `ELIGIBILITY_SENSITIVE_APPROVER_ROLES` | empty | `sensitiveApproverRoles` | roles that may also publish rules reading a sensitive field |
| `ELIGIBILITY_AUTH_ISSUER_PREFIX` | empty | `authIssuerPrefix` | the token issuer without the realm. Empty: publishing is off |
| `ELIGIBILITY_AUTH_JWKS_URL` | issuer + `/protocol/openid-connect/certs` | `authJwksUrl` | where a realm's signing keys are read, with `{realm}` in it |
| `ELIGIBILITY_PUBLISH_LOGIN` | `token` | | `none`: no login to publish, only for a folder on one computer; refused with MDMS |
| `ELIGIBILITY_FIELDS_DENIED`, `ELIGIBILITY_FIELDS_SENSITIVE` | empty | | field names added to the never-read and needs-approval lists |
| `networkPolicy.allowFrom` | none | required | the pods that may call the block (chart only) |
| `ELIGIBILITY_REGISTRY_STANDIN_FILE` | built in | | file with the made-up records |
| `SERVER_PORT`, `CONTEXT_PATH` | `8080`, `/eligibility` | same | port and first part of every address |
| `JAVA_OPTS` | 75% of the memory | `-Xmx256m -Xms128m` | Java memory |

**How to change the code**

| To add | Change |
|---|---|
| a comparison, such as "starts with" | `OPERATORS` and `leaf` in `ConditionEvaluator`; `OPS` in `ui/rules.html` and its words in `ui/block.js`; the rule set schema and the OpenAPI file |
| another register to look up | a class like `LnpLicenceLookup`, a line in `RoutingRecordLookup`, its address in `config` |
| a language | `Messages` (has `en`, `pt`, `fr`) and, for the screens, `ui/block.js`, `ui/rules.html`, `ui/result.html` (have `en`, `pt`) |
| a new host's call shape | a new controller beside `StudioPluginController`; the engine stays as it is |
