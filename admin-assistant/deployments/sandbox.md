# Deployment: the DIGIT sandbox

**State: In an open PR.** Not deployed. Nothing of the assistant runs on the sandbox today.

**Host:** the DIGIT sandbox ([try.digit.org](https://try.digit.org)): the `sandbox` service pod (which already runs the partner dashboard), the
sandbox website container, and LnP's admin app. The assistant joins as a second module of that pod and a panel in that app.

## How it will run

- One `sandbox` pod, both modules, one replica, `Recreate`. Each deployment stops the pod briefly, the dashboard too, as today.
- The `sandbox-db` image runs as an init container before each start and only adds what is new, with `GO_ON_AFTER_FAILURE=true` so a database
  fault never keeps the dashboard from starting.
- Database: the shared sandbox database, in the schema `assistant`.
- The website needs no new route: `/assistant-content/` is served by the sandbox website container, as `/partner-dashboard/` is.
- Release route: eGov's own, through the `helm-charts` charts and the environment values, promoted like the dashboard.

## Stage A: merge and deploy with everything off

| Step | What it delivers |
|---|---|
| A1 | review and merge the six PRs in order ([15 review guide](../15-review-guide.md)) |
| A2 | eGov's pipeline builds `sandbox` (with `sandbox-db`), `license-sandbox`, `license-admin` |
| A3 | the images are promoted with no setting changed |
| A4 | check: `/sandbox/health` shows the dashboard as before; the dashboard opens; the admin app has no **Help** button |

After stage A the dashboard has its new info boxes; its **Help assistant** page stays hidden; `/assistant-content/` opens but can do nothing yet.

## Stage B: switch on

1. **Backend first, button still off.** The `sandbox` chart gets the assistant settings (off by default) and the tables init container; the
   environment values turn `ASSISTANT_ENABLED` on with a daily limit (`1200000` tokens per account planned). Checks: health shows the assistant with
   database UP; an unauthenticated chat call answers 401; the content page lists 254 entries for an editor; one change and **Find conflicts** work.
2. **Then the button.** `VITE_SANDBOX_ASSISTANT_ENABLED=true` on the sandbox website. Checks: **Help** opens the panel; a set of questions (how-to,
   own set-up, another language, one it can't answer, one off topic) answers as expected; the unanswered one appears on **Help assistant**.

Chart and values changes for stage B are drafted (assistant off by default, ingress without buffering and with a 240-second wait) and are raised as
PRs to `egovernments/helm-charts` and `egovernments/DIGIT-DevOps` when stage B starts.

## What switching on needs

| Need | From |
|---|---|
| A model API key with a monthly spend limit, in the backend's Secret | eGov |
| Database rights: one user may create the schema; the app's user may read and write in it; backups include it | DevOps |
| A way out to `api.anthropic.com` on 443 | DevOps |
| Realm `partner-dashboard`: role `assistant-editor` given to the editors, and `https://<host>/assistant-content/*` as redirect and post-logout addresses of the client `partner-dashboard` | whoever runs the dashboard's Keycloak |
| Mail: receiver, sender and server (without it, answers work and **Reach out to us** says it isn't set up) | eGov and DevOps |
| `ASSISTANT_TEMPLATES_ACCOUNT`: the same value as the admin app's master account setting | DevOps |

## If it goes wrong

Turn the **Help** button off first (admins see nothing; eGov's pages keep working); then, if the pod is affected, the module. Chats and the team's
edits stay in the database. See [12 operations](../12-operations.md#rollback-and-removal).
