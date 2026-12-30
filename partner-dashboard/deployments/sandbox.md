# Deployment: DIGIT sandbox (try.digit.org)

**State: Live** since 17 Dec 2026. Variant: improved. Last recorded health: `UP`, cleaner `RUNNING`, Kafka 3 brokers (19 Dec 2026).

**Host:** the DIGIT sandbox, where accounts try LnP. The dashboard is the `dashboard` module of the general `sandbox` service and the page
`/partner-dashboard/` of the sandbox website; the help assistant is a second module of the same service (off unless switched on).

## How it was deployed

| Piece | How |
|---|---|
| Backend | LnP repo branch `dev-sandbox`, `services/sandbox`; image built by eGov's build pipeline (`service_folder` = `services`, `service` = `sandbox`); Helm chart [license-sandbox-backend](https://github.com/egovernments/helm-charts/tree/master/charts/digit3/lpms/license-sandbox-backend); promoted by Kargo |
| Pages | LnP UI repo branch `dev-sandbox`, `apps/sandbox`; Helm chart [license-sandbox](https://github.com/egovernments/helm-charts/tree/master/charts/digit3/lpms/license-sandbox) |
| Sign-in | realm `partner-dashboard` imported into the sandbox's Keycloak; users with the role `egov-viewer` |
| PostHog | the three stored copies created in the project the sandbox's LnP apps send screen events to |
| Kafka | the dashboard's topics created with `create-topics.sh`; account topics `account-create-tenant`, `account-update-tenant`, `account-delete-tenant` (a missing one does not block reading) |
| Ingress | `/sandbox/` straight to the service, not through the API gateway; same host as the pages |

Released by the sandbox team through eGov's route. The merged changes: backend PRs 203, 207, 208; pages PRs 218, 223.

## Settings on the sandbox (from the chart)

| Setting | Value |
|---|---|
| `TELEMETRY_INSTANCE_ID`, `TELEMETRY_PARTNER_ID`, `TELEMETRY_ENVIRONMENT` | `sandbox`, `egov`, `sandbox` |
| `DASHBOARD_HEADLINE_ENVIRONMENT` | `sandbox` |
| `DASHBOARD_EXCLUDED_ACCOUNTS` | LnP's catalogue account |
| `DASHBOARD_STALL_DAYS`, `DASHBOARD_DORMANT_DAYS`, `DASHBOARD_TARGET_BUSINESS_DAYS` | 10, 30, 5 |
| `DASHBOARD_FRESHNESS_WINDOW_MINUTES`, `DASHBOARD_FRESHNESS_TARGET_MINUTES` | 15, 60 |
| Pods, strategy, memory | 1, `Recreate`, 896Mi / 1792Mi |

Secrets come from the cluster's Kubernetes Secrets; their names are in [12-operations.md](../12-operations.md#settings-and-secrets).

## What it needs

Kafka with LnP's topics; the sandbox's Keycloak; the PostHog project over the internet; the ingress for `/sandbox/`. The PostHog project's
query limits are shared with any other reader of the same project, so `DASHBOARD_POSTHOG_REQUESTS_PER_HOUR` is set with that in mind.

## What it shows

The eGov view only, of the sandbox's own accounts. The partner view is built in the code but not used here.

## Next on the sandbox

Backend PR 206 and pages PR 220: the Help assistant page, info boxes on every card, and a quiet log while Kafka is away
([13, Next stages](../13-status-and-roadmap.md#next-stages)).
