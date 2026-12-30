# 12. Operations

**Host:** the `sandbox` service (one pod, which also runs the partner dashboard) and the sandbox website in the DIGIT sandbox. This part is the
`assistant` module, its tables image and its front-end pieces. It applies once the six PRs are merged and `ASSISTANT_ENABLED=true` is set; today it
is **In an open PR**. The full switch-on reference is in the technical guide:
[assistant.md, "Switch it on"](https://github.com/digitnxt/license-certificate/blob/feat/sandbox-assistant-content/docs/services/sandbox/assistant.md#switch-it-on).

## Health and logs

| Check | Says |
|---|---|
| `GET /sandbox/health` | the module `assistant` with its database state: `UP`; `DOWN` (database unreachable or tables of this version missing); "not looked up yet" on the first call; `NOT STARTED` when a setting is wrong. The dashboard's entries are separate |
| `POST /sandbox/assistant/v1/chats` without a login | 401 means the module is on and guarding |
| Kubernetes liveness and readiness | always alive and ready for the assistant, on purpose: a restart repairs neither the database nor the model, and the pod serves the dashboard |

**Logged:** at start, every missing or wrong `ASSISTANT_*` setting by name; "Logins can't be checked" when Keycloak is away; a team message saved
but not mailed; the nightly delete count; model failures with their reason.
**Never logged:** the login token, the model key, passwords, setting values.

## Settings and secrets

Every setting with meaning and default: [05 low-level design](05-low-level-design.md#configuration-parameters). The ones that matter in operation:

| Setting | Default | Note |
|---|---|---|
| `ASSISTANT_ENABLED` | off | the module's switch |
| `VITE_SANDBOX_ASSISTANT_ENABLED` (website) | off | the **Help** button's switch |
| `ASSISTANT_CLAUDE_API_KEY` | none | **secret**; keep a monthly spend limit on the key |
| `ASSISTANT_DB_PASSWORD`, `FLYWAY_PASSWORD`, `ASSISTANT_MAIL_PASSWORD` | none | **secrets** |
| `ASSISTANT_DAILY_TOKEN_LIMIT` | `0` | set before opening to sign-ups; the sandbox plan uses `1200000` per account per day, from midnight UTC |
| `ASSISTANT_QUESTIONS_PER_MINUTE` | `10` | per admin per pod |
| `ASSISTANT_REVIEW_ISSUER`, `ASSISTANT_REVIEW_ROLE` | empty | both set or both empty; empty means eGov's team has no way in |
| `ASSISTANT_CONTENT_ROLE` | empty | `assistant-editor`; empty means nobody edits |
| `ASSISTANT_MAIL_TO`, `_FROM`, `_HOST` | empty | all three, or no mail |
| `ASSISTANT_KEEP_CHATS_DAYS` | `180` | retention |

Secrets live in a Kubernetes Secret; names only here, never values.

**Network needs:** the pod reaches LnP, Keycloak, the database, `api.anthropic.com` (443) and the mail server. The console and `/sandbox/` share a
host name. The ingress does not buffer `/sandbox/assistant/` and waits up to 240 seconds (the full conflict check took 51 seconds in a test; nginx's
default cuts at 60).

## Runbooks

### RB-1. The assistant does not start

- **Summary:** health shows the assistant `NOT STARTED`.
- **Severity:** medium (admins have no assistant; dashboard unaffected).
- **Alert/symptom:** no answers; health entry `NOT STARTED`.
- **Triage:** `/sandbox/health`; the pod log at start names each wrong `ASSISTANT_*` setting.
- **Mitigation:** turn the **Help** button off while the setting is put right.
- **Validation:** health shows the assistant with `database: UP`.
- **Escalation:** DevOps for settings and Secrets.

### RB-2. Admins are told the assistant isn't available for their login

- **Summary:** 401 or 403 on chat calls.
- **Severity:** high if every admin sees it, low for one.
- **Alert/symptom:** "The assistant isn't available for this login."
- **Triage:** 401 means the token's issuer does not match `ASSISTANT_KEYCLOAK_URL` exactly, or it expired; 403 means no admin role. 503 "Logins
  can't be checked just now" means the pod can't reach Keycloak.
- **Mitigation:** correct the address; for one admin, sign in again.
- **Validation:** a chat starts (201) with an admin's token.
- **Escalation:** whoever runs LnP's Keycloak.

### RB-3. "Couldn't answer just now"

- **Summary:** the model call fails.
- **Severity:** high (no answers).
- **Alert/symptom:** many questions end with "something broke" on the **Help assistant** page.
- **Triage:** the log's reason: key, credit, or the way out to `api.anthropic.com`.
- **Mitigation:** turn the **Help** button off until fixed. A new key needs a restart.
- **Validation:** one question answers in the panel.
- **Escalation:** whoever holds the model account; DevOps for the network.

### RB-4. The database is down

- **Summary:** health `database: DOWN`; calls answer 503.
- **Severity:** high for the assistant; none for the dashboard.
- **Triage:** database reachability; whether the tables step ran with this version (log: `relation "content" does not exist`).
- **Mitigation:** none needed when it returns; a pod that started while it was away needs one restart.
- **Validation:** health `database: UP`.
- **Escalation:** DevOps (database).

### RB-5. Answers are wrong or cost too much

- **Summary:** bad answers, or token use above plan.
- **Severity:** medium.
- **Triage:** **Help assistant** page: outcomes, thumbs down, cost per account.
- **Mitigation:** fix entries on **Assistant content**; lower `ASSISTANT_DAILY_TOKEN_LIMIT`; if needed, turn the **Help** button off (eGov's pages keep
  working).
- **Validation:** the same question answers right; cost per day back to plan.
- **Escalation:** eGov's product lead.

### RB-6. eGov's team can't open or edit the content page

- **Summary:** sign-in or role problem on `/assistant-content/`.
- **Severity:** low.
- **Triage:** "Invalid parameter: redirect_uri": the address is missing in the client `partner-dashboard`. "Your login can't open this page": no
  `egov-viewer`. No **Edit**: no `assistant-editor`, or `ASSISTANT_CONTENT_ROLE` empty. "The assistant isn't switched on here": the module is off.
- **Mitigation:** add the role or address; sign out and in again.
- **Validation:** the list shows **Edit** beside each entry.
- **Escalation:** whoever runs the dashboard's Keycloak.

### RB-7. Messages to the team don't arrive

- **Summary:** "Messaging the team isn't set up here", or 502.
- **Severity:** low (messages are saved first).
- **Triage:** the three mail settings; the mail server's reachability.
- **Mitigation:** set or fix mail; the admin sends again.
- **Escalation:** DevOps (mail server).

## Maintenance

| Task | Who | Cadence |
|---|---|---|
| Delete chats, questions and team messages older than 180 days | automatic, 03:30 every night | daily |
| Weekly mail of unanswered questions (if set) | automatic | Mondays 9:00 IST by default |
| Read **Which answers need a look?**, write answers | eGov's content editors | weekly |
| **Find conflicts** on the content page | eGov's content editors | after each product release |
| Check the knowledge base against a new LnP release (`assistant/tools/update_help.py` drafts changes; a person approves) | developer with an editor | each product release |
| Ask a known set of questions again after knowledge or model changes | developer | each change |
| Hand-check about 20 graded answers (if grading is on) | eGov's team | monthly |
| Keep `ASSISTANT_CLAUDE_PRICES` in step with `ASSISTANT_CLAUDE_MODEL` | DevOps | each model change |
| Confirm backups include the schema `assistant` (the team's edits live only there) | DevOps | as for the shared database |

## Rollback and removal

- **When to roll back:** the dashboard is not as before after a change, or the assistant answers badly at scale.
- **Roll back a version:** promote the previous `sandbox` and `license-sandbox` images. Older code runs on the newer tables (tried). Flyway only adds;
  tables are never rolled back by hand.
- **Undo a content change:** **Earlier texts** and **Put this text in the form**, or **Remove** and **Bring back**.
- **Switch off, two levels:** the **Help** button only (`VITE_SANDBOX_ASSISTANT_ENABLED=false`): admins see nothing, eGov's pages keep working. The
  whole module (`ASSISTANT_ENABLED=false` too): nothing of it starts, the dashboard hides **Help assistant**, the content page says the assistant
  isn't switched on. Switching on again finds the data as it was.
- **Remove cleanly:** switch off; remove the `ASSISTANT_*` settings, the Secret's assistant keys and the `sandbox-db` init container; remove the role
  `assistant-editor` and the `/assistant-content/*` addresses from the dashboard's realm.
- **Database warning:** dropping the schema `assistant` deletes chats, questions, team messages and the team's content with its history, and cannot
  be undone. Back it up first.
- **Code:** PR 206 and PR 220 also carry dashboard changes (a list, info-box texts, a Kafka log fix) that belong to the dashboard and stay. PR 219's
  changes in `apps/admin` show nothing without the plugin's assistant.
