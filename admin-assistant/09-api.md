# 09. API

**Host:** the `sandbox` service of the DIGIT sandbox, on the same host name as LnP's admin console. This part's calls are all under
`/sandbox/assistant/v1`. The dashboard module's calls are in [../partner-dashboard/](../partner-dashboard/README.md).

**Contract:** [`docs/services/sandbox/assistant.yaml`](https://github.com/digitnxt/license-certificate/blob/feat/sandbox-assistant-content/docs/services/sandbox/assistant.yaml)
on PR 209 (OpenAPI). Checked against the controllers: 20 of 20 calls match. A Postman collection for the whole sandbox service is
[`sandbox.postman_collection.json`](https://github.com/digitnxt/license-certificate/blob/feat/sandbox-assistant-content/docs/services/sandbox/sandbox.postman_collection.json).

Every call needs a bearer token. Errors are `{"error": "words you can show"}`, except 401 and the admin-check 403, which have no body.
404 on review and content calls also means "not set up here".

| Method | Path | Who may call | Returns | Errors | Rate limit |
|---|---|---|---|---|---|
| POST | `/chats` | account admin | 201, chat id | 401, 403, 429 | 10 a minute per admin per pod |
| POST | `/chats/{id}/messages` | account admin, own chat | SSE: `text` events, then `done` (with `notice` for fixed replies) or `error` | 400 empty or over 4,000, 404, 409 still answering, 429, 503 | same; daily tokens per account |
| POST | `/chats/{id}/feedback` | account admin, own chat | 204 | 400, 404 | same |
| POST | `/chats/{id}/opened` | account admin, own chat | 204 | 400, 404 | same |
| POST | `/reach-out` | account admin | sent, with reply address | 400 empty or over 1,000, 404 mail not set up, 429, 502 saved not mailed | 5 an hour per admin |
| GET | `/review/summary?days=` | eGov reader | counts and measures, no question text | 403, 404 | none |
| GET | `/review/questions?days=&only=&status=&format=` | eGov reader | questions newest first (at most 1,000); `only` gaps, down, low, all; `format=csv` | 400, 403, 404 | none |
| GET | `/review/questions/{id}` | eGov reader | one question with the answer given | 403, 404 | none |
| PATCH | `/review/questions/{id}` | eGov reader | marks `open`, `fixed` or `not_a_gap`, with a note | 400, 403, 404 | none |
| GET | `/review/checks` | eGov reader | graded answers at random for a hand check (at most 100) | 403, 404 | none |
| POST | `/review/checks/{id}` | eGov reader | 204, a person's two marks | 400, 403, 404 | none |
| GET | `/review/tasks?days=` | eGov reader | questions about going live, staff, theme, to match with what was done next | 403, 404 | none |
| GET | `/content/access` | eGov reader | may open, may edit, login name | 403, 404 | none |
| GET | `/content` | eGov reader | every entry, removed ones too, with origin | 403, 404 | none |
| POST | `/content` | eGov editor | 201, the entry | 400 (incl. content full), 403 | none |
| PUT | `/content/{id}` | eGov editor | changed entry, or brought back | 400, 403, 404, 409 changed meanwhile | none |
| DELETE | `/content/{id}?version=` | eGov editor | taken out of use, kept | 400, 403, 404, 409 | none |
| GET | `/content/{id}/history` | eGov reader | every earlier text, newest first | 403, 404 | none |
| POST | `/content/check` | eGov editor | entries that contradict a text | 403, 502 model away | none |
| POST | `/content/check-all` | eGov editor | pairs that contradict each other | 403, 502 | none |

"Account admin": a token from a realm of LnP's Keycloak with `ADMIN`, `SUPERUSER` or `LPMS_SYSTEM_ADMIN`. "eGov reader": a token from
`ASSISTANT_REVIEW_ISSUER` with `ASSISTANT_REVIEW_ROLE`. "eGov editor": the same plus `ASSISTANT_CONTENT_ROLE`.

## Outside calls the module makes

| To | Calls |
|---|---|
| LnP, reads only, with the admin's token | `POST /ui-access-control/v3/ui/resolve` (reads the admin's pages and buttons); `GET /localization/v3/messages`; `/accounts/v3/config`; `/boundary/v3/hierarchy`, `/relationship`; `/license/certificate-types` and per service `/{code}`, `/{code}/categories`, `/{code}/deployment-history`; `/workflow/v3/process/definition/{code}`; form schema; `/calculator/calculation/v3/{code}/rules`; `/billing/v3/business-services/{code}`; `/credential/{code}`; `/pdf-v3/{code}/template`; `/notify/v3/notification-configs`; `/employee/v3/employees` (counts only) |
| LnP's Keycloak | each realm's public keys |
| The AI model API | Messages API at `api.anthropic.com` (443) |
| Mail server | SMTP, port 587 by default |
