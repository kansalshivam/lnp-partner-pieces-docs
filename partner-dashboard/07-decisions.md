# 07. Decisions

**Host:** LnP on DIGIT; on the sandbox, the `dashboard` module of the `sandbox` service. These are the architecture decisions of that part,
in MADR shape. Each was checked against the code.

## ADR-1. Push only: no database, never read LnP's or a partner's database

- **Status:** Accepted. In force in every variant.
- **Context.** The numbers need data from every account. A partner's or the product's database is not the dashboard's to read, and LnP must
  not change for it.
- **Options considered.**
  - *Read LnP's database.* Pro: every fact available. Con: access to data stores that belong to others; couples the dashboard to LnP's schema.
  - *Ask LnP's APIs.* Pro: official contracts. Con: load on LnP; per-account logins; new APIs for counts that do not exist.
  - *Listen to Kafka and the screen events LnP already sends; PostHog stores and counts.* Pro: no change to LnP, no data store of others.
    Con: only what LnP sends can be counted.
- **Decision.** The third. Keycloak holds logins; the API holds answers in memory only. No `-db` image.
- **Consequences.** Positive: nothing to migrate or back up; LnP is unaware of the dashboard. Negative: a fact not in a message (for example
  whether an account came through a partner) needs a change on LnP's side first. Risk: answers are lost on restart and read again at start.

## ADR-2. A server mark on every backend event

- **Status:** Accepted. Improved variant.
- **Context.** Screen events reach the same PostHog project straight from browsers, which cannot hold a secret, so the project alone
  cannot tell a backend event from this service apart from any other.
- **Options considered.**
  - *Trust every event with the right name.* Pro: simple. Con: counts can be faked.
  - *A separate PostHog project for backend events.* Pro: clean split. Con: screen and backend events could no longer be joined in one query.
  - *A secret mark added by the forwarder, counted only when present.* Pro: same project, fakes ignored. Con: anyone who can read the
    project can see the mark.
- **Decision.** The forwarder adds `TELEMETRY_SERVER_MARK` (32 to 128 letters and digits) at the last step; every query counts backend
  events only with it.
- **Consequences.** Positive: accounts, applications, certificates and payments count only when they came from this service. Negative:
  screen events cannot carry a secret, so numbers from screens stay estimates. Risk: changing the mark stops earlier events from counting;
  keep PostHog membership small.

## ADR-3. A topic between the cleaner and the forwarder

- **Status:** Accepted. Every variant.
- **Context.** PostHog can be down for hours; LnP's messages must still be read and nothing lost.
- **Options considered.**
  - *Clean and send in one step.* Pro: fewer topics. Con: a PostHog outage stops reading LnP.
  - *A clean topic, with retry and dead-letter topics on the sending side.* Pro: reading goes on; failed events wait in Kafka. Con: seven
    topics of its own to create and two consumer groups to watch.
- **Decision.** The second: `digit-product-telemetry`, `-retry-0` to `-retry-3`, `-dlt`, `-4xx-dlt`.
- **Consequences.** Positive: an outage of up to about 13 hours is absorbed. Negative: more topics. Risk: events in `-dlt` need copying back
  after a longer outage; ids keep them from counting twice.

## ADR-4. Its own Keycloak realm, `partner-dashboard`

- **Status:** Accepted. Every variant; the client type differs (base confidential, improved public with PKCE).
- **Context.** An LnP login belongs to one account. The dashboard shows all accounts.
- **Options considered.**
  - *LnP's account logins.* Pro: one login. Con: a senior user of one account could reach the cross-account view.
  - *A separate realm.* Pro: no LnP login opens the dashboard and the dashboard's login opens nothing in LnP. Con: a second login to manage.
- **Decision.** Realm `partner-dashboard`: role `egov-viewer` for everything, attribute `instances` (admin-only) for a limited view, 5-minute
  tokens, brute-force protection.
