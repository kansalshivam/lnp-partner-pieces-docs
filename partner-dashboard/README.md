# Partner dashboard

**Host:** LnP, eGov's licences and certificates product on DIGIT. The dashboard is one part beside LnP: it listens to LnP's Kafka topics and
shows eGov how accounts move from sign-up to daily use. On the DIGIT sandbox it is the module `dashboard` of the general `sandbox` service,
plus one page (`/partner-dashboard/`) of the sandbox website. Other modules sit beside it there.

## Overview

**What it is.** A read-only view of how far each LnP account (tenant) has come: signed up, set up a service, published it, got its first
application, issued its first certificate, and where it is stuck. It also shows how live accounts are used by office staff and citizens,
and whether data from each installation is arriving.

**What it does.**
- Reads the messages LnP already writes to Kafka (applications, certificates, payments, accounts), keeps only an allow-list of details, and
  sends small clean events to PostHog with a secret server mark.
- Reads the screen events the LnP apps already send to the same PostHog project.
- Gives 65 numbers and a few lists through a read-only API, behind a Keycloak sign-in, and shows them on seven pages plus account, service
  and installation pages. Every card says how its number is counted.

**What it does not do.** It changes nothing in LnP, calls none of LnP's APIs, reads no database and keeps no database of its own. It sends
no names, phones, emails, addresses, form answers, documents or payment amounts. It never shows one citizen's data. It does not act on an
account (no reminders, no set-up changes).

**One worked example: a citizen applies for a licence.**
1. LnP writes its usual message `CERTIFICATE_APPLIED` to the Kafka topic `certificate-lifecycle-events`. LnP needs no change.
2. The dashboard's cleaner reads it and builds a new event `application_submitted` with only the account code, the service code, the first
   status and a scrambled application key. Everything else is dropped.
3. The forwarder sends the event to PostHog and adds the secret server mark on the way out.
4. PostHog refreshes three small stored copies of the events every 15 minutes.
5. At its next refresh the number "Applications submitted" (U01) shows one application more for that account.

## Variants

