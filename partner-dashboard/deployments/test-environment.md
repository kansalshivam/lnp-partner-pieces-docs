# Deployment: eGov's test environment

**State: Running.** Variant: base, built for the LnP product app. Data path running since 4 Nov 2026.

**Host:** LnP on eGov's test environment. The dashboard runs as three services beside LnP's own: it reads LnP's Kafka topics and LnP's
screen events in PostHog, and serves its pages at `/partner-dashboard/`.

## What runs

| Piece | Image | Came in by |
|---|---|---|
| Dashboard 0.2.0 (API and pages) | `egovio/telemetry-dashboard:0.2.0-584239e` | eGov's release route: LnP repo branch [`release/0.2.0`](https://github.com/digitnxt/license-certificate/tree/release/0.2.0/services/telemetry), Helm chart [`charts/digit3/lpms/telemetry-dashboard`](https://github.com/egovernments/helm-charts/tree/master/charts/digit3/lpms/telemetry-dashboard), Kargo |
| Cleaner 0.1.3 | `easeac/digit-telemetry-cleaner:0.1.3` | an image line in DIGIT-DevOps' environment file |
| Forwarder 0.1.0 | `easeac/digit-telemetry-forwarder:0.1.0` | an image line in DIGIT-DevOps' environment file |

`easeac` is a personal Docker Hub account. Security-only updates exist there and are not deployed: cleaner 0.1.4 and forwarder 0.1.1.

## What it shows

The eGov view (role `egov-viewer`) and the partner view (Keycloak attribute `instances`), where a partner is an installation. Sign-in is
through the realm `partner-dashboard` with a confidential client; the dashboard service handles the sign-in itself.

## The final tested package (held)

A package that brings the cleaner and forwarder onto eGov's release route beside the dashboard (LnP repo, helm-charts and Kargo) is built
and tested (results in [10-tests.md](../10-tests.md#base-variant-lnp-product-app)) and not pushed. It waits for the partner API: if that API
gives the accounts of each partner, the package goes ahead as tested and the partner view is built on top of it
([partner-portal.md](partner-portal.md)).

## What it needs

LnP's Kafka topics on that environment; a Keycloak realm `partner-dashboard` with a client secret; a PostHog project key and a personal
read key; the ingress for `/partner-dashboard/`. Settings: [base README](https://github.com/kansalshivam/lnp-partner-dashboard#settings).
