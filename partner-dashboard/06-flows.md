# 06. Flows

**Host:** LnP on DIGIT; on the sandbox, the `dashboard` module of the `sandbox` service and its page in the sandbox website. LnP's own
services and apps appear only where they hand something to the dashboard. Code links are on the `dev-sandbox` branch of
`digitnxt/license-certificate` (backend, `services/sandbox/...`) and `digitnxt/license-certificate-ui` (pages).

## 1. One Kafka message becomes a number

**Services it touches:** LnP licence service (writes, unchanged), Kafka, cleaner, forwarder, PostHog, API part.

1. The licence service writes `CERTIFICATE_APPLIED` to `certificate-lifecycle-events`, as always.
2. The cleaner reads it as its own consumer, keeps the allowed details, scrambles the application number, makes the event id from the content.
3. The cleaner writes `application_submitted` to `digit-product-telemetry`, keyed by account.
4. The forwarder reads it, adds the server mark and sends it to PostHog with the project key.
5. PostHog refreshes the stored copies every 15 minutes.
6. The API asks U01 (only marked events) at its next refresh and holds the answer.

```mermaid
sequenceDiagram
  participant L as LnP licence service
  participant K as Kafka
  participant C as cleaner
  participant F as forwarder
  participant P as PostHog
  participant A as API part
  L->>K: CERTIFICATE_APPLIED (as today)
  K->>C: the message (read only)
  C->>C: allowed details, scrambled key, id from content
  C->>K: application_submitted to digit-product-telemetry
  K->>F: the clean event
  F->>P: event + server mark (HTTPS)
  P-->>F: 2xx
  Note over P: stored copies refreshed every 15 minutes
  A->>P: query U01 (marked events only)
  P-->>A: table, held in memory
```

**Where the code is:** `dashboard/events/cleaner/EventMapper.java`, `CleanerTopology.java`, `dashboard/events/forwarder/PostHogClient.java`,
`queries/figures/U01-applications-submitted-per-account.sql`.

## 2. PostHog is down

**Services it touches:** forwarder, Kafka, PostHog.

1. The forwarder sends an event; PostHog does not answer, or answers 5xx, 401/403, 408 or 429.
2. The event goes to `digit-product-telemetry-retry-0` and is tried again after 5 minutes; then `-retry-1` (1 hour), `-retry-2` (2 hours),
   `-retry-3` (10 hours).
3. After the last try it goes to `digit-product-telemetry-dlt`. An event refused as not valid (400, 413) goes straight to `-4xx-dlt`.
4. Meanwhile the cleaner keeps reading LnP; nothing is lost.

```mermaid
sequenceDiagram
  participant K as Kafka
  participant F as forwarder
  participant P as PostHog
  K->>F: clean event
  F->>P: send
  P--xF: no answer or 5xx, 401/403, 408, 429
  F->>K: retry-0, retry-1, retry-2, retry-3 (5 min, 1 h, 2 h, 10 h)
  F->>K: digit-product-telemetry-dlt after the last try
  Note over F,K: 400 or 413: straight to -4xx-dlt
```

**Where the code is:** `dashboard/events/forwarder/ForwarderKafka.java`, `Delivery.java`, `ScheduleBackOff.java`.

## 3. A payment is matched to its licence application

**Services it touches:** LnP licence service and billing (unchanged), cleaner and its Kafka Streams stores.

1. Every licence message makes the cleaner remember `account | service | application key`.
2. A `PAYMENT_CREATE` arrives; the cleaner looks up the same account, service (bill code without `_RENEWAL`) and key.
3. Found: `payment_completed` or `payment_cancelled` is sent, with no amount.
4. Not found yet: the payment waits up to 10 minutes for the application's next message, then is dropped as another product's.

```mermaid
sequenceDiagram
  participant L as LnP licence service
  participant B as LnP billing
  participant C as cleaner
  participant S as cleaner stores
  L->>C: licence message (account A, service X, application N)
  C->>S: remember A|X|key(N)
  B->>C: PAYMENT_CREATE (A, bill code X, consumer code N)
  C->>S: is A|X|key(N) a licence application?
  S-->>C: yes
  C->>C: payment_completed (no amount)
```

