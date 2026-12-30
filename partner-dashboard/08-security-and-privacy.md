# 08. Security and privacy

**Host:** LnP on DIGIT; on the sandbox, the `dashboard` module of the `sandbox` service and its page. This page covers that part only: the
data it reads, sends, keeps and shows, and the threats to it. LnP's own data and the screen events the LnP apps send are LnP's; they appear
only where the dashboard reads them.

## Data protection and privacy

- **Allow-list per event.** A detail not in `ALLOWED` in
  [EventMapper.java](https://github.com/digitnxt/license-certificate/blob/dev-sandbox/services/sandbox/src/main/java/org/egov/sandbox/dashboard/events/cleaner/EventMapper.java)
  cannot leave. An event with any other detail is held back and counted.
- **Never sent:** names, phone numbers, emails, addresses, form answers, documents, payment amounts, user ids, application numbers,
  certificate numbers. Account messages' name and email are dropped.
- **Application key.** A name-based UUID of the application number and the installation's secret (`TELEMETRY_INSTANCE_SECRET`). The same
  application always gets the same key; without the secret it cannot be turned back. The secret never leaves the installation.
- **No profiles, no location.** Every event tells PostHog not to build person profiles and not to look up a location.
- **Counts, not people.** Numbers are counts, times and shares; lists show accounts, services and set-up steps. Different people are counted
  from PostHog's anonymous ids (U13, U16, U17), never named.
- **No database.** Answers live in the pod's memory; the pages keep answers in browser memory for 5 minutes and the token in memory only.

## Roles and data access

| Who | Sees |
|---|---|
| Keycloak user with role `egov-viewer` | every number and list for every installation; `/status` and `/stats` |
| Keycloak user with attribute `instances` | numbers and lists of those installations only (base variant; built but not used on the sandbox) |
| Keycloak user with neither | nothing: 403 |
| Partner portal's server (Planned) | only the accounts of the partner named in the call; nothing for an unknown partner |
| Members of the PostHog project | raw events, including the server mark, and screen events |
| Kafka administrators | LnP's full messages (as today) and the dashboard's topics |

The scope comes from the token only, never from the request. A request may narrow the scope, never widen it. Only a Keycloak administrator
can set `instances` (`unmanagedAttributePolicy: ADMIN_EDIT`).

## Privacy screening (DPIA)

| Data category | Elements | Purpose | Kept how long | Deleted how |
|---|---|---|---|---|
| Clean backend events | account code, service code, status, kind of change, moved by, payment mode, documents complete, application key, installation, time | count progress and use per account | PostHog's retention for the project; the dashboard sets none | PostHog project settings |
| Sign of life | counts of events sent, waiting, dead-lettered; installation | data health | as above | as above |
| Clean events in transit | as above | delivery and retry | Kafka retention of the dashboard's topics | Kafka retention or topic deletion |
| Seen licence applications | account, service, application key, time | match payments | until the cleaner's internal topics are deleted (Kafka Streams store and its changelog topic); a pruning rule is on the roadmap | delete the cleaner's internal topics |
| Waiting payments | as a payment event | match payments | up to 10 minutes | automatic |
| Answers to numbers | counts per account and service | serve pages | in memory; dropped after 7 x 24 hours without a request, or on restart | automatic |
| Audit log | number or list, account if any, user name, view, installations | who looked at what | the cluster's log retention | log retention |
| Users | user name, roles, `instances` | sign-in | until removed | Keycloak administrator |
| Help assistant page (In an open PR) | counts per account; question text of questions to improve, with application numbers replaced by the assistant module; no names | improve the help | kept by the assistant module, not the dashboard | assistant module's retention |

**Screening result.** The dashboard processes no special-category data and sends no direct identifiers out of the installation. The
personal data it touches are the user names of signed-in eGov staff (audit log) and anonymous ids in LnP's own screen events (counted, not
stored by the dashboard). A full DPIA is not indicated for the dashboard on this basis; the screen events and their retention are LnP's
to assess. Not checked: PostHog's retention setting for the project, and Kafka retention of the dashboard's topics on each cluster.

