# 12. Operations

> **Host:** LnP (licences and certificates on DIGIT). **This part:** the citizen chat, one release per LnP account. What
> to watch, what each signal means, and how it can be switched off or removed without touching LnP.

## Health and logs

| Endpoint | Says |
|---|---|
| `/<context>/actuator/health/liveness` | The process is running |
| `/<context>/actuator/health/readiness` | It accepts traffic (database included) |
| `/<context>/actuator/health` | Overall UP or DOWN (503) |
| `/<context>/.well-known/openid-configuration` | `issuer` must equal the public address |
| `POST /<context>/mcp` with no token | 401 with `resource_metadata` is the correct answer |

| Log line | Means |
|---|---|
| `Prepared application`, `Submitted prepared application`, `OTP confirmed`, `Resubmitted`, `Profile created` | Normal use |
| `LPMS login of ... has ended` | A person's LnP login ended; they will be asked to connect again |
| `LPMS answered <status> for <path>` | LnP's answer to one call |
| `LPMS not reachable`, `No answer from LPMS for POST` | LnP or the network is down or slow |
| `Tool <tool> refused for ...: missing ...; granted ...` | The login lacks a permission named in the settings |
| `Rotated refresh token was reused` | A copied refresh token was used; that login was ended |
| `Clean-up: ...`, `Clean-up failed` | Daily clean-up result |

**Never logged:** tokens, LnP response bodies, form answers, file contents, OTPs.

## Settings and secrets

All settings with meaning and default: [05 Configuration parameters](05-low-level-design.md#configuration-parameters).
Required per release: public address, account, Keycloak realm, LnP gateway. Chosen by the account owner: connector
name, notice, allowed assistants.

| Secret key (secret `lpms-agent`) | What | Note |
|---|---|---|
| `signing-key.jwk.json` | RSA key the chat signs its tokens with | Made once and kept: a new key logs everyone out |
| `token-encryption.key` | AES-256 key for stored LnP tokens and prepared applications | Made once and kept: a new key logs everyone out and makes unsubmitted prepared applications unreadable |
| `db-password` | Only with a database of its own | |

The return address `<public address>/login/oauth2/code/*` must be on the account's Keycloak `citizen` client.

## Runbooks

### Start-up fails: login realm missing
- **Summary:** The release cannot read its Keycloak realm's login settings at start and exits. This is the state today.
- **Severity:** High for the chat (no citizen can use it); none for LnP.
- **Symptom:** Pod restarting; public health 503; start-up log names the realm's discovery address.
- **Triage:** Check that `agent.keycloakIssuer` names a realm that exists.
- **Mitigation:** Point the release at an account whose realm exists, or retire the release there. Making start-up
  independent of the realm is a next stage.
- **Validation:** Health UP; `issuer` correct; a test connect from claude.ai.
- **Escalation:** Product lead (which account), DevOps (release values).

### Login fails at Keycloak
- **Summary:** Keycloak refuses the chat's return address.
- **Severity:** High (no new logins).
- **Symptom:** "invalid redirect" in the login window.
- **Triage:** Compare the realm's `citizen` client return addresses with the public address.
- **Mitigation:** Add `<public address>/login/oauth2/code/*`.
- **Validation:** Login completes, permission page appears.
- **Escalation:** Whoever runs the realm.

### "This app can't connect to your licence account"
- **Summary:** The app is not on the allowed list, or assistants are off.
- **Severity:** Expected behaviour if intended.
- **Triage:** `agent.assistants` values for the release.
- **Mitigation:** Change the owner's setting if the policy changed.
- **Escalation:** Account owner.

### Tools answer "isn't reachable"
- **Summary:** LnP gateway or a service behind it is down or slow.
- **Severity:** Medium (chat answers fail; nothing filed wrongly).
- **Triage:** `LPMS not reachable` lines and the path named; LnP's own health.
- **Mitigation:** None in the chat; it recovers by itself once LnP answers.
- **Escalation:** LnP team, DevOps.

### People keep being asked to connect
- **Summary:** LnP logins end early, or renewals clash.
- **Severity:** Medium.
- **Triage:** `LPMS login of ... has ended` lines; realm session settings; replica count.
- **Mitigation:** Keep 1 replica; review the realm's session lifetimes.
- **Escalation:** DevOps, realm admin.

### Many "Tool ... refused" lines
- **Summary:** The account's permission names differ from the chat's settings.
- **Severity:** Medium (citizens see "not allowed").
- **Triage:** Compare "missing" and "granted" in the log line with `lpms-agent.permissions.required.*`.
- **Mitigation:** Align the names (fixed in the properties file in 0.1.3).
- **Escalation:** LnP team (role setup), chat maintainers.

### Keys lost or replaced
- **Summary:** The secret's keys changed.
- **Severity:** Medium: everyone logs in again; unsubmitted prepared applications are prepared again. Nothing in LnP is affected.
- **Triage:** Secret contents against the last known version.
- **Mitigation:** Restore the kept keys if possible.
- **Escalation:** DevOps.

### Database down
- **Summary:** The chat's database is unreachable.
- **Severity:** High for the chat.
- **Symptom:** Readiness down; logins and tools fail.
- **Mitigation:** Restore the database; the chat reconnects by itself.
- **Escalation:** DevOps.

## Maintenance

| Task | Who | Cadence |
|---|---|---|
| Clean-up of ended logins, old hashes, unused apps, old prepared applications | automatic (`Housekeeping`) | daily, 03:30 account time |
| Image scan and dependency updates (Spring Boot, Tomcat, Jackson, base image) | maintainers | each release |
| Check permission names after LnP role changes | maintainers with the LnP team | when LnP changes roles |
| Keep the two keys in the secret store | DevOps | always |
| Review the owner's notice and allowed assistants | account owner | when policy changes |

## Rollback and removal

- **Roll back** when a new image fails its checks: set the previous image tag and redeploy. Migrations only add
  (V1 to V6); a rollback to an older image on a newer schema was not tested. No data needs undoing.
- **Switch off, keep installed:** `agent.assistants.enabled: false` (no assistant's app can log in or refresh; issued tokens run out
  within their 10 minutes), or scale to 0 replicas.
- **Remove cleanly:** uninstall the release; delete its secret; drop its own tables (only the chat's 6 tables and
  Flyway's history); remove its return address from the realm's `citizen` client; withdraw the published link and QR.
  **Database warning:** dropping the tables ends every citizen's connection; applications already filed stay in LnP.
  Nothing in LnP needs undoing.
