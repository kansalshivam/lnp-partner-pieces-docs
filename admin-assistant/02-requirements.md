# 02. Requirements

**Host:** LnP in the DIGIT sandbox. This part is the `assistant` module of the `sandbox` service, its panel in LnP's admin console, and two pages for
eGov's team. Everything here is **In an open PR** unless it says otherwise. "Tested" means on a laptop with stand-ins for LnP and Keycloak and the
real AI model (see [10 tests](10-tests.md)).

## User stories

**US-01 Ask about my own account.** As an account admin, I want to ask a question in the console and get an answer about my own account, so that I
can finish the set-up without leaving the page.
- Given an admin of an account is signed in, when they press **Help**, **Ask the assistant** and ask "Which services do I have?", then the answer lists
  that account's own services, read live from LnP with the admin's token.
- Given the admin is a service designer, when they ask about services, then only the services they design are read.
- Status: In an open PR.

**US-02 Find the screen.** As an account admin, I want the answer to name the real menu and button and to open the page, so that I don't search.
- Given a question about a task, when the answer names a console page, then up to two **Open** buttons appear, taken from the admin's live menu, never
  from the model's words.
- Status: In an open PR.

**US-03 Only reads.** As an account admin, I want the assistant never to change my account, so that a wrong answer can't break anything.
- Given any question, including "do it for me", when it answers, then no call to LnP writes anything, and it gives the steps instead.
- Status: In an open PR.

**US-04 Personal details stay out.** As an account admin, I want personal details I type, and those in my account, kept from the AI model.
- Given a question with a phone number, email, ID number or a name after "my name is", when it is sent, then those are masked first and the panel
  says so; application numbers become `ref-1`; look-up results keep only allow-listed fields.
- Status: In an open PR.

**US-05 Honest when it doesn't know.** As an account admin, I want to be told when it doesn't know, and a way to reach a person.
- Given no answer in the account or the knowledge base, when it answers, then it says so and offers **Send to the team**; pressing it mails the
  question and chat, with the admin's email as reply-to.
- Status: In an open PR (tried with a stand-in mail server).

**US-06 Write to the team directly.** As an account admin, I want **Reach out to us** from Help.
- Given mail is set up, when the admin sends up to 1,000 characters, then it is saved and mailed; a sixth message in an hour is refused.
- Status: In an open PR.