**Where the code is:** `dashboard/events/cleaner/PaymentMatcher.java`, `CleanerTopology.java`.

## 4. Sign-in and one page

**Services it touches:** browser, sandbox website, Keycloak, ingress, API part, PostHog.

1. The page sends the person to Keycloak's sign-in (PKCE `S256`) and comes back with an access token (5 minutes).
2. The page calls `GET /sandbox/dashboard/v1/me` with the token; the API checks it with Keycloak's keys and answers the view.
3. Each card calls `GET /figures/{id}`; a held answer comes at once, else PostHog is asked (up to 120 s).
4. Before each call the token is renewed if under 30 seconds are left.

```mermaid
sequenceDiagram
  participant W as page /partner-dashboard/
  participant KC as Keycloak
  participant A as API part
  participant P as PostHog
  W->>KC: sign in (PKCE)
  KC-->>W: access token
  W->>A: GET /me (Bearer)
  A->>KC: signing keys (first time)
  A-->>W: user, view, instances
  W->>A: GET /figures/A06?period=30
  alt held in memory
    A-->>W: table at once
  else not held
    A->>P: query
    P-->>A: table
    A-->>W: table
  end
```

**Where the code is:** pages `auth/keycloak.ts`, `api/client.ts`; backend `dashboard/api/config/SecurityConfig.java`,
`controller/DashboardController.java`, `client/PostHogQueries.java`.

## 5. The service starts, and Kafka goes away

**Services it touches:** sandbox service, dashboard module, PostHog, Kafka.

1. With `DASHBOARD_ENABLED` true, the module checks every setting; any wrong setting stops the start with one message naming each.
2. `/sandbox/health` answers `UP`; the module is always alive and ready.
3. `Warmup` checks the stored copies carry marked events, then asks every number for eGov and each installation.
4. `EventsRunner` checks the PostHog key, then starts the forwarder and the cleaner; every minute it starts again whatever has stopped.
5. If Kafka goes away, the pages go on; reading starts again by itself (within about half a minute with PR 206).

```mermaid
sequenceDiagram
  participant D as dashboard module
  participant E as EventsRunner
  participant P as PostHog
  participant K as Kafka
  D->>D: check settings
  D->>P: Warmup: copies exist, marked events, ask every number
  E->>P: check project key
  E->>K: start forwarder and cleaner
  loop every minute
    E->>E: start again whatever has stopped
  end
```

**Where the code is:** `dashboard/DashboardModule.java`, `DashboardHealth.java`, `dashboard/api/service/Warmup.java`,
`dashboard/events/EventsRunner.java`, `events/config/KafkaAway.java` (PR 206).

## 6. Help assistant page (In an open PR)

**Services it touches:** page, assistant module (`/sandbox/assistant/v1/review/...`), API part, PostHog.

1. The menu asks the assistant module for its summary; if it is off or refuses the login, the page stays out of the menu.
2. The page shows the summary counts, answer quality and speed, and the questions to improve.
3. For "Did they get it done?" it joins the assistant's answered task questions with `admin_tasks` from the dashboard, per account and task,
   and counts those done within 24 hours.

```mermaid
sequenceDiagram
  participant W as Help assistant page
  participant AS as assistant module
  participant A as dashboard API
  participant P as PostHog
  W->>AS: GET /review/summary?days=30
  AS-->>W: counts (module off or login refused: page hidden)
  W->>AS: GET /review/tasks?days=30
  W->>A: GET /details/admin_tasks
  A->>P: console events, last 92 days
  W->>W: done within 24 hours, per task
```

**Where the code is:** backend [PR 206](https://github.com/digitnxt/license-certificate/pull/206) `queries/lists/admin_tasks.sql`; pages
[PR 220](https://github.com/digitnxt/license-certificate-ui/pull/220) `screens/Assistant.tsx`, `model/tasks.ts`.