## Threat model

### Trust boundaries

| Boundary | Crossing | Trusted |
|---|---|---|
| Browser to service | HTTPS through the ingress | only a Keycloak access token of this realm and client |
| Service to Keycloak | HTTPS, signing keys | Keycloak's keys |
| Service to Kafka | inside the cluster; encryption and login optional | the cluster network |
| Service to PostHog | HTTPS over the internet | PostHog with the project and personal keys |
| Browser to PostHog (LnP's screen events) | public | nothing: browser events carry no secret |
| Portal server to API (Planned) | HTTPS, server to server | the portal's key; partner id only from it |

### STRIDE per component

| Component | Threat | Protection in the code | How checked |
|---|---|---|---|
| API | **Spoofing:** token from another realm or client, ID token, expired | signature, `iss`, `azp`, `typ` = Bearer, expiry with 10 s allowance; else 401 | `SandboxApiTest` |
| API | **Tampering:** values in a query | installation, account, period, environment checked against patterns or lists; server mark letters and digits only | `FiguresTest`, `ScopeTest` |
| API | **Elevation:** partner widens its scope in the request | `Scope.narrow`: narrow only; else 403 | `ScopeTest` |
| API | **Repudiation:** "I never looked at that account" | `dashboard.audit` line per number and list: user, view, installations, account | code review |
| API | **Information disclosure:** server mark quoted in a PostHog error | `hideMark` replaces it before any log or answer | `PostHogQueriesTest` |
| API | **Information disclosure:** counters or status | `/stats` and `/status` need `egov-viewer` | `SandboxApiTest` |
| API | **Denial of service:** one user floods | 300 a minute per user, after the token check | `RequestLimitFilterTest` |
| API | **Denial of service:** PostHog limits exhausted | held answers, 3 at once, hourly cap, budget floor | `PostHogQueriesTest`, `PostHogHeldAnswersTest` |
| Cleaner | **Information disclosure:** personal data sent | allow-list; fixed fields; held back and counted | `CleanerTopologyTest`, `AccountEventsTest`, `PaymentEventsTest` |
| Cleaner | **Information disclosure:** application number | name-based key with the instance secret | `Uuid5Test` |
| Forwarder | **Spoofing:** made-up backend events in PostHog | server mark; only marked events count | `FiguresTest`; live check on the real project (17 Dec 2026) |
| Forwarder | **Spoofing:** wrong project key silently accepted | `KeyCheck` at start | `KeyCheckTest` |
| Module | **Denial of service** to the host: Kafka away, topic missing, key refused | `EventsRunner` retries; module always alive and ready | `EventsFaultTest`; local Kubernetes break test (20 Dec 2026) |
| Module | **Elevation** across modules | own `SecurityFilterChain` per module; common rule refuses unowned addresses; off means 401 | `DashboardSwitchTest` |
| Container | **Elevation** inside the container | user 1001; read-only root file system; no privilege escalation; all capabilities dropped | chart values; image scan 0 critical, 0 high (15 Dec 2026) |
| Pages | **Information disclosure:** token stolen by a script | token in memory only; Content-Security-Policy allows only the site's own scripts and Keycloak; no cookies | nginx config; browser checks |
| Partner portal call (Planned) | **Information disclosure:** one partner sees another's | partner id only from the portal's key; unknown partner gets nothing | to be tested before release |

### What the host provides

HTTPS on the ingress; network rules that allow the pod only Kafka, Keycloak and PostHog; Kafka encryption and login where the network is not
trusted; password rules and one-time codes in the realm; few members in the PostHog project; the secrets in a Kubernetes Secret.

### Known limits

- Screen events come from browsers and carry no secret; set-up steps, citizen journey and downloads are estimates.
- Next hardening: T04 (events that arrived twice) to count only marked events, like every other backend number.
- One pod holds both the internet-facing API and the Kafka reader ([07, ADR-5](07-decisions.md#adr-5-one-general-sandbox-service-with-the-dashboard-as-a-module)).
- No penetration test is recorded.
