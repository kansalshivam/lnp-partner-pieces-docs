# 08. Security and privacy

**Host:** the DIGIT sandbox: LnP's admin console, LnP's Keycloak and the `sandbox` service. This part is the `assistant` module with its panel and
pages. Our part only; nothing here is about eGov's or partners' own systems. Checked against PR 209 and PR 226.

## Data protection and privacy

- The admin's token is used for LnP reads in the same request, then dropped. It is never stored, logged or sent to the model.
- Every typed question and every look-up result passes `PersonalDataGuard` before it is stored or sent: phone numbers, email addresses (also
  written as "at ... dot"), ID-number shapes, one-time codes, passwords said outright, dates of birth, names after cue words, and the admin's own
  names are masked. Look-up results keep only allow-listed fields.
- Application numbers become `ref-1`, `ref-2`; the real numbers stay in `chat_number` and are put back only in what the admin sees.
- Staff are counted per role, never named. People who asked are counted on eGov's page, never listed.
- The panel tells the admin when details were removed. The model is told never to ask for personal details.
- **Next hardening:** name detection that needs no cue word ([13, stage 5](13-status-and-roadmap.md#next-stages)).

## Roles and data access

| Who | Login | May |
|---|---|---|
| Account admin | a realm of LnP's Keycloak, role `ADMIN`, `SUPERUSER` or `LPMS_SYSTEM_ADMIN` | ask, rate, mail the team; only their own chats (another's chat answers 404) |
| Service designer | `<SERVICE>_RL_SERVICE_DESIGNER` with an admin role | the same, with only their own services read |
| eGov's team, reader | realm `partner-dashboard`, `egov-viewer` | counts, cleaned questions and answers with their account, the content and who changed it |
| eGov's team, editor | the same, plus `assistant-editor` | also change the content |
| Any other login | | nothing (401 or 403); review and content answer 404 while not set up |

## Privacy screening (DPIA)

| Data category | Elements | Purpose | Kept how long | Deleted how |
|---|---|---|---|---|
| Admin identity | Keycloak user id, account | own chats only; counting | 180 days after last use (`ASSISTANT_KEEP_CHATS_DAYS`) | nightly job deletes the chat and everything under it |
| Admin contact | email as reply-to on a team message | the team can reply | same | nightly job |
| Chat text | cleaned questions and answers | continue the chat; eGov's review | same | nightly job |
| Application numbers typed | real number and stand-in | show the admin the real number | same | with the chat |
| Usage | tokens per call per account | daily limit, cost | not deleted | no person, no text |
| Editor identity | name in the editor's login, time | who changed an answer | never deleted (history) | by hand only |
| Sent outside | cleaned question, chat, knowledge, allow-listed results to the AI model API; team messages to the mail server | answer; reach a person | the provider's and the mailbox's own rules | outside this part |

**Screening result:** low risk with the protections above. Next steps: a retention rule for content history ([13, stage 4](13-status-and-roadmap.md#next-stages)); backups follow the
shared database's rules.

## Threat model

**Trust boundaries**

| Boundary | Between | Protection |
|---|---|---|
| Browser to module | the panel or eGov's pages and `/sandbox/assistant/v1` | bearer token checked on every call; same host, no CORS |
| Module to LnP | module and LnP APIs | the admin's own token; reads only |
| Module to Keycloak | token checks | realm keys fetched over HTTPS; only realms under `ASSISTANT_KEYCLOAK_URL` or the review issuer |
| Module to the AI model | cleaned text and allow-listed data | personal-data guard, stand-ins, allow-list |
| Module to database | its own schema | parameterised queries, own login |
| Module to mail | team messages | only on the admin's action, saved first |

**STRIDE per component**

| Component | Threat | Protection in the code | How checked |
|---|---|---|---|
| `login/LoginConfig` | Spoofing: token from another Keycloak or realm, or `master` | issuer must be a realm under `ASSISTANT_KEYCLOAK_URL`, `master` refused; signature, dates and `exp` required | tests |
| `login/LoginConfig` | Spoofing: staff, citizen or review login asks | admin roles required; review-realm token never opens the chat | tests |
| `login/EgovLogin` | Elevation: an account admin opens review or content | review issuer and role required; 403 | `ReviewAccessTest` |
| `content/ContentController` | Elevation: a reader edits | `ASSISTANT_CONTENT_ROLE` required; empty means nobody | `ContentDbTest` |
| `content/ContentStore` | Tampering: lost edit | version per entry, stale save 409 | `ContentDbTest` |
| `content_history` | Repudiation: who changed an answer | every version with name and time, never deleted | `ContentDbTest` |
| `mail/TeamMail` | Repudiation: "I never sent that" | message saved with login id before sending | code read |
| `safety/PersonalDataGuard` | Information disclosure: personal data to the model | masking, allow-list, stand-ins | `PersonalDataGuardTest`, `NumberStandInsTest` |
| `api/ChatController` | Information disclosure: another admin's chat | ownership check, 404 | `QuestionFlowDbTest` |
| `login/Admin`, `AssistantSettings` | Information disclosure: secrets in logs | token left out of `toString`; settings named, never valued | code read |
| `panel.js`, content page | Tampering: script in an answer or entry | answers escaped before formatting; React shows text as text; strict Content-Security-Policy on `/assistant-content/` | tests, code read |
| Database calls | Tampering: SQL injection | `JdbcTemplate` with parameters | code read |
| `tools/AdminTools` | Tampering: a question asks the model to change LnP | no tool writes | code read |
| `api/ChatController` | Denial of service: flood | per-minute limit per admin per pod (429); one answer per chat (409) | tests |
| `chat/ChatService` | Denial of service: one account spends the key | daily token limit per account; spend limit on the key | `QuestionFlowDbTest` |
| `api/ReachOutController` | Denial of service: mail flood | 5 an hour, 1,000 characters | code read |
| `content/ContentController` | Denial of service: huge prompt | 180,000 characters in all | `ContentDbTest` |
| `AssistantModule` | Denial of service: assistant takes the dashboard down | off by default, stand-in on wrong settings, own pool with time limits | laptop Kubernetes |
| `mountAssistant.ts` | Denial of service: panel breaks the console | shadow DOM; nothing without the hook | `mountAssistant.test.ts` |
| Model behaviour | Elevation: prompt injection to reveal rules or go off topic | rules tell it to refuse; refusals shown with a warning; not a hard guarantee | question sets on the real model |

**Reviews:** a security read-through of the content page found no finding; a fresh review of the six PR heads as they stand is part of the next
stage ([13](13-status-and-roadmap.md)).
