# 05. Low-level design

**Host:** LnP on DIGIT; on the sandbox, the `dashboard` module of the `sandbox` service (Java) and the `/partner-dashboard/` page of the
sandbox website (React). This page covers the improved variant module by module; the base variant has the same cleaner, forwarder and
queries split into three services ([04, Variants](04-high-level-design.md#variants-what-differs-and-why)). The code-level guide stays in
eGov's repo: [sandbox.md](https://github.com/digitnxt/license-certificate/blob/dev-sandbox/docs/services/sandbox/sandbox.md).

## Overview

| In `services/sandbox/src/main/java/org/egov/sandbox` | Responsibility |
|---|---|
| `SandboxApplication` | the start; scans only `common`; imports each module by name (`@Import(DashboardModule.class)`) |
| `common` | shared by every module: `HealthController` and `ModuleHealth`, `CommonSecurityConfig` (health open, everything else 401), `CommonErrorAdvice`, `SettingsCheck` |
| `dashboard/DashboardModule` | the switch: loaded only when `dashboard.enabled` is true (default); scans `org.egov.sandbox.dashboard` |
| `dashboard/DashboardHealth` | the module's health entry: always alive and ready; details `cleaner` (state) and `kafka` (`UP` or `DOWN` with a reason) |
| `dashboard/events` | cleaner and forwarder |
| `dashboard/api` | the API part |

## Module: events, cleaner (`dashboard/events/cleaner`)

**Responsibility.** Read LnP's topics, build clean events from allowed details only, match payments to licence applications, write to
`TELEMETRY_TOPIC_OUT`.
**Dependencies.** Kafka (read LnP's topics, write its own), Kafka Streams state in `TELEMETRY_STATE_DIR`.

| Class | Key methods and role |
|---|---|
| `EventsRunner` | `start()` schedules `startWhatIsStopped()` every 60 s: checks the PostHog key once, starts the forwarder's listeners and the cleaner if stopped; never stops the service |
| `Cleaner` | `startIfStopped()`, `state()`, `counts()`; runs the Kafka Streams topology; starts again when it stopped or when a missing account topic appears |
| `CleanerTopology` | `build()`: read, map, key by account, write; with an empty `TELEMETRY_LICENCE_BUSINESS_SERVICES` payments go through the matcher |
| `EventMapper` | turns one LnP message into zero or more clean events; `ALLOWED` is the only place that decides which details may leave; never throws, never logs content |
| `PaymentMatcher` | sends a payment only when a licence message with the same account, service and application key was seen; a payment waits up to `TELEMETRY_PAYMENT_MATCH_WAIT_MINUTES`, then is dropped |
| `AccountTopics` | finds account topics Kafka does not have, so the others are still read |
| `Uuid5` | name-based ids: event id from the content; application key from the number and `TELEMETRY_INSTANCE_SECRET` |

### Which messages become which events

| LnP topic | LnP message | Clean event | Details kept (besides the common ones) |
|---|---|---|---|
| `certificate-lifecycle-events` | `CERTIFICATE_APPLIED` | `application_submitted` | `account_id`, `certificate_type_code`, `initial_status`, `application_key` |
| same | transition to approved or issued with a certificate number | `certificate_issued` | `account_id`, `certificate_type_code`, `is_documents_complete`, `application_key` |
| same | other transitions, updates, suspensions, revocations, reinstatements | `application_status_changed` | `account_id`, `certificate_type_code`, `lifecycle_event`, `status`, `moved_by`, `application_key` |
| `billing-create-payment` | `PAYMENT_CREATE`, settled | `payment_completed` | `account_id`, `business_service_code`, `payment_mode`, `application_key`. No amount |
| same | `PAYMENT_CREATE`, cancelled or dishonoured | `payment_cancelled` | `account_id`, `business_service_code`, `application_key` |
| account topics (`TELEMETRY_TOPIC_ACCOUNT`) | create / update with an active flag / delete | `account_created`, `account_status_changed`, `account_deleted` | `account_id`; `is_active` for a change |

Common details on every event: schema version, partner id, instance id, environment, product version, producer, count, and the PostHog
flags `$process_person_profile = false` and `$geoip_disable = true`. An account code that does not look like one becomes `unknown_account`.

| Error | What happens | Recovery |
|---|---|---|
| Message that does not fit | dropped, counted (`messages_dropped`, `messages_unreadable`) | none needed |
| Event with a detail outside the allow-list | held back, counted (`events_rejected_by_allow_list`) | a code fault: fix the mapper |
| Account topic missing | others read, `account_topics_missing` counted, warning logged | read within about a minute after the topic is made |
| Kafka away, or the streams stopped | cleaner state shows it; health stays `UP` | `EventsRunner` starts it again every minute |

## Module: events, forwarder (`dashboard/events/forwarder`)

**Responsibility.** Send each clean event to PostHog with the server mark; retry; send a sign of life.
**Dependencies.** Kafka (group `TELEMETRY_GROUP_ID`), PostHog's capture address.

| Class | Key methods and role |
|---|---|
| `ForwarderKafka` | consumer, retry topics `-retry-0` to `-retry-3` (one per wait in `TELEMETRY_RETRY_SCHEDULE_MS`), dead-letter topics `-dlt` and `-4xx-dlt`; an offset is committed only after PostHog accepted the event or it was written to a retry or dead-letter topic |
| `Forwarder`, `Delivery` | send one event; 2xx done; 400 or 413 straight to `-4xx-dlt`; anything else retried; a 429 with a short `Retry-After` is waited out first |
| `PostHogClient` | posts to PostHog with the project key; adds the server mark at this last step |
| `Heartbeat` | every `TELEMETRY_HEARTBEAT_MS` sends `telemetry_heartbeat` (sent, waiting, oldest wait, dead-lettered); none while reading has stopped |
| `KeyCheck` | checks the project key once at start (a wrong key is accepted silently by PostHog's capture address) |
| `TokenProvider`, `ScheduleBackOff` | only for a gateway with OAuth2 in front of PostHog; the retry waits |
| `KafkaAway` (PR 206) | Kafka clients keep trying the brokers they know, waiting up to 30 s between tries, so the log stays small while Kafka is away |

| Error | Status | Recovery |
|---|---|---|
| PostHog down, 5xx, 401/403, 408, 429 | retried | after 5 min, 1 h, 2 h, 10 h, then `digit-product-telemetry-dlt` |
| Event refused as not valid | 400, 413 | `digit-product-telemetry-4xx-dlt`, no retry |
| Wrong project key at start | 401 from the key check | the events part does not run; log names it; tried again every minute |

## Module: API part (`dashboard/api`)

**Responsibility.** Check the token, decide the scope, fill and run queries, hold answers.
**Dependencies.** Keycloak (signing keys), PostHog query API (personal key).

| Class | Key methods and role |
|---|---|
| `controller/DashboardController` | `me`, `settings`, `list`, `figure`, `detail`, `status`; one audit line per number or list asked |
| `service/Figures` | loads every `.sql` at start; `sql()` and `detailSql()` fill in instances, environment, period, server mark, eGov's day limits; `Period` (7, 30, 90, all) |
| `service/QueryFiles` | reads the files, puts the shared parts (`queries/parts`) in place, writes out business-day sums |
| `service/Scope` | `of(token)`: role `egov-viewer` = everything, else the `instances` claim; `narrow()` lets a request narrow, never widen |
| `service/Warmup` | at start: checks the stored copies exist and carry marked events, then asks every number for eGov and each installation |
| `client/PostHogQueries` | `run()`: held answer at once, background refresh when old; at most 3 at once, hourly cap, read-budget floor; drops answers not asked for 7 x `DASHBOARD_KEEP_WARM_HOURS`; `hideMark()` removes the server mark from any PostHog error text |
| `config/SecurityConfig` | own `SecurityFilterChain` for `/sandbox/dashboard/**`: access token from this realm and client, no session, no cookie |
| `config/RequestLimitFilter` | 300 requests a minute per user, after the token check |
| `config/DashboardSettings` | the settings and their check |
| `exception/GlobalExceptionHandler` | the module's errors, limited to its own package |

Queries live in `src/main/resources/queries`: `base.sql` (shared steps), `figures/` (one file per number, with `-- title:` and `-- kind:`),
`lists/` (`accounts`, `services`, `service_steps`; `admin_tasks` in PR 206), `parts/` (pieces several queries use). Every query reads the
stored copies.

| Scenario | Status | Body, recovery |
|---|---|---|
| wrong period, environment, installation or account id | 400 | `{"error": "..."}` |
| no token, wrong or expired token, other realm or client | 401 | no body; the page signs in again |
| no installations in the login, or outside its scope; `/status` and `/stats` for a non-eGov user | 403 | `{"error": "..."}` |
| unknown number or list | 404 | `{"error": "..."}` |
| too many requests from one user | 429 | `{"error", "retryAfterSeconds"}` and `Retry-After` |
| Keycloak's keys cannot be read | 503 | "logins cannot be checked now" |
| PostHog limiting and no earlier answer held | 503 | `Retry-After` |
| PostHog failed and nothing held | 500 | the card shows that this number could not be read; the others work |

## Module: Help assistant page (In an open PR)

| Piece | Role |
|---|---|
| `queries/lists/admin_tasks.sql` (backend PR 206) | per account, the console events "Service published", "Users created", "Theme confirmed" of the last 92 days, as tasks `go_live`, `add_user`, `change_theme` with their time |
| `screens/Assistant.tsx` (UI PR 220) | the page; eGov view only; hidden when the assistant module is off or refuses the login |
| `model/tasks.ts` (UI PR 220) | `doneWithinADay()`: per task, questions about it and how many were followed by that task in the same account within 24 hours |
| `api/client.ts` (UI PR 220) | reads `/sandbox/assistant/v1/review/summary`, `/review/questions`, `/review/tasks` from the assistant module (its own API, documented with the admin assistant) with the same sign-in |

What the page counts: [14-every-number.md, Help assistant page](14-every-number.md#help-assistant-page-in-an-open-pr).

## The pages

| In `apps/sandbox/src/partner-dashboard` | Role |
|---|---|
| `main.tsx`, `auth/keycloak.ts` | sign in before anything is shown; PKCE `S256`; token in memory only, renewed when under 30 s are left |
| `config.ts` | `PAGE` = `/partner-dashboard/`, `API` = `/sandbox/dashboard/v1`; Keycloak address, realm and client from the container's `VITE_PARTNER_DASHBOARD_*` variables |
| `api/client.ts`, `api/hooks.ts` | the only way to get data; one retry with a fresh token after a 401; answers kept 5 minutes; waits `Retry-After` on 429 and 503 |
| `App.tsx` | addresses `/`, `/instances/:id`, `/accounts`, `/accounts/:id`, `/accounts/:id/services/:sid`, `/going-live`, `/usage`, `/citizens`, `/services`, `/data-health` (eGov only); `/assistant` (eGov only, PR 220) |
| `screens/`, `components/`, `model/` | one file per page; shell, cards, filters, the partner and environment bar; tables turned into accounts, licences and weeks |
| `locales/en.json` | every text, with each number's name, meaning and source |

What a person may see is decided by the API from the token; hiding a page in the menu is a convenience. The website's nginx serves the page
with a Content-Security-Policy that allows only the site's own scripts and connections to the site and to Keycloak.

## Database schema

None. The dashboard has no database and no migration image. What it keeps, and where: [08, Privacy screening](08-security-and-privacy.md#privacy-screening-dpia).

## API surface

Seven calls under `/sandbox/dashboard/`, all `GET`, plus the shared health check. Table: [09-api.md](09-api.md).

## Configuration parameters

From `application.properties`, `DashboardSettings` and `EventsSettings`. "Required" means the service does not start without it, and the
log names it. Settings marked secret go in a Kubernetes Secret; their values are never written anywhere else.

### Required

| Setting | Meaning |
|---|---|
| `KEYCLOAK_ISSUER_URI` | Keycloak address followed by `/realms/partner-dashboard`; must equal the token's `iss` |
| `POSTHOG_PROJECT_ID` | the PostHog project the API reads |
| `POSTHOG_PERSONAL_API_KEY` (secret) | personal key with "Query: Read" |
| `TELEMETRY_DESTINATION_URL` | PostHog's capture address (must start with `http://` or `https://`) |
| `TELEMETRY_PROJECT_KEY` (secret) | PostHog project key, for sending |
| `TELEMETRY_SERVER_MARK` (secret) | 32 to 128 letters and digits; one value used by both parts |
| `TELEMETRY_INSTANCE_SECRET` (secret) | scrambles application numbers; never change it |
| `SPRING_KAFKA_BOOTSTRAP_SERVERS` | Kafka address (the name LnP's other services use) |
| `DASHBOARD_INSTANCES` | installations shown, `;`-separated, each `instance|partner|environment|website` |
| `TELEMETRY_INSTANCE_ID`, `TELEMETRY_PARTNER_ID`, `TELEMETRY_ENVIRONMENT` | this installation, stamped on every event; environment is `sandbox`, `uat` or `production` |
| `DASHBOARD_STALL_DAYS`, `DASHBOARD_DORMANT_DAYS`, `DASHBOARD_TARGET_BUSINESS_DAYS`, `DASHBOARD_FRESHNESS_WINDOW_MINUTES`, `DASHBOARD_FRESHNESS_TARGET_MINUTES` | eGov's day and minute limits; default 0, which stops the start until set (sandbox values: 10, 30, 5, 15, 60) |

### With a default

| Setting | Default | Meaning |
|---|---|---|
| `DASHBOARD_ENABLED` | `true` | `false`: nothing of the module starts, none of its settings are needed |
| `SERVER_PORT` | `8080` | the service's port (shared) |
| `POSTHOG_HOST` | PostHog's US cloud | the PostHog app address the API reads from |
| `DASHBOARD_HEADLINE_ENVIRONMENT` | `production` | where use counts when no environment is chosen |
| `DASHBOARD_EXCLUDED_ACCOUNTS` | empty | accounts left out of every number, `,`-separated |
| `DASHBOARD_EGOV_ROLE` | `egov-viewer` | the role that sees everything |
| `KEYCLOAK_CLIENT_ID` | `partner-dashboard` | tokens for another client are refused |
| `DASHBOARD_REFRESH_MINUTES` | `15` | how often held answers are read again |
| `DASHBOARD_LIVE_REFRESH_MINUTES` | `5` | the same for minute-level health numbers |
| `DASHBOARD_KEEP_WARM_HOURS` | `24` | a number nobody asked for this long is no longer refreshed |
| `DASHBOARD_WARM_AT_START` | `true` | ask every number at start |
| `DASHBOARD_QUERY_WAIT_SECONDS` | `120` | longest wait for one PostHog answer |
| `DASHBOARD_POSTHOG_CONCURRENCY` | `3` | queries at the same time |
| `DASHBOARD_POSTHOG_REQUESTS_PER_HOUR` | `1800` | background refreshing pauses at this many (PostHog allows 2,400 for the whole project) |
| `DASHBOARD_BUDGET_FLOOR_MB` | `2000` | refreshing pauses below this much hourly read budget |
| `DASHBOARD_REQUESTS_PER_USER_PER_MINUTE` | `300` | per user, per pod |
| `TELEMETRY_ENABLED` | `true` | `false` pauses reading and sending only |
| `TELEMETRY_PRODUCT_VERSION` | `unknown` | LnP's version, on every event |
| `TELEMETRY_TOPIC_CERTIFICATE` | `certificate-lifecycle-events` | LnP's licence topic |
| `TELEMETRY_TOPIC_PAYMENT` | `billing-create-payment` | LnP's payment topic |
| `TELEMETRY_TOPIC_ACCOUNT` | empty | account topics, `,`-separated (sandbox: `account-create-tenant,account-update-tenant,account-delete-tenant`) |
| `TELEMETRY_TOPIC_OUT` | `digit-product-telemetry` | the clean topic; retry and dead-letter topics start with this name |
| `TELEMETRY_LICENCE_BUSINESS_SERVICES` | empty | empty: payments matched to licence applications; a list or `*`: those codes |
| `TELEMETRY_PAYMENT_MATCH_WAIT_MINUTES` | `10` | 1 to 1440 |
| `TELEMETRY_STATE_DIR` | `sandbox` in the temp folder | Kafka Streams working files; Kafka keeps a copy |
| `TELEMETRY_APPLICATION_ID` | `digit-telemetry-cleaner` | cleaner's name in Kafka (`-matching` is added in matching mode) |
| `TELEMETRY_GROUP_ID` | `digit-telemetry-forwarder` | forwarder's group |
| `TELEMETRY_KEY_CHECK` | `true` | check the project key at start |
| `TELEMETRY_RETRY_SCHEDULE_MS` | `300000,3600000,7200000,36000000` | waits before each retry |
| `TELEMETRY_RETRY_MAX_WAIT_MS` | `300000` | longest `Retry-After` waited out |
| `TELEMETRY_HEARTBEAT_MS` | `300000` | sign-of-life interval |
| `TELEMETRY_DESTINATION_AUTH` | empty | only for a gateway in front of PostHog that wants a fixed header |
| `TELEMETRY_AUTH_TOKEN_URL`, `TELEMETRY_AUTH_CLIENT_ID`, `TELEMETRY_AUTH_CLIENT_SECRET` (secret), `TELEMETRY_AUTH_SCOPE` | empty | only for a gateway that wants an OAuth2 token |
| `KAFKA_SECURITY_PROTOCOL`, `KAFKA_SASL_MECHANISM`, `KAFKA_SASL_USERNAME`, `KAFKA_SASL_PASSWORD` (secret) | no login | only if Kafka needs a login |
| `KAFKA_SSL_TRUSTSTORE_LOCATION`, `KAFKA_SSL_TRUSTSTORE_PASSWORD` (secret), `KAFKA_SSL_TRUSTSTORE_TYPE` | empty; `PKCS12` | only for a private certificate |

The pages read `VITE_PARTNER_DASHBOARD_KEYCLOAK_URL` (required), `VITE_PARTNER_DASHBOARD_KEYCLOAK_REALM` and `VITE_PARTNER_DASHBOARD_KEYCLOAK_CLIENT_ID` (both default `partner-dashboard`) from the
website's container. The base variant has the same settings, plus `DASHBOARD_CONTEXT_PATH`, `DASHBOARD_FORWARD_HEADERS`, a client secret
for its confidential client, and its own ports ([base README](https://github.com/kansalshivam/lnp-partner-dashboard#settings)).
