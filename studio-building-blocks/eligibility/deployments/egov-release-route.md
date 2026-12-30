# Deployment: eGov's release route (inside the cluster)

**State: Planned.** The next stage for the block.

> **Host:** DIGIT Studio on DIGIT 3.0, in eGov's cluster. **This part:** the eligibility block as one more service in Studio's project, next to
> Studio's application service, with rules in MDMS.

## The stages

| # | Stage | What it takes | Who |
|---|---|---|---|
| 1 | **Code into an eGov repo** | the block's code in an eGov repo Studio's team chooses, with its README, OpenAPI file, rule-writing guide, release checklist and tests | the block's developer, with Studio's team |
| 2 | **Image** | built by eGov's pipeline, scanned, tagged by commit | eGov's pipeline |
| 3 | **Chart** | `eligibility-service` on eGov's common chart, in eGov's chart repo: one deployment, no database, no secret, a network policy that lets in only Studio's application service and the gateway, gateway routes only for the APIs, the screens and `/v1/info` | a PR to eGov's chart repo |
| 4 | **Environment** | the service in Studio's project in DIGIT-DevOps; `PLUGIN_TRUSTED_HOSTS` of Studio's application service set to `studio-calculator-service,eligibility-service` | a PR to DIGIT-DevOps; DevOps merges |
| 5 | **Promote** | through the release tool to the environment; Studio's application service restarts to read the trusted list | DevOps |
| 6 | **One account** | the rule set schema `Eligibility.RuleSet` and the account's rule sets in MDMS; then the two registry records with the in-cluster address | the account's admin |
| 7 | **One service** | one `events` entry at one action, flag mode first; stop mode once the officer can see the reason | the service designer |

**Registry record inside the cluster** (same namespace as Studio's application service):

```json
{ "pluginCode": "eligibility.check", "version": "1.1", "emits": [],
  "endpoint": "http://eligibility-service:8080/eligibility/v1/studio/_plugin" }
```

From another namespace, write `eligibility-service.<namespace>`, in the trusted list too.

## Settings for this route

| Setting | Value |
|---|---|
| `ELIGIBILITY_STORE` | `mdms` |
| `MDMS_SERVICE_HOST` | from the environment's service hosts |
| `ELIGIBILITY_REGISTRY_MODE` | `digit` |
| `REGISTRY_SERVICE_HOST`, `LNP_SERVICE_HOST` | the environment's addresses, or empty (those rules go to the officer) |
| `ELIGIBILITY_UI_ALLOWED_HOST_ORIGINS` | the Studio web address |
| `ELIGIBILITY_PUBLISH_ROLES`, `ELIGIBILITY_SENSITIVE_APPROVER_ROLES` | Studio's designer and admin roles as the account decides |
| `ELIGIBILITY_AUTH_ISSUER_PREFIX` | the environment's sign-in address, without the realm |
| `networkPolicy.allowFrom` | Studio's application service and the gateway |

## Checks after it is up
- `GET /eligibility/v1/info` answers, with `canPublish` as expected.
- A passing and a failing test application at the step's action.
- From another pod, a call to the block times out (the network policy).
- Taking the step out leaves the service working as before.

## Rollback
Point the registry record back, or remove the `events` entry; roll the chart back to the previous version. The block keeps no data, so nothing
needs restoring.
