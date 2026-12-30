# Deployment: eGov's release route

**State: Planned.**

> **Host:** LnP (licences and certificates on DIGIT). **This part:** how the citizen chat moves to an eGov-built image
> and a chart released the way LnP's own services are.

| Step | Where | What |
|---|---|---|
| Code | [LnP repo](https://github.com/digitnxt/license-certificate) (eGov access) `services/lpms-agent/` | 0.1.3 with the stage 2 items closed ([13](../13-status-and-roadmap.md#known-issues)), code-level README and OpenAPI file beside it |
| Image | LnP repo `build/build-config.yml` | One entry so eGov's pipeline builds and publishes the image to eGov's registry |
| Chart | [egovernments/helm-charts](https://github.com/egovernments/helm-charts) `charts/digit3/lpms/lpms-agent/` | The chart in that repo's form; values per account (account, realm, public address, connector name, notice, assistants, database) |
| Environment | [egovernments/DIGIT-DevOps](https://github.com/egovernments/DIGIT-DevOps) | Argo CD application and Kargo entries; the two keys and database password in the environment's encrypted secrets |
| Promotion | Kargo | Reviewed, merged and promoted by DevOps |
| Clean-up | DIGIT-DevOps | The older image line for the chat removed, so there is one way to deploy |

Also needed per account: `<public address>/login/oauth2/code/*` on the realm's `citizen` client.

## Rollout question (open)
The design today is one deployment per account: each account its own release, path, settings, database and keys. A
wider rollout can keep that or move to one setup for all accounts (one address with the account in it, or one listing
in Claude's directory). The second needs code changes not in 0.1.3 and product decisions on which accounts are served
and how an account is added. It is stage 5 of the [roadmap](../13-status-and-roadmap.md#next-stages).
