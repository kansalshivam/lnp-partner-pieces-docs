# 09. API

**Host:** DIGIT Studio on DIGIT 3.0, and any other DIGIT product. This part is the eligibility block's calls. Every address starts with
`/eligibility`. The OpenAPI file stays with the code; bringing the code into an eGov repo is the next stage.

## Every call

| Call | Who calls it | What it does | Answers |
|---|---|---|---|
| `POST /v1/studio/_plugin` | Studio's application service, as a step | the check, in Studio's call shape | 200 (go on), 422 (stop); never 5xx for a fault in the rules (`NOT_CHECKED` instead) |
| `POST /v1/_check` | any other product (LnP), the officer's panel ("Check now") | the check, plain shape, saves nothing | 200; 404 if the service has no rules |
| `GET /v1/rulesets` | the rules screen; the designer's list (Planned) | the account's rule sets; `?serviceCode=` for one service | 200 |
| `GET /v1/rulesets/{code}` | the rules screen | one rule set; `?version=` for an older one | 200, 404 |
| `GET /v1/rulesets/{code}/_fields` | a designer or reviewer | the answers the rules read, with the personal ones marked | 200, 404 |
| `POST /v1/rulesets/_validate` | the rules screen; a host after a republish (`formMustMatch: true`) | finds mistakes; saves nothing | 200 with the list |
| `POST /v1/rulesets/_try` | the rules screen | runs draft rules on sample answers; saves nothing | 200 |
| `POST /v1/rulesets/_publish` | the rules screen, with a publishing login | saves a new version in MDMS (or a folder) | 200; 400, 401, 403, 409, 503 |
| `GET /v1/info` | a host, an installer | version, contract version, step modes, time limits, screens, whether publishing is on | 200 |
| `GET /actuator/health/liveness`, `/actuator/health/readiness` | the cluster | health | 200 |

The account comes from `context.tenantId` in the step call and from the `X-Tenant-ID` header in the others.

## The step call

**Request** (what Studio sends):

```json
{ "requestInfo": { "...": "who pressed the action" },
  "context": { "tenantId": "<tenant>", "serviceCode": "...", "applicationNumber": "...",
               "currentState": "...", "action": "ACTION_2", "triggeredBy": "EVENT_RUNNER" },
  "config": { "ruleSetCode": "TL_DEMO_ELIGIBILITY", "ruleSetVersion": 1, "mode": "STOP", "locale": "en" },
  "application": { "serviceDetails": { "BusinessDetails": { "NumberofEmployees": 25 } }, "address": { } },
  "inputs": { } }
```

`inputs` (optional) carries answers Studio does not send in the form, such as a date of birth Studio removes with the applicant's details.
`triggeredBy` is read but never used to decide.

**Answer:** see [05-low-level-design.md](05-low-level-design.md#how-the-step-answers): `message` and `reasons` first on a stop, `status`, `Errors`
on a stop, `emits` (always empty), and `data` (the result record for the host to keep).

## The plain check

```json
POST /eligibility/v1/_check
X-Tenant-ID: <tenant>
Authorization: Bearer <the user's own token>

{ "serviceCode": "MY_SERVICE", "ruleSetVersion": 1, "locale": "en",
  "answers": { "dateOfBirth": "1950-03-01" } }
```

Give `ruleSetCode` or `serviceCode` (the Studio service code or the LnP licence type). Answer: the outcome and every rule's result
(`ruleId`, `kind`, `outcome`, `label`, `reason`, `nextStep`, `source`, and the facts used without their values), in the request's language.

## `/v1/info`

```json
{ "block": "eligibility", "blockVersion": "0.2.5", "contractVersion": "1.1", "pluginPath": "/v1/studio/_plugin",
  "worksAt": ["WORKFLOW_ACTION"],
  "screens": [ { "...": "rules: /ui/rules.html" }, { "...": "result: /ui/result.html" } ],
  "storesPersonalData": "none", "digitAccess": "caller's access only",
  "canPublish": false, "publishNote": "why publishing is off, when it is", "publishLogin": "...", "allowedHostOrigins": [],
  "lookupBudgetMs": 2500, "rulesReadTimeoutMs": 5000, "recommendedTimeoutMs": 5000,
  "stepModes": [ { "...": "FLAG, with required false" }, { "...": "STOP, with required true" } ],
  "fieldPolicy": { "...": "the never-read and needs-approval lists" } }
```

## Versions and compatibility
- The contract version (`1.1`) is raised when the step's request or answer changes; a breaking change gets a new address (`/v2/`).
- Unknown fields in a request are ignored.
- Errors are listed in [05-low-level-design.md](05-low-level-design.md#errors).

## Rate limits
None in the block. The gateway and the host set them.