**US-07 Rate an answer.** As an account admin, I want to mark an answer **Useful** or **Not useful** with a reason.
- Given an answer, when **Not useful** is pressed with a reason (Wrong, Out of date, Didn't answer my question, Too long, Wrong language), then the
  question appears in eGov's list to improve.
- Status: In an open PR.

**US-08 Fair use.** As eGov, I want a daily limit per account and a per-minute limit per admin, so that one account can't use up the key.
- Given `ASSISTANT_DAILY_TOKEN_LIMIT` is reached for the account since midnight UTC, when the admin asks, then a fixed "limit for today" reply comes
  and the model is not called. Given more than `ASSISTANT_QUESTIONS_PER_MINUTE` in a minute, then 429.
- Status: In an open PR.

**US-09 See what admins ask.** As eGov's team, I want counts, outcomes, quality and speed, and the list of questions it couldn't answer well.
- Given a login of the realm `partner-dashboard` with `egov-viewer`, when the dashboard's **Help assistant** page opens, then it shows the readings of
  [03](03-success-measures.md) for 7, 30 or 90 days; people are counted, never named.
- Status: In an open PR.

**US-10 Fix an answer myself.** As eGov's team, I want to add, change and remove answers on a page, used from the next question, with history.
- Given a login with `egov-viewer` and `assistant-editor`, when an entry is saved on **Assistant content**, then the next question in every account
  uses it, with no release and no approval; every earlier text is kept; a removed entry can be brought back.
- Given two people edit the same entry, when the second saves, then 409 and nothing is lost.
- Status: In an open PR (tried end to end, 7 of 7).

**US-11 See conflicts.** As eGov's team, I want to be shown entries that say something different before I save.
- Given a new text, when **Save** is pressed, then the model lists entries that disagree, side by side; the person chooses **Keep writing** or
  **Save anyway**; if the check fails, **Save without the check** is offered. **Find conflicts** checks the whole content.
- Status: In an open PR.

**US-12 From gap to answer.** As eGov's team, I want **Write an answer** beside an unanswered question to open the form with it.
- Given a question in the list, when **Write an answer** is pressed and saved, then the question leaves the list.
- Status: In an open PR.

**US-13 Never harm the host.** As eGov's DevOps, I want the assistant off by default and unable to stop the dashboard.
- Given `ASSISTANT_ENABLED` is not `true`, then nothing of it starts and none of its settings are needed. Given it is on with a wrong setting, then
  only the assistant stays off and `/sandbox/health` says so; the dashboard starts.
- Status: In an open PR (tried on a laptop Kubernetes).

## Non-functional requirements

Only targets the code sets or tests measured. Otherwise: no target set.

| ISO 25010 | ID | Requirement | Target | How measured |
|---|---|---|---|---|
| Performance | NFR-P1 | Time to the full answer | no target set | median and 95th percentile on the dashboard page |
| Performance | NFR-P2 | Longest call through the ingress | 240 s (`STREAM_TIMEOUT_MS`) | code; ingress draft must not cut earlier |
| Performance | NFR-P3 | Database calls | connect 5 to 10 s, socket 30 s | code (`AssistantDatabase`) |
| Performance | NFR-P4 | Size of the knowledge base | 180,000 characters in all; question 300, answer 4,000 | code (`ContentController`) |
| Reliability | NFR-R1 | Database, model, LnP or Keycloak away fails only the assistant's answers | dashboard keeps answering | laptop Kubernetes, each taken away once |
| Reliability | NFR-R2 | A dead pod frees a chat | lease 45 s, renewed every 15 s | code (`ChatLock`) |
| Reliability | NFR-R3 | Mail that fails is not lost | saved before sending | code (`TeamMail`), test |
| Security | NFR-S1 | Only admins of an account realm may ask | roles `ADMIN`, `SUPERUSER`, `LPMS_SYSTEM_ADMIN`; `master` refused | `LoginConfig`, tests |
| Security | NFR-S2 | Personal details not sent to the model | masked and allow-listed | `PersonalDataGuardTest`, `NumberStandInsTest` |
| Security | NFR-S3 | Reach out | 5 an hour per admin, 1,000 characters | code |
| Security | NFR-S4 | Questions per minute | 10 per admin per pod (default) | code |
| Usability | NFR-U1 | Panel languages | 6 (en, es, af, fr, hi, pt) | `words.ts`; not checked by native readers |
| Usability | NFR-U2 | Content page | English only | no target set |
| Maintainability | NFR-M1 | Module boundaries | own addresses, settings (`ASSISTANT_`), schema, health entry, switch | code review |
| Maintainability | NFR-M2 | Knowledge changes without release | next question | end-to-end run, 7 of 7 |
| Portability | NFR-PO1 | Any Postgres, schema of its own | `ASSISTANT_DB_SCHEMA` | code |
| Compatibility | NFR-C1 | An admin app without the hook shows nothing | no Help button, no error | `mountAssistant.test.ts` |
| Compatibility | NFR-C2 | Same host name for console and `/sandbox/` | no CORS headers sent | code |

## Traceability

Backend tests are in `services/sandbox/src/test/java/org/egov/sandbox/assistant`; website tests beside their files in `apps/sandbox/src`.

| Story | Code | Tests |
|---|---|---|
| US-01 | `tools/AdminTools`, `ServiceReader`, `AccountReader`, `lnp/LnpClient`, `login/Admin` | `AccountReaderTest`, `ServiceSummaryTest`, `LnpClientTest` |
| US-02 | `tools/ConsoleReader`, `chat/PageLinks`, `CardButton` | `ConsoleReaderTest`, `PageLinksTest`, `CardButtonTest` |
| US-03 | `lnp/LnpClient` (reads only) | `LnpClientTest` |
| US-04 | `safety/PersonalDataGuard`, `NumberStandIns`, `chat/AnswerCheck` | `PersonalDataGuardTest`, `NumberStandInsTest`, `AnswerCheckTest` |
| US-05, US-06 | `api/ReachOutController`, `mail/TeamMail`, panel `panel.js` | `QuestionFlowDbTest`, `mountAssistant.test.ts` |
| US-07 | `api/ChatController` (feedback), `chat/QuestionLog` | `OutcomeTest`, `QuestionFlowDbTest` |
| US-08 | `chat/ChatService`, `ChatStore.tokensToday`, `api/ChatController` | `QuestionFlowDbTest` |
| US-09 | `review/ReviewController`, `ReviewStore`, `Measures`, `Csv`; `screens/Assistant.tsx` | `ReviewAccessTest`, `CsvTest`, `pages.test.tsx` |
| US-10, US-11, US-12 | `content/ContentController`, `ContentStore`, `ConflictFinder`, `tools/HelpChanges`; `assistant-content/` | `ContentDbTest`, `App.test.tsx` |
| US-13 | `AssistantModule`, `AssistantSettings`, `AssistantNotSetUp`, `AssistantHealth` | `AssistantModuleTest`, `AssistantSettingsTest` |
