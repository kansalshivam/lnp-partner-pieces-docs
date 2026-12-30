# 04. High-level design

**Host:** LnP on DIGIT. The partner dashboard sits beside LnP and only reads what LnP already sends. On the DIGIT sandbox it is the
`dashboard` module of the general `sandbox` service plus one page of the sandbox website; other modules (for example the help assistant)
sit beside it in the same service.

## Overview

LnP's services write messages to Kafka and LnP's apps send screen events to PostHog. The dashboard adds two things: an **events part** that
turns LnP's Kafka messages into small clean events in PostHog, and an **API part with pages** that asks PostHog for the numbers and shows
them to signed-in users. PostHog stores and counts; Keycloak holds the logins; the dashboard holds answers in memory only.

## Architectural design

```mermaid
graph LR
  subgraph HOST["LnP (the host product)"]
    SVC["LnP services<br/>licences, billing, accounts"]
    APPS["LnP apps<br/>admin console, staff app,<br/>citizen website, verification page"]
    K[("Kafka")]
  end

  subgraph SB["sandbox service (one pod)"]
    subgraph DM["module dashboard (our part)"]
      CL["cleaner"]
      FW["forwarder"]
      API["API part<br/>/sandbox/dashboard/v1"]
    end
    OTHER["other modules<br/>(help assistant)"]
    COMMON["common: /sandbox/health,<br/>refuse unknown addresses"]
  end

  subgraph WEB["sandbox website"]
    PAGE["page /partner-dashboard/<br/>(our part)"]
  end

  KC["Keycloak<br/>realm partner-dashboard"]
  PH[("PostHog project<br/>events + 3 stored copies")]
  ING["ingress"]
  USER["eGov user's browser"]

  SVC -->|"writes messages (Kafka)"| K
  K -->|"reads LnP topics (Kafka, read only)"| CL
  CL -->|"writes clean events (Kafka)"| K
  K -->|"reads clean events (Kafka)"| FW
  FW -->|"sends events with server mark (HTTPS)"| PH
  APPS -->|"send screen events (HTTPS)"| PH
  API -->|"runs queries (HTTPS, read only)"| PH
  USER -->|"loads page (HTTPS)"| PAGE
  PAGE -->|"signs in, PKCE (HTTPS)"| KC
  PAGE -->|"calls API with Bearer token (HTTPS)"| ING
  ING -->|"routes /sandbox/ (HTTP)"| API
  API -->|"fetches signing keys (HTTPS)"| KC
  PAGE -.->|"Help assistant page reads review counts (HTTPS, In an open PR)"| OTHER
```

### Components overview

| Component | Where | What it does |
|---|---|---|
| Cleaner | `dashboard/events/cleaner` | reads LnP's topics, keeps only allowed details, scrambles application numbers, matches payments to licence applications, writes clean events to `digit-product-telemetry` |
| Forwarder | `dashboard/events/forwarder` | reads clean events, adds the server mark, sends each to PostHog, retries, sends a sign of life every 5 minutes |
| API part | `dashboard/api` | checks the token, works out what the caller may see, fills one query per number, holds answers in memory, refreshes them in the background |
| Pages | sandbox website, `apps/sandbox/src/partner-dashboard` | sign-in, menus, cards, tables; each card asks for its own number |
| PostHog stored copies | `services/sandbox/posthog` | three saved queries PostHog refreshes every 15 minutes: `lnp_backend_events`, `lnp_screen_events`, `lnp_event_ids` |
| Keycloak realm `partner-dashboard` | `docs/services/sandbox/keycloak-realm.json` | users, role `egov-viewer`, attribute `instances`, public client with PKCE |
| Common (shared by every module) | `org.egov.sandbox.common` | health check that asks each module, refusal of addresses no module owns, settings check |

## Design considerations

- **Read only on LnP.** One more Kafka consumer; no API calls into LnP, no database reads, no writes to LnP's topics.
- **No database.** PostHog stores and counts, Keycloak holds logins, the API holds answers in memory.
- **Privacy by construction.** Each event is built from an allow-list; anything else cannot be written.
- **Part of a bigger product.** Own addresses (`/sandbox/dashboard/...`), own login rule, own settings, own health entry, own switch. Kafka,
  topic or PostHog trouble restarts only the events part, never the service.
- **PostHog's limits are shared.** Answers held in memory, one query for many identical requests, at most 3 at once, an hourly cap and a
  read-budget floor.
- **One pod.** Each pod holds its own answers and request count; more pods only for more events, up to the number of partitions (3).
- **Trade-off of one service.** The pod open to the internet also reads LnP's full Kafka messages and holds the Kafka login. It is
  locked down (non-root, read-only root file system, no capabilities) and needs tight network rules.

## Data design

### High-level data flow

