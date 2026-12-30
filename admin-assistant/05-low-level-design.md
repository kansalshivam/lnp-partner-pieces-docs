# 05. Low-level design

**Host:** the `sandbox` service of the DIGIT sandbox and LnP's admin console. This part is the `assistant` module (Java, Spring Boot) in
`services/sandbox` of `digitnxt/license-certificate`, and three front-end pieces in `services/license-certificate-ui/apps` of
`digitnxt/license-certificate-ui`. All **In an open PR**.

## Overview

Backend root: `services/sandbox/src/main/java/org/egov/sandbox/assistant`. Start at `AssistantModule`, then `api/ChatController`. The code-level
guide with every detail is [`assistant.md` on PR 209](https://github.com/digitnxt/license-certificate/blob/feat/sandbox-assistant-content/docs/services/sandbox/assistant.md)
("For backend developers", "For the panel"). This page is the map.

## Module: the switch and its edges

**Responsibility.** Load the assistant only when `ASSISTANT_ENABLED=true`; check every setting at once; keep a wrong setting or a missing
database from reaching the other modules.

**Dependencies.** Spring's environment; `common/SettingsCheck` of the sandbox service.

| Class | Role |
|---|---|
| `AssistantModule` | the switch: nothing of the assistant is made without `ASSISTANT_ENABLED=true` |
| `AssistantSettings` | the start-up check: names every missing or wrong `ASSISTANT_*` setting, never a value. Review issuer and role must both be set or both empty; the content role needs them |
| `AssistantParts` / `AssistantNotSetUp` | the working module, or, when a setting is wrong, a stand-in that only reports "not started" |
| `AssistantDatabase` | its own connection pool (`assistantDb`), opened on the first question, not at start |
| `AssistantTimers` | nightly delete (03:30), weekly mail (`ASSISTANT_REVIEW_MAIL_CRON`) and its retry if it failed |
| `AssistantHealth` | its line in `/sandbox/health`: always alive and ready; database state looked up beside the check, at most twice a minute |

| Scenario | Code / status | Recovery |
|---|---|---|
| A setting missing or wrong | health `NOT STARTED`, log names the settings | fix the setting, restart |
| Database away at start or later | health `database: DOWN`; 503 on calls | none needed when it returns; a pod that started while it was away is restarted |

## Module: `api` (the panel's calls)

**Responsibility.** Start a chat, take a question and stream the answer, save feedback and link opens, mail the team.

| Class | Key behaviour |
|---|---|
| `ChatController` | `POST /chats`, `/chats/{id}/messages` (SSE, 240 s), `/feedback`, `/opened`; question up to 4,000 characters; per-minute limit per admin |
| `ReachOutController` | `POST /reach-out`: needs mail set up; 1,000 characters; 5 an hour per admin; saved before sending |
| `ErrorHandler` | errors as `{"error": "words you can show"}` |

| Scenario | Status | Recovery |
|---|---|---|
| No login, expired, wrong realm | 401, no body | sign in again; check `ASSISTANT_KEYCLOAK_URL` |
| Not an admin | 403, no body | none |
| Keycloak can't be asked | 503 "Logins can't be checked just now" | when Keycloak returns |
| Too many questions a minute | 429 | wait a minute |
| Chat of another admin or none | 404 "There is no such chat." | start a new chat |
| Second question while answering | 409 "The assistant is still answering your last message." | wait; a dead pod frees it within 45 s |
| Mail not set up | 404 "Messaging the team isn't set up here." | set the three mail settings |
| Mail server fails | 502 "Couldn't send it just now", message already saved | the admin tries again |
| Model away or failing | the panel shows "Couldn't answer just now"; reason in the log | check key and network |

A rude message and a used-up daily limit are not errors: they come as a normal `done` event with a `notice` (`abusive`, `explicit`, `limit`,
`refused`, `no_words`, `not_finished`, `cut_short`), so the panel shows its own words in the admin's language.

## Module: `login`

| Class | Key behaviour |
|---|---|
| `LoginConfig` | accepts only tokens signed by a realm under `ASSISTANT_KEYCLOAK_URL` (realm name checked, `master` refused) or by `ASSISTANT_REVIEW_ISSUER`; checks signature, issuer, dates; a token without `exp` is refused. The chat needs `ADMIN`, `SUPERUSER` or `LPMS_SYSTEM_ADMIN`; a review-realm token never opens the chat |
| `Admin` | the admin read from the token: account, id, email, names (only to mask them), roles; a service designer (`<SERVICE>_RL_SERVICE_DESIGNER`) sees only those services. `toString` leaves the token out |
| `EgovLogin` | eGov's team: review role reads, content role edits. 404 "Review isn't set up here" while the review settings are empty |

## Module: `chat`

| Class | Key behaviour |
|---|---|
| `ChatService` | one question end to end: rude-word check, masking, stand-ins, daily limit, model call with tools, answer check, record |
| `ClaudeClient` | the model API with streaming and prompt caching |
| `AnswerCheck` | a sentence with a figure that was not read or asked is replaced by a note |
| `PageLinks`, `CardButton` | up to two **Open** links, only console paths from the live menu |
| `AnswerGrader` | optional second call: grounded and relevant (`ASSISTANT_GRADE_SHARE`) |
| `ChatStore`, `ChatLock`, `QuestionLog`, `Label`, `Spent` | storage, one answer at a time (45 s lease), outcomes, labels, timing and cost |

Daily limit: tokens of the account since midnight UTC (input + output + cache reads counted as a tenth) against `ASSISTANT_DAILY_TOKEN_LIMIT`.

## Module: `tools` (what the model may look up)

| Tool | Reads |
|---|---|
| `find_in_console` | the admin's live menus and screen labels (`ConsoleReader`) |
| `list_services` | the account's services, what each needs |
| `explain_service_setup` | one service: steps, form, fees, documents, certificate, messages |
| `explain_account_setup` | organisation profile, boundaries, theme, staff counts per role |
| `list_templates` | ready-made templates (only with `ASSISTANT_TEMPLATES_ACCOUNT`) |
| `search_product_help` | the knowledge base (`Knowledge`, `HelpSearch`, `HelpChanges` puts the team's entries over the files) |

**A new look-up:** add it to `AdminTools`, and its result's record to the allow-list in `PersonalDataGuard`. A field not on the list never reaches the model.

## Module: `lnp`, `safety`, `review`, `mail`, `content`

| Package | Key classes | Responsibility |
|---|---|---|
| `lnp` | `LnpClient`, `LnpException` | read-only calls to LnP with the admin's token (list in [09](09-api.md#outside-calls-the-module-makes)) |
| `safety` | `PersonalDataGuard`, `NumberStandIns`, `RudeWordsGuard` | mask typed details; allow-list look-up fields; `ref-n` stand-ins; fixed warning for abuse |
| `review` | `ReviewController`, `ReviewStore`, `Measures`, `Csv`, `ReviewMail` | eGov's readings, question list, marks, weekly mail |
| `mail` | `TeamMail` | **Send to the team**, **Reach out to us** |
| `content` | `ContentController`, `ContentStore`, `ConflictFinder` | the team's entries, versions, history, conflict check |

| Scenario (content) | Status | Recovery |
|---|---|---|
| Login without the review or content role | 403 | give the role, sign in again |
| Review settings empty | 404 | set both |
| Save on an older version | 409 "changed meanwhile" | open again |
| Over 180,000 characters in all | 400 | shorten or remove entries (shortening always works) |
| Conflict check fails | 502 | **Save without the check** |

## Database schema

PostgreSQL, schema `assistant` (`ASSISTANT_DB_SCHEMA`), Flyway history table `assistant_schema_version`, run by the `sandbox-db` image.
The database's own protection applies.

| Table | One row holds | Deleted |
|---|---|---|
| `chat` | account, admin's login id, times | after `ASSISTANT_KEEP_CHATS_DAYS` (180) since last use |
| `chat_message` | one cleaned message to or from the model | with its chat |
| `chat_number` | a stand-in and its real application number | with its chat |
| `question` | the question as the model saw it, answer, outcome, labels, look-ups, vote and reason, times, tokens, cost estimate, grading, review state | with its chat |
| `team_message` | a message to the team, reply-to email, the chat it came from | after the same days |
| `token_use` | tokens per model call per account | not deleted (no person, no text) |
| `review_mail` | one row per weekly mail sent | not deleted |
| `content` | a team entry over a file entry, or a new one; version, who, when | never |
| `content_history` | every version of every changed entry | never |

| Migration | Adds |
|---|---|
| `V1__tables.sql` | chat, chat_message, chat_number, token_use, team_message |
| `V2__questions.sql` | question, review_mail |
| `V3__useful.sql` | question.useful |
| `V4__measures.sql` | answer, times, cost, down reason, links, grading, follow-up, task |
| `V5__content.sql` | content, content_history |

A change is a new file `V6__...sql`. A file that has run somewhere is never edited.

## Front end

| Folder (under `services/license-certificate-ui/apps/`) | Holds |
|---|---|
| `sandbox/src/plugin/assistant/helpCentre.ts` | what **Help** opens: **Ask the assistant**, **Reach out to us** |
| `sandbox/src/plugin/assistant/mountAssistant.ts` | draws the Help centre and panel in a shadow DOM; adds nothing without `getToken` |
| `sandbox/src/plugin/assistant/panel.js` | the panel, web component `lpms-assistant`; escapes every answer before adding bold and lists |
| `sandbox/src/plugin/assistant/words.ts` | panel words in en, es, af, fr, hi, pt |
| `admin/src/components/AdminHelpButton.tsx`, `AdminTopBar.tsx` | the **Help** button, shown only while the plugin says the assistant is there |
| `admin/src/components/SandboxHost.tsx`, `admin/src/lib/sandboxPlugin.ts` | the hook: `getToken`, `navigate`, `consoleBase`, `onHelpReady`, `watchLanguage` |
| `admin/src/layouts/AdminLayout.tsx`, `pages/gettingStarted/GettingStartedPage.tsx`, `vite.config.ts` | room for the open panel; the **Stuck?** card |
| `sandbox/src/partner-dashboard/screens/Assistant.tsx`, `model/tasks.ts` | the **Help assistant** page; matching questions with tasks done within 24 hours |
| `sandbox/src/assistant-content/` | `App.tsx` (list, remove), `EntryForm.tsx` (add, change, bring back, earlier texts, check before save), `Conflicts.tsx`, `api.ts`, `words.ts`; routes `/`, `/new`, `/edit/:id`, `/answer/:asked`, `/conflicts` |
| `sandbox/src/team-pages/` | Keycloak sign-in and styles shared by the dashboard and the content page |
| `docker/nginx/sandbox.conf.template` | serves `/assistant-content/` with its own Content-Security-Policy |

Window events between the admin app and the plugin: `digit-help` (open or close the Help centre), `digit-open-help` (open the assistant),
`digit-help-changed` (the plugin says whether it is open).

## API surface

20 calls under `/sandbox/assistant/v1`: [09 API](09-api.md).

## Configuration parameters

From `services/sandbox/src/main/resources/assistant.properties` and the website code. Secrets marked.

| Setting | Default | Meaning |
|---|---|---|
| `ASSISTANT_ENABLED` | not set (off) | the switch |
| `ASSISTANT_LNP_URL` | none, needed | LnP's API address |
| `ASSISTANT_KEYCLOAK_URL` | none, needed | LnP's Keycloak: the part of the token's `iss` before `/realms/`, exactly |
| `ASSISTANT_CLAUDE_API_KEY` (secret) | none, needed | the model API key |
| `ASSISTANT_DB_URL`, `ASSISTANT_DB_USER`, `ASSISTANT_DB_PASSWORD` (secret) | none, needed | the database |
| `ASSISTANT_DB_SCHEMA` | `assistant` | its schema |
| `ASSISTANT_DB_CONNECTIONS` | `10` | most connections per pod |
| `ASSISTANT_CLAUDE_MODEL` | `claude-haiku-5-5` | the model that answers |
| `ASSISTANT_CLAUDE_PRICES` | `0.10,0.125,0.01,0.50` | that model's price per million tokens (input, cache write, cache read, output), only for the cost estimate; change with the model |
| `ASSISTANT_DAILY_TOKEN_LIMIT` | `0` (no limit) | tokens per account per day from midnight UTC; the sandbox plan uses `1200000` (about 100 questions) |
| `ASSISTANT_QUESTIONS_PER_MINUTE` | `10` | per admin, per pod |
| `ASSISTANT_KEEP_CHATS_DAYS` | `180` | older chats, questions and team messages deleted nightly; `0` keeps all |
| `ASSISTANT_GRADE_SHARE` | `0` | how many of 100 answers a second call grades |
| `ASSISTANT_KNOWLEDGE_FOLDER` | `assistant/knowledge` | the knowledge files (must hold `rules.md`) |
| `ASSISTANT_HELP_IN_PROMPT` | `true` | whole knowledge base with each question; `false`: five best entries |
| `ASSISTANT_SANDBOX_HELP` | `true` | include the sandbox's own help; `false` only beside a real LnP |
| `ASSISTANT_EMPLOYEE_HELP`, `ASSISTANT_CITIZEN_HELP` | `true` | admins may ask what staff and citizens see |
| `ASSISTANT_CONSOLE_LOCALE` | `en_IN` | language of the screen words read |
| `ASSISTANT_TEMPLATES_ACCOUNT` | empty | the account holding ready-made templates (the admin app's `VITE_MASTER_TENANT_ID`); empty: not read |
| `ASSISTANT_REVIEW_ISSUER`, `ASSISTANT_REVIEW_ROLE` | empty | the dashboard realm's issuer and `egov-viewer`. Both set or both empty; both empty: eGov's team has no way in (no **Help assistant** page, no content page) |
| `ASSISTANT_CONTENT_ROLE` | empty | `assistant-editor`; empty: nobody may edit. Needs the review settings |
| `ASSISTANT_MAIL_TO`, `ASSISTANT_MAIL_FROM`, `ASSISTANT_MAIL_HOST` | empty | all three, or no mail |
| `ASSISTANT_MAIL_PORT`, `ASSISTANT_MAIL_USER`, `ASSISTANT_MAIL_PASSWORD` (secret), `ASSISTANT_MAIL_STARTTLS` | `587`, empty, empty, `true` | the mail server |
| `ASSISTANT_REVIEW_MAIL_TO` | empty | weekly list of unanswered questions |
| `ASSISTANT_REVIEW_MAIL_CRON`, `ASSISTANT_REVIEW_MAIL_ZONE` | `0 0 9 * * MON`, `Asia/Kolkata` | when it goes out |
| `sandbox-db`: `DB_URL`, `DB_SCHEMA`, `SCHEMA_TABLE`, `FLYWAY_USER`, `FLYWAY_PASSWORD` (secret), `FLYWAY_LOCATIONS`, `GO_ON_AFTER_FAILURE` | see the technical guide, step 2 | the tables step |
| Website: `VITE_SANDBOX_ASSISTANT_ENABLED` | off | shows **Help** and the panel |
| Website: `VITE_PARTNER_DASHBOARD_KEYCLOAK_URL`, `_REALM`, `_CLIENT_ID` | none, `partner-dashboard`, `partner-dashboard` | sign-in for the dashboard and the content page |
| Admin app: `VITE_SANDBOX_PLUGIN_URL` | already set where the plugin is used | loads the sandbox plugin |
