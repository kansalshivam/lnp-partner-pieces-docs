# 12. Operations

**Host:** DIGIT Studio on DIGIT 3.0. Studio's application service calls this block as a step; the block has no database and keeps nothing. This
part is how to run, watch, change and remove the eligibility block without harming Studio or other blocks.

## Health and logs

| What | Where |
|---|---|
| Liveness | `GET /eligibility/actuator/health/liveness` |
| Readiness | `GET /eligibility/actuator/health/readiness` |
| Version, contract, step modes, time limits, publishing on or off | `GET /eligibility/v1/info` |
| One line per check | `checked account=... application=... action=... outcome=... stopped=... rules=<code> v<version>` |
| Publishing | who published, with which role, which code and version |
| Look-up and MDMS failures | the register or field name and the error; never answers, names or tokens |

At start, a setting that would weaken the block stops it with a message that names the setting.

## Settings and secrets
Every setting with its default: [05-low-level-design.md](05-low-level-design.md#settings). The block has **no secret of its own**: no database
password, no key. MDMS is read inside the cluster with its headers; look-ups and publishing use the caller's own login.

What an environment must set: `ELIGIBILITY_STORE=mdms`, `networkPolicy.allowFrom` (Studio's application service and the gateway), and, to allow
publishing, `ELIGIBILITY_PUBLISH_ROLES`, `ELIGIBILITY_SENSITIVE_APPROVER_ROLES`, `ELIGIBILITY_AUTH_ISSUER_PREFIX`; for the screens,
`ELIGIBILITY_UI_ALLOWED_HOST_ORIGINS`; for look-ups, `REGISTRY_SERVICE_HOST` and `LNP_SERVICE_HOST` (empty: those rules go to the officer).

## Runbooks

### RB-1. Studio says "plugin endpoint host not in trusted list"

- **Summary:** Studio refuses to call the block.
- **Severity:** high where the step is required (every such action fails); none where it is optional.
- **Alert/symptom:** the action fails; the failed `PUT`'s answer names the trusted list.
- **Triage:** the block's host in `PLUGIN_TRUSTED_HOSTS` of Studio's application service; whether that service restarted after the change.
- **Mitigation:** take the step out of `events`, or set it to optional, while DevOps fixes the list.
- **Validation:** a passing test application moves on.
- **Escalation:** DevOps.

### RB-2. Studio says "plugin call failed" (not 422)

- **Summary:** Studio could not reach the block, or the block had a fault.
- **Severity:** high at a required step (actions stop for everyone); none at an optional one.
- **Alert/symptom:** the failed `PUT`'s answer says "plugin call failed" with an error other than HTTP 422.
- **Triage:** block health; the block's log for the application number; the address in `Studio.PluginRegistry`.
- **Mitigation:** set the step to optional (`required: false`, `mode: FLAG`) until it is back; Studio's cache takes about 10 minutes.
- **Validation:** health up; a passing test application moves on.
- **Escalation:** whoever runs the block.

### RB-3. Every check says "not checked"

- **Summary:** the rules can't be run.
- **Severity:** medium (cases go on unless `onNotChecked: BLOCK`; officers check by hand).
- **Alert/symptom:** log lines with `outcome=NOT_CHECKED`.
- **Triage:** the reason in the answer: `ELIGIBILITY_RULESET_NOT_FOUND` (code or version in the step doesn't exist in this account),
  `ELIGIBILITY_SETTINGS_INVALID` (a wrong version), `ELIGIBILITY_RULES_UNAVAILABLE` (MDMS can't be read).
- **Mitigation:** fix the step's `ruleSetCode` and `ruleSetVersion`, publish the rule set to this account, or restore MDMS.
- **Validation:** a test application gives `ELIGIBLE` or `NOT_ELIGIBLE`.
- **Escalation:** the rule writer for rules; DevOps for MDMS.

### RB-4. A stop where none was expected

- **Summary:** the officer's action fails with the eligibility step.
- **Severity:** depends: it may be a correct "no".
- **Alert/symptom:** the officer sees `WF_UPDATE_ERROR_...`.
- **Triage:** the failed `PUT`'s answer: HTTP 422 from the block is a "no", with the reason; the log line shows the outcome and rule version.
  Check the application's answers against the rules with `POST /v1/rulesets/_try`.
- **Mitigation:** a wrong rule: publish a fixed version and point the step at it; meanwhile set the step to flag mode.
- **Validation:** the same application now passes, or the officer agrees with the reason.
- **Escalation:** the rule writer.

### RB-5. Rules always "an officer checks"

- **Summary:** `RECORD` rules never decide.
- **Severity:** low (officers check by hand).
- **Triage:** `REGISTRY_SERVICE_HOST` or `LNP_SERVICE_HOST` empty; the register refuses the caller's access; look-ups slower than
  `ELIGIBILITY_LOOKUP_BUDGET`.
- **Mitigation:** set the address, or ask the register's owner about access.
- **Validation:** a test application with a known record gives met or not met.
- **Escalation:** the register's owner.

### RB-6. Publish refused

- **Summary:** the rules screen can't publish.
- **Severity:** low (the last published version keeps working).
- **Triage:** 409 `ELIGIBILITY_PUBLISH_OFF` (roles or login server not set: `/v1/info` says why); 401 (sign in again; an ID token is not a login);
  403 `ELIGIBILITY_NOT_ALLOWED` (no publishing role), `ELIGIBILITY_APPROVAL_NEEDED` (a sensitive field needs an approver),
  `ELIGIBILITY_TENANT_MISMATCH`; 409 `ELIGIBILITY_PUBLISH_CONFLICT` (someone published at the same time: try again); 503 (MDMS or the login
  keys unreachable; nothing was saved).
- **Validation:** publish answers with the new version.
- **Escalation:** the account admin for roles; DevOps for the login server and MDMS.

### RB-7. The officer's panel is blank

- **Summary:** the framed panel does not show.
- **Triage:** the host's address missing from `ELIGIBILITY_UI_ALLOWED_HOST_ORIGINS` (the browser refuses the frame); the host never sends
  `ELIGIBILITY_CONTEXT` after `ELIGIBILITY_READY`.
- **Mitigation:** add the address; check the host's message code against [05-low-level-design.md](05-low-level-design.md#the-two-screens).
- **Escalation:** the host's frontend team.

## Maintenance
- **A rule change:** publish a new version; point each step at it; old versions stay.
- **A block upgrade, same contract:** replace the image; nothing to migrate (no data). The step's address stays `/v1/`.
- **A breaking contract change:** a new address (`/v2/`) beside the old, a new registry record and operation; move services one by one.
- **Before every release:** the release checklist (tests, image scan, library list, one version everywhere, change list, allowed frame hosts,
  publishing roles, the network policy).

## Switch off and remove
The block has no switch inside Studio yet (Planned, Studio). To take it out of one service without harming Studio:
1. Remove the eligibility entry from the service's `events` (or set it to optional and flag mode first). After about 10 minutes the service
   works as before.
2. When no service uses it: remove `Studio.OperationMaster` `ELIGIBILITY` and `Studio.PluginRegistry` `eligibility.check`.
3. Ask DevOps to take the block's host off the trusted list, if no other block uses it.
4. Uninstall the block. Its rule sets may stay in MDMS as a record of what was used.

**Never** remove the records before the `events` entry: every action with a required step would fail. Nothing in Studio's own data needs
cleaning: the block wrote nothing there.
