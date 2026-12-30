# 09. API

**Host:** LnP on DIGIT; on the sandbox, the general `sandbox` service. These are the calls of its `dashboard` module, plus the shared
health check. The contract (every field, example and error) is the OpenAPI file in eGov's repo:
[sandbox.yaml](https://github.com/digitnxt/license-certificate/blob/dev-sandbox/docs/services/sandbox/sandbox.yaml); Postman:
[sandbox.postman_collection.json](https://github.com/digitnxt/license-certificate/blob/dev-sandbox/docs/services/sandbox/sandbox.postman_collection.json).
Base variant: [api/openapi.yaml](https://github.com/kansalshivam/lnp-partner-dashboard/blob/main/api/openapi.yaml) (same calls under
`/partner-dashboard/v1/`).

Every dashboard call only reads. Send `Authorization: Bearer <access token>` from realm `partner-dashboard`, client `partner-dashboard`.
Rate limit: 300 requests a minute per user per pod (`DASHBOARD_REQUESTS_PER_USER_PER_MINUTE`), for every call under `/sandbox/dashboard/`.

| Method and path | Who may call | Returns | Errors |
|---|---|---|---|
| `GET /sandbox/dashboard/v1/me` | any signed-in user | `user`, `view` (`egov` or `partner`), `instances` (`["all"]` for eGov) | 401, 429, 503 |
| `GET /sandbox/dashboard/v1/settings` | a user who may see something | `stallDays`, `dormantDays`, `targetBusinessDays`, `freshnessTargetMinutes`, `headlineEnvironment`, `periods`, `defaultPeriod` | 401, 403, 429, 503 |
| `GET /sandbox/dashboard/v1/figures` | same | list of numbers: `id`, `title`, `kind` | 401, 403, 429, 503 |
| `GET /sandbox/dashboard/v1/figures/{id}` | same | one number as a table: `id`, `title`, `instances`, `period`, `asOf`, `columns`, `rows`. Query: `period` (7, 30, 90, all; default 30), `instances`, `environment` | 400, 401, 403, 404, 429, 500, 503 |
| `GET /sandbox/dashboard/v1/details/{id}` | same | a list: `accounts`, `services`, `service_steps`; `admin_tasks` In an open PR (206). Query: `account`, `instances`, `environment` | 400, 401, 403, 404, 429, 500, 503 |
| `GET /sandbox/dashboard/v1/status` | `egov-viewer` only | PostHog's read budget as last reported, and the answers held | 401, 403, 429 |
| `GET /sandbox/dashboard/stats` | `egov-viewer` only | events part counters since the pod started: `events_written`, `messages_dropped`, `messages_unreadable`, `events_rejected_by_allow_list`, `account_topics_missing`, `payments_matched`, `payments_waiting`, `payments_not_licence`, `events_delivered`, `events_dead_lettered`, `retries_signalled` | 401, 403, 429 |
| `GET /sandbox/health` | anyone, no login | `status`, `service` (`sandbox`), `modules` with the dashboard's `cleaner` and `kafka` | 503 only when a module needs a restart |
| `GET /sandbox/health/readiness` | anyone, no login | same shape | 503 when a module cannot take traffic |

**Errors.** Body `{"error": "..."}`, except 401 (no body). 429 and a PostHog-limit 503 carry `Retry-After`. The first answer to a number not
held can take up to 2 minutes; after that it comes from memory. One failing number never breaks another. At most 10,000 rows per answer.
No CORS headers: call from the same host as the page, or server to server.

**Example** (numbers made up):

```
GET /sandbox/dashboard/v1/figures/A10?period=30
Authorization: Bearer eyJ...

200 { "id": "A10", "title": "Accounts per instance", "instances": ["all"], "period": "30",
      "asOf": "2026-01-31T10:15:00Z", "columns": ["instance_id", "accounts"], "rows": [["sandbox", 21]] }
```

**Calls the Help assistant page uses (In an open PR).** The page also reads `GET /sandbox/assistant/v1/review/summary`, `/review/questions`
and `/review/tasks` from the assistant module, with the same sign-in. They belong to the assistant module and are documented with it.

**Planned.** A partner call for the partner portal's server, with the portal's partner id and its own key; added to the same OpenAPI file
when built ([deployments/partner-portal.md](deployments/partner-portal.md)). A new number is a new `id` and changes no call.
