# 12. Operations

**Host:** LnP on DIGIT; on the sandbox, the `dashboard` module of the `sandbox` service and its page. This page covers that part only:
what to watch, what each signal means, and how the module is rolled back or switched off without touching the host. eGov's deployment
guide holds the full set-up: [sandbox.md](https://github.com/digitnxt/license-certificate/blob/dev-sandbox/docs/services/sandbox/sandbox.md).

## Health and logs

| Signal | Where | What it says |
|---|---|---|
| Liveness | `GET /sandbox/health` (no login) | `UP` while every module is alive; the dashboard is always alive. `modules.dashboard.cleaner`: `RUNNING`, `REBALANCING`, `NOT_STARTED`, `ERROR`, `PAUSED` (`TELEMETRY_ENABLED=false`); `modules.dashboard.kafka`: `UP: n broker(s)` or `DOWN: reason` |
| Readiness | `GET /sandbox/health/readiness` (no login) | the same; the dashboard is always ready, so Kafka trouble never takes the pages away |
| Counters | `GET /sandbox/dashboard/stats` (`egov-viewer`) | messages dropped, unreadable; events written, rejected by the allow-list, delivered, dead-lettered; payments matched, waiting, not licence; missing account topics |
| PostHog reading | `GET /sandbox/dashboard/v1/status` (`egov-viewer`) | read budget left as last reported; answers held |
| Data arriving | Data health page: A08, H06, T01 | each installation sending or silent; freshness of each kind of data |
| Audit | log `dashboard.audit` | one line per number or list asked: number, account, user name, view, installations, held or fresh |

**Logged:** start-up checks (a wrong setting names itself), stored-copy check at start, events part state and its reason, PostHog
refusals (with the server mark replaced), Keycloak unreachable, the audit lines.
**Never logged:** a Kafka message's content, a token, the server mark, the instance secret, any key.

## Settings and secrets

Names, meanings and defaults: [05-low-level-design.md, Configuration parameters](05-low-level-design.md#configuration-parameters).
Kept in a Kubernetes Secret: `POSTHOG_PERSONAL_API_KEY`, `TELEMETRY_PROJECT_KEY`, `TELEMETRY_SERVER_MARK`, `TELEMETRY_INSTANCE_SECRET`,
and if used `KAFKA_SASL_PASSWORD`, `KAFKA_SSL_TRUSTSTORE_PASSWORD`, `TELEMETRY_AUTH_CLIENT_SECRET`. The server mark and the instance secret
are set once and never changed: a new mark stops earlier events from counting; a new instance secret makes known applications look new.

## Runbooks

### R1. No numbers on the pages
- **Summary:** cards show errors or stay empty for everyone. **Severity:** high for the dashboard; none for LnP.
- **Alert or symptom:** every card fails, or the log warns that no event carries the server mark.
- **Triage:** the start-up log line about the stored copies; `GET /sandbox/dashboard/v1/status`; `modules.dashboard` in `/sandbox/health`.
- **Mitigation:** missing stored copies, a wrong personal key or project id, or no marked events yet. Held answers keep being served.
- **Validation:** cards load with a recent "as of" time.
- **Escalation:** the sandbox team (deployment and settings); whoever manages the PostHog project (copies and keys).

### R2. The cleaner is not running
- **Summary:** LnP's messages are not being read. Pages go on with older numbers. **Severity:** medium.
- **Alert or symptom:** `cleaner` is `NOT_STARTED` or `ERROR`; `account_topics_missing` above 0; Data health shows the installation silent.
- **Triage:** `/sandbox/health`; the log line "The events part is not running", which names the reason (Kafka address, a missing topic, a
  refused project key).
- **Mitigation:** the events part is tried again every minute by itself; a missing account topic does not stop the other topics. Nothing is
  lost: LnP's messages stay in Kafka. No restart is needed.
- **Validation:** `cleaner` is `RUNNING`; `events_written` rises.
- **Escalation:** the team that runs Kafka (topics, access).

### R3. Events are not delivered to PostHog
- **Summary:** clean events are written but not delivered. **Severity:** medium.
- **Alert or symptom:** `events_delivered` stays behind `events_written`; `events_dead_lettered` above 0; heartbeats stop in Data health.
- **Triage:** `/sandbox/dashboard/stats`; the log for PostHog answers.
- **Mitigation:** events wait in the retry topics for up to about 13 hours, then in `digit-product-telemetry-dlt`, from where they can be
  sent again (ids keep them from counting twice). Events refused as not valid go to `-4xx-dlt` and point to a code fault.
- **Validation:** `events_delivered` catches up; a fresh heartbeat on Data health.
- **Escalation:** whoever manages the PostHog project.

### R4. PostHog read budget low
- **Summary:** background refreshing pauses. **Severity:** low.
- **Alert or symptom:** "as of" times grow older; `/status` shows the budget near `DASHBOARD_BUDGET_FLOOR_MB`.
- **Triage:** `GET /sandbox/dashboard/v1/status`; other readers of the same PostHog project.
- **Mitigation:** held answers keep being served; refreshing resumes when the budget refills. The hourly cap
  (`DASHBOARD_POSTHOG_REQUESTS_PER_HOUR`) is shared with other readers of the project and can be lowered.
- **Validation:** "as of" times move again.
- **Escalation:** whoever manages the PostHog project.

### R5. Sign-in fails
- **Summary:** people cannot see numbers. **Severity:** high for the dashboard.
- **Alert or symptom:** 401 with a fresh token; 503 "logins cannot be checked now"; 403 "no instances in your login".
- **Triage:** 401: the token is not an access token of this realm and client, or `KEYCLOAK_ISSUER_URI` is not exactly the token's `iss`.
  503: Keycloak cannot be reached from the service. 403: the user lacks `egov-viewer`.
- **Mitigation:** fix the realm, client or user role in Keycloak, or the issuer setting.
- **Validation:** `GET /sandbox/dashboard/v1/me` answers the user and view.
- **Escalation:** whoever runs Keycloak.

### R6. The page is blank after a release
- **Summary:** the page does not load. **Severity:** high for the dashboard.
- **Alert or symptom:** blank page, or "answered with a page, not with data".
- **Triage:** the website's container settings (`VITE_PARTNER_DASHBOARD_KEYCLOAK_URL`); the ingress route for `/sandbox/`.
- **Mitigation:** set the Keycloak address in the website's container; send `/sandbox/` to the sandbox service.
- **Validation:** sign-in page appears and Overview loads.
- **Escalation:** the sandbox team.

### R7. Kafka away
- **Summary:** Kafka cannot be reached. **Severity:** low for the dashboard.
- **Alert or symptom:** `kafka` is `DOWN` in `/sandbox/health`.
- **Triage:** Kafka itself.
- **Mitigation:** none on the dashboard's side: pages go on, reading resumes by itself (within about half a minute with PR 206). Only if
  every broker gets a new name does `SPRING_KAFKA_BOOTSTRAP_SERVERS` change.
- **Validation:** `kafka` is `UP`, `cleaner` is `RUNNING`.
- **Escalation:** the team that runs Kafka.

## Maintenance

| Task | Automated or human | Cadence |
|---|---|---|
| Refresh of stored copies | automated by PostHog | every 15 minutes |
| Refresh of held answers | automated | every 15 minutes (5 for minute-level health) while asked in the last 24 hours |
| Restart of a stopped events part | automated | every minute |
| Sign of life | automated | every 5 minutes |
| Users and roles in the realm | human | when people join or leave |
| Stored copies re-created after a change to their `.sql` files | human | with that release |
| Library updates and image scan | human | with each release |
| Look at `events_dead_lettered` and Data health | human | weekly |

## Rollback and removal

- **When to roll back:** the module stops the service from starting, or a release shows wrong numbers.
- **Roll back:** deploy the previous image tag of the sandbox service through the same release route (Kargo). There is no database, so
  nothing to migrate back. Event ids and Kafka group names are stable, so nothing is counted twice.
- **Switch off:** `DASHBOARD_ENABLED=false`. Nothing of the module starts, none of its settings are needed, its addresses answer 401, and
  `/sandbox/health` no longer lists it. LnP and other modules go on. `TELEMETRY_ENABLED=false` pauses only reading and sending.
- **Remove cleanly:** switch off, remove the page from the sandbox website, then delete the dashboard's own topics
  (`digit-product-telemetry` and its retry and dead-letter topics, the cleaner's `-matching-` internal topics), the three stored copies in
  PostHog, and the realm `partner-dashboard`. Never delete LnP's topics. Events already in PostHog stay until the project's retention.