- **Consequences.** Positive: clean separation. Negative: users and password rules are managed in one more place. Risk: password policy and
  one-time codes are left to whoever runs Keycloak.

## ADR-5. One general sandbox service, with the dashboard as a module

- **Status:** Accepted. Improved variant.
- **Context.** The sandbox holds more than the dashboard (for example the help assistant).
- **Options considered.**
  - *Separate services per part (cleaner, forwarder, dashboard).* Pro: the internet-facing pod never reads Kafka. Con: one more service per
    feature to build and deploy.
  - *One service, one module per feature.* Pro: one image and one chart; the next feature is a module. Con: the internet-facing pod also
    reads LnP's full messages and holds the Kafka login; a restart pauses every module.
- **Decision.** One service `sandbox`; module `dashboard` with its own addresses, login rule, settings, health entry and switch
  (`DASHBOARD_ENABLED`). Kafka, topic or key trouble restarts only the events part.
- **Consequences.** Positive: easy to extend and to switch off. Negative: one pod with both jobs; a wrong dashboard setting stops the whole
  service from starting. Risk: the pod needs a locked-down container (set in the chart) and tight network rules (from the host).

## ADR-6. Three stored copies in PostHog, answers held in memory

- **Status:** Accepted. Every variant.
- **Context.** Reading all raw events for every number is slow, and PostHog's query limits (3 at once, 2,400 requests an hour, an hourly read
  budget) are shared by the whole project.
- **Options considered.**
  - *Query raw events on every page view.* Pro: always fresh. Con: slow; uses up the limits.
  - *Stored copies plus held answers refreshed in the background.* Pro: fast pages, a fraction of the budget. Con: numbers lag up to about
    15 minutes; the copies must be created once per project.
- **Decision.** `lnp_backend_events`, `lnp_screen_events`, `lnp_event_ids`, refreshed every 15 minutes; answers held and refreshed while
  asked in the last 24 hours; hourly cap and budget floor.
- **Consequences.** Positive: pages answer from memory. Negative: one pod (more pods would ask PostHog again). Risk: another reader of the
  same copies means no column it uses may be removed.

## ADR-7. Payments matched to licence applications

- **Status:** Accepted. Every variant.
- **Context.** Billing is shared by other products; a list of billing codes breaks silently when another product starts to use billing.
- **Options considered.**
  - *A list of licence billing codes.* Pro: simple. Con: must be kept up to date; misses renewal codes.
  - *Send a payment only if a licence message with the same account, service and application was seen.* Pro: the licence service's own
    test; no list. Con: Kafka Streams stores and three internal topics.
- **Decision.** Matching by default (empty `TELEMETRY_LICENCE_BUSINESS_SERVICES`); a payment waits up to 10 minutes.
- **Consequences.** Positive: another product's payments never leave the cluster. Negative: the store of seen applications grows until a pruning rule is added (roadmap).
  Risk: a cancelled payment for an application older than Kafka's retention can be missed.

## ADR-8. Partner = reseller, scoped in the API, fail closed

- **Status:** Proposed. Partner portal view.
- **Context.** The first design treated a partner as an installation. eGov runs one product instance used by many reseller partners, and a
  partner must never see another partner's data.
- **Options considered.**
  - *Stamp the partner on every event in the cleaner.* Pro: one filter in queries. Con: covers only new events; a wrong tag cannot be fixed
    for the past.
  - *Look up partner to accounts from the account service at answer time.* Pro: data path unchanged; the account service stays the truth.
    Con: depends on a list that does not exist yet.
- **Decision.** The look-up, held in memory and refreshed on a timer; the portal's server calls with its own key and the portal's partner
  id; an unknown partner or a failed look-up gets nothing, never everything.
- **Consequences.** Positive: cleaner, forwarder and PostHog copies do not change. Negative: per-partner queries grow with partners. Risk:
  today an empty installation list means "all"; the partner filter must never inherit that, and needs its own test.