| | Base | Improved | Partner portal view |
|---|---|---|---|
| Built for | the LnP product app | the DIGIT sandbox (try.digit.org) | each reseller partner, inside eGov's partner portal |
| State | **Running** on eGov's test environment | **Live** on try.digit.org since 17 Dec 2026; two additions **In an open PR** | **Planned**, design only |
| Shape | three services: cleaner, forwarder, dashboard (API and pages in one service) | one module `dashboard` in the general `sandbox` service, one image; pages are a page of the sandbox website | the portal's server calls our API; the portal draws its own screens |
| Code | LnP repo branch [`release/0.2.0`](https://github.com/digitnxt/license-certificate/tree/release/0.2.0/services/telemetry); clean public copy [kansalshivam/lnp-partner-dashboard](https://github.com/kansalshivam/lnp-partner-dashboard) | LnP repo `dev-sandbox`: [`services/sandbox`](https://github.com/digitnxt/license-certificate/tree/dev-sandbox/services/sandbox) and UI [`apps/sandbox/src/partner-dashboard`](https://github.com/digitnxt/license-certificate-ui/tree/dev-sandbox/services/license-certificate-ui/apps/sandbox/src/partner-dashboard) | not written |
| Images | dashboard `egovio/telemetry-dashboard:0.2.0-584239e` (eGov's release route); cleaner `easeac/digit-telemetry-cleaner:0.1.3` and forwarder `easeac/digit-telemetry-forwarder:0.1.0` (an image line in DIGIT-DevOps' environment file) | the sandbox service image, built and released by eGov's pipeline | no change to the data path |
| Views | eGov view and partner view (partner = installation) | eGov view only | partner view (partner = reseller with the portal's partner id) |
| Sign-in | Keycloak realm `partner-dashboard`, confidential client, sign-in handled by the dashboard service (session in memory); also accepts Bearer tokens | Keycloak realm `partner-dashboard`, public client with PKCE in the browser, Bearer token on every call, no session; role `egov-viewer` | the portal's server, with its own key, server to server |
| What only it has | | server mark on every event; module switch `DASHBOARD_ENABLED`; Kafka or PostHog trouble never stops the pages; a missing account topic does not stop reading; corrected counts after eGov's first review. In open PRs: info boxes on every card, Help assistant page | partner to accounts read from the account service; answers nothing for an unknown partner |

What changed between the variants, and why: [04-high-level-design.md, Variants](04-high-level-design.md#variants-what-differs-and-why).

## Pre-requisites

| Needs | Why |
|---|---|
| LnP's Kafka with the topics `certificate-lifecycle-events`, `billing-create-payment` and the account topics | the source of the backend numbers |
| The right to read those topics and to create and write the dashboard's own topics | the clean topic, retry topics, dead-letter topics and the cleaner's internal topics |
| A PostHog project: the one the LnP apps already send screen events to | stores and counts the events |
| A PostHog project key (send) and a personal key with "Query: Read" (read) | sending and reading |
| A personal key with "Data warehouse view: Write", once | to create the three stored copies |
| Keycloak with the realm `partner-dashboard` imported | sign-in |
| An HTTPS ingress that sends `/sandbox/` straight to the service (improved) or `/partner-dashboard/` to the dashboard (base) | the pages and the API on one host |
| Two random secrets that never change: the server mark and the instance secret | which events count; scrambling application numbers |

## Key Functionalities

| Functionality | State |
|---|---|
| Clean events from LnP's Kafka, allow-list only, application numbers scrambled | Live (improved), Running (base) |
| Payments sent only when they belong to a licence application of the same account and service; never an amount | Live, Running |
| Retry when PostHog is down (5 min, 1 h, 2 h, 10 h), then a dead-letter topic; an event sent twice counts once | Live, Running |
| Sign of life every 5 minutes per installation | Live, Running |
| 65 numbers in eight groups, each one SQL file, explained on the page and in [14-every-number.md](14-every-number.md) | Live |
| Pages: Overview, Accounts, Going live, Use after going live, Citizen journey, Services and templates, Data health, plus account, service and installation pages | Live |
| Periods 7, 30, 90 days or all; filters by partner and environment | Live |
| eGov view (role `egov-viewer`) | Live |
| Partner view limited to named installations (attribute `instances`) | Running (base); built but not used (improved) |
| Server mark: only events from this service count | Live (improved only) |
| Module switch, own login rule, own health entry; Kafka or PostHog trouble never stops the pages | Live (improved only) |
| Plain info boxes on every card | In an open PR ([UI 220](https://github.com/digitnxt/license-certificate-ui/pull/220)) |
| Help assistant page: how admins use the help assistant, and whether they did the task within a day | In an open PR ([backend 206](https://github.com/digitnxt/license-certificate/pull/206), [UI 220](https://github.com/digitnxt/license-certificate-ui/pull/220)) |
| Quiet log while Kafka is away | In an open PR ([backend 206](https://github.com/digitnxt/license-certificate/pull/206)) |
| Partner view inside the partner portal (partner = reseller id) | Planned |
| Tag per account: signed up by itself or through a partner | Planned (LnP does not send it today) |

## Deployment Details

| Place | Variant | State | File |
|---|---|---|---|
| DIGIT sandbox, try.digit.org | improved | Live since 17 Dec 2026 | [deployments/sandbox.md](deployments/sandbox.md) |
| eGov's test environment | base | Running | [deployments/test-environment.md](deployments/test-environment.md) |
| eGov's partner portal | partner portal view | Planned | [deployments/partner-portal.md](deployments/partner-portal.md) |

## Configuration Details

Every setting with its meaning and default: [05-low-level-design.md, Configuration parameters](05-low-level-design.md#configuration-parameters).
Health, logs, settings and secrets, what to check when something is wrong: [12-operations.md](12-operations.md). eGov's own deployment guide
for the improved variant: [docs/services/sandbox/sandbox.md](https://github.com/digitnxt/license-certificate/blob/dev-sandbox/docs/services/sandbox/sandbox.md).

## Integration Details

**Integration Scope.** The dashboard plugs into a host in three places: it reads the host's Kafka topics, it uses the host's PostHog project
(where the host's apps already send screen events), and it serves its pages and API on the host's address behind its own Keycloak realm.

**Integration Benefits.**
- The host needs no code change: no new fields, no API calls into it, no database access.
- One view across all accounts, with the numbers explained on the page.
- Its own edges: its own addresses, login, settings, health entry and switch. When it is slow, wrong, down or off, the host and its other
  parts go on.

**Integration Steps (improved variant, as a module of the sandbox service).**
1. Create the three stored copies in the PostHog project (`services/sandbox/posthog/create_views.py`, once per project).
2. Create the dashboard's Kafka topics (`services/sandbox/create-topics.sh`).
3. Import the Keycloak realm `partner-dashboard` and add users with the role `egov-viewer`.
4. Set the dashboard's settings in the Helm values of `license-sandbox-backend` and deploy; route `/sandbox/` straight to the service.
5. Check `/sandbox/health` lists the module `dashboard` with the cleaner `RUNNING`, then open `/partner-dashboard/`.

**Removing it.** Set `DASHBOARD_ENABLED=false`: nothing of the module starts, none of its settings are needed, and its addresses are refused.
LnP and the other sandbox modules are untouched. Its own topics and the PostHog copies can then be deleted. See
[12-operations.md, Rollback and removal](12-operations.md#rollback-and-removal).

## Reference Docs

**Doc Links** (eGov's repos `digitnxt/license-certificate` and `digitnxt/license-certificate-ui` are private; links need eGov access).

| Doc | Link |
|---|---|
| Deployment guide of the sandbox service, with every setting | [sandbox.md](https://github.com/digitnxt/license-certificate/blob/dev-sandbox/docs/services/sandbox/sandbox.md) |
| How to add a number | [add-a-number.md](https://github.com/digitnxt/license-certificate/blob/dev-sandbox/docs/services/sandbox/add-a-number.md) |
| The pages' README | [partner-dashboard/README.md](https://github.com/digitnxt/license-certificate-ui/blob/dev-sandbox/services/license-certificate-ui/apps/sandbox/src/partner-dashboard/README.md) |
| PostHog stored copies | [services/sandbox/posthog/README.md](https://github.com/digitnxt/license-certificate/blob/dev-sandbox/services/sandbox/posthog/README.md) |
| Base variant, public copy with its README | [kansalshivam/lnp-partner-dashboard](https://github.com/kansalshivam/lnp-partner-dashboard) |

**API List.** [09-api.md](09-api.md). Contract: [sandbox.yaml](https://github.com/digitnxt/license-certificate/blob/dev-sandbox/docs/services/sandbox/sandbox.yaml);
Postman: [sandbox.postman_collection.json](https://github.com/digitnxt/license-certificate/blob/dev-sandbox/docs/services/sandbox/sandbox.postman_collection.json);
base: [api/openapi.yaml](https://github.com/kansalshivam/lnp-partner-dashboard/blob/main/api/openapi.yaml).

## Read only your part

| You are | Read |
|---|---|
| Product manager | this page, [01](01-problem-and-scope.md), [02](02-requirements.md), [03](03-success-measures.md), [11](11-user-guide.md), [14](14-every-number.md) |
| DevOps | [12-operations.md](12-operations.md), [deployments/](deployments/sandbox.md), [05, Configuration parameters](05-low-level-design.md#configuration-parameters) |
| Frontend developer | [05, The pages](05-low-level-design.md#the-pages), [09-api.md](09-api.md), [06, flow 4](06-flows.md#4-sign-in-and-one-page) |
| Backend developer | [04](04-high-level-design.md), [05](05-low-level-design.md), [06](06-flows.md), [07](07-decisions.md), [09](09-api.md), [10](10-tests.md) |
| Security or privacy reviewer | [08-security-and-privacy.md](08-security-and-privacy.md) |
| Status and roadmap | [13-status-and-roadmap.md](13-status-and-roadmap.md) |

## Where is everything?

| I want | Open |
|---|---|
| What every number means | [14-every-number.md](14-every-number.md) |
| Why it exists and its scope | [01-problem-and-scope.md](01-problem-and-scope.md) |
| The picture of the parts | [04-high-level-design.md](04-high-level-design.md) |
| What is live, what is in PRs, what comes next | [13-status-and-roadmap.md](13-status-and-roadmap.md) |
| The backend code (improved) | [services/sandbox](https://github.com/digitnxt/license-certificate/tree/dev-sandbox/services/sandbox) |
| The queries, one file per number | [queries/figures](https://github.com/digitnxt/license-certificate/tree/dev-sandbox/services/sandbox/src/main/resources/queries/figures) |
| Which Kafka details are kept | [EventMapper.java](https://github.com/digitnxt/license-certificate/blob/dev-sandbox/services/sandbox/src/main/java/org/egov/sandbox/dashboard/events/cleaner/EventMapper.java) |
| The pages (React) | [apps/sandbox/src/partner-dashboard](https://github.com/digitnxt/license-certificate-ui/tree/dev-sandbox/services/license-certificate-ui/apps/sandbox/src/partner-dashboard) |
| The Keycloak realm | [keycloak-realm.json](https://github.com/digitnxt/license-certificate/blob/dev-sandbox/docs/services/sandbox/keycloak-realm.json) |
| The Helm charts | [license-sandbox-backend](https://github.com/egovernments/helm-charts/tree/master/charts/digit3/lpms/license-sandbox-backend), [license-sandbox](https://github.com/egovernments/helm-charts/tree/master/charts/digit3/lpms/license-sandbox), base [telemetry-dashboard](https://github.com/egovernments/helm-charts/tree/master/charts/digit3/lpms/telemetry-dashboard) |
| The open changes | backend [PR 206](https://github.com/digitnxt/license-certificate/pull/206), pages [PR 220](https://github.com/digitnxt/license-certificate-ui/pull/220) |