1. LnP's services write messages to Kafka as they always do.
2. The cleaner keeps only the allowed details, scrambles the application number, and writes a small event to `digit-product-telemetry`.
3. The forwarder sends each event to PostHog with the server mark. While PostHog is down, events wait in retry topics.
4. The LnP apps send their own screen events to the same PostHog project.
5. PostHog refreshes the three stored copies every 15 minutes.
6. The API asks one query per number and scope, counting only backend events that carry the server mark, and holds the answer.
7. The page asks the API for each number with the user's token.

### Key data entities

| Entity | Holds | Where |
|---|---|---|
| Clean event | event name, account code, service code, status or kind of change, scrambled application key, installation, partner, environment, time, server mark | PostHog |
| Sign of life (`telemetry_heartbeat`) | events sent, waiting, dead-lettered, oldest wait, installation | PostHog |
| Screen event (LnP's) | app, account, service, template, set-up step, anonymous person and session id | PostHog |
| Stored copy | the columns the numbers need, from the two kinds of events | PostHog |
| Number (figure) | a small table: `columns`, `rows`, `asOf` | API memory |
| List (detail) | accounts, services, service steps; `admin_tasks` In an open PR | API memory |
| Installation | `instance|partner|environment|website`, from `DASHBOARD_INSTANCES` | setting |

## Technology stack

| Layer | Technology |
|---|---|
| Backend | Java 25, Spring Boot 4.1, Kafka Streams (cleaner), Spring Kafka with retry topics (forwarder), Spring Security resource server |
| Pages | React, React Router, TanStack Query, keycloak-js, Vite, i18next |
| Events store and counting | PostHog (HogQL queries over three saved views) |
| Sign-in | Keycloak, realm `partner-dashboard` |
| Messaging | Kafka |
| Deployment | Docker image, Helm charts `license-sandbox-backend` and `license-sandbox` in `egovernments/helm-charts`, eGov's build pipeline and Kargo |

## Deployment architecture

| Item | Value |
|---|---|
| Pods | 1, update strategy `Recreate` |
| Port | 8080 |
| Probes | liveness and startup `/sandbox/health` (3 minutes to start), readiness `/sandbox/health/readiness` |
| Resources | memory 896Mi request, 1792Mi limit |
| Container | user 1001; read-only root file system with an empty `/tmp`; no privilege escalation; all capabilities dropped |
| Ingress | `/sandbox/` straight to the service, not through LnP's API gateway (the gateway knows LnP's logins, not this realm's) |
| Pages | same host name, served by the sandbox website's nginx; the service sends no CORS headers |
| Must reach | Kafka, Keycloak, PostHog over the internet |

Where each variant runs: [deployments/](deployments/sandbox.md).

## Variants: what differs and why

| Aspect | Base (LnP product app) | Improved (sandbox) | Why the improved variant does it this way |
|---|---|---|---|
| Shape | three services: cleaner, forwarder, dashboard | one module of the general `sandbox` service, one image | the sandbox hosts several features; the next one is a module, not a new service |
| Addresses | dashboard at `/partner-dashboard/`, API `/partner-dashboard/v1/...` | API `/sandbox/dashboard/v1/...`; page `/partner-dashboard/` on the sandbox website | the shared name belongs to the host; leaves room for `/sandbox/<module>/` |
| Pages | served by the dashboard service | a page of the sandbox website | one website for the sandbox |
| Sign-in | confidential client with a secret; sign-in and session in the service | public client with PKCE in the browser; token on every call; no session or cookie | no secret in the service; nothing held per user |
| Counters | `/stats` on the cleaner and forwarder, inside the cluster, no login | `/sandbox/dashboard/stats`, role `egov-viewer` only | the pod is open to the internet |
| Health | each service's own health; Kafka trouble can make a service not ready | one `/sandbox/health`, one entry per module; the module is always alive and ready, Kafka's state in the text | Kafka trouble must not take the pages away |
| Kafka, topic or PostHog key trouble | the service stops or restarts | the events part is tried again every minute; pages go on | the pages and other modules share the pod |
| Missing account topic | reading stops | the other topics are read; the missing one is read within about a minute of being made | an account topic can be missing where a feature does not exist yet |
| Server mark | none | every backend event carries a secret mark; only marked events count | events sent from browsers carry no secret, so backend numbers count only events from this service |
| Switch | none | `DASHBOARD_ENABLED` | a module can be taken out without touching the host |
| Query files | figure definitions in one file | one SQL file per number | one number, one small file to read and change |
| Counts | the figure set agreed with eGov | the same set with the corrections of eGov's first sandbox review | review points applied |
| Views used | eGov view and partner view | eGov view only | the sandbox needs the eGov view |

| Aspect | Partner portal view (Planned) |
|---|---|
| Caller | the portal's server, with its own key, server to server; the portal draws its own screens |
| Partner | a reseller with the portal's partner id, not an installation |
| Accounts of a partner | read from the account service, held in memory, refreshed on a timer |
| Unknown partner or failed look-up | answers nothing, never everything |
| Data path | cleaner, forwarder and PostHog copies do not change |
| Product | built on the product (base) variant, for the product's accounts; the sandbox's later fixes brought over where they apply |
