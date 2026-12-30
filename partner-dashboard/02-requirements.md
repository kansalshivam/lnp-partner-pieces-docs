# 02. Requirements

**Host:** LnP on DIGIT. These are the requirements of the partner dashboard only; on the sandbox, of the `dashboard` module of the
`sandbox` service and its page. Written from the code on `dev-sandbox` and the open PRs 206 and 220. Where the base variant differs, it says so.

Status tags: Live, Running, Built and tested, Built not tested, In an open PR, Planned.

## User stories

**US-01 See who needs help.** As eGov's onboarding team, I want the stuck accounts and the installations that stopped sending, so that I
help them first. *Live.*
- Given an account with no application and no new set-up step for more than `DASHBOARD_STALL_DAYS` days, when I open Overview, then it is in
  the attention list (S08) with its days stuck.
- Given an installation whose sign of life stopped for more than `DASHBOARD_FRESHNESS_WINDOW_MINUTES`, when I open Overview, then it is in
  the attention list as silent.

**US-02 Follow one account.** As the onboarding team, I want each account's furthest step and the date of each step, so that I know what
it needs next. *Live.*
- Given an account, when I open its page, then I see its steps, its services, applications and certificates, and days since last activity.

**US-03 Measure going live.** As eGov's product lead, I want the typical and "9 in 10" time to go live in business days and the share
within the target, so that I can improve onboarding. *Live.*
- Given accounts that published a service, when I open Going live, then O06, O14 and O15 show, with the target from
  `DASHBOARD_TARGET_BUSINESS_DAYS`.

**US-04 See use after going live.** As the product lead, I want applications, certificates, payments (count only), and active staff,
admins and citizens per account, so that I know live accounts are used. *Live.*

**US-05 See the citizen journey.** As the product lead, I want where citizens drop off, how long applying takes, and how often licences
are downloaded and checked. *Live.*

**US-06 Trust the data.** As the onboarding team, I want to see if each installation is sending and how fresh each kind of data is.
*Live.*
- Given an installation, when I open Data health, then A08, H06 and T01 show its last sign of life and the freshness of each kind.

**US-07 Understand every number.** As any reader, I want each card to say what it counts and where it comes from. *Live.*
- Given any card, when I open "How is this counted?", then I see the meaning and the source, the same texts as in
  [14-every-number.md](14-every-number.md).

**US-08 Choose period, partner and environment.** As the onboarding team, I want 7, 30, 90 days or all, and filters by partner and
environment. *Live.*
- Given a period or filter, when I choose it, then every card on the page is asked again for that scope.

**US-09 Sign in once, see only what I may.** As eGov's team, I want a separate sign-in that shows everything to eGov users and nothing to
anyone else. *Live.*
- Given a token without the role `egov-viewer` and without `instances`, when the page asks for a number, then the API answers 403.
- Given a token from another realm or client, or an expired one, when the page calls the API, then the API answers 401.

**US-10 Partner sees only its installations (base).** As a partner user, I want only my installations. *Running (base); built not used on
the sandbox.*
- Given a token with `instances` = A, when it asks for installation B, then the API answers 403.

**US-11 No personal data leaves.** As eGov's privacy reviewer, I want only allow-listed details to leave the installation. *Live, Running.*
- Given an LnP message with names, phones or amounts, when the cleaner reads it, then the event sent holds only the allowed details.

**US-12 The host is never harmed.** As the sandbox's operator, I want Kafka, topic or PostHog trouble never to stop the pages or restart the
service. *Live (improved).*
- Given Kafka is away, when the service runs, then `/sandbox/health` stays `UP` and the events part starts again by itself.

**US-13 Switch it off.** As the sandbox's operator, I want to switch the module off without touching the rest. *Live (improved).*
- Given `DASHBOARD_ENABLED=false`, when the service starts, then nothing of the module starts and its addresses answer 401.

**US-14 Plain info boxes.** As any reader, I want a short info box on every card. *In an open PR (UI 220).*

**US-15 Help assistant page.** As eGov's team, I want to see how admins use the help assistant, how good and fast the answers are, and
whether the admin did the task within 24 hours. *In an open PR (backend 206, UI 220).*
- Given the assistant module is off or refuses the login, when I open the dashboard, then the page is not in the menu and the rest works.

**US-16 Partner portal view.** As a reseller partner, I want my accounts' numbers inside the partner portal, never another partner's.
*Planned.*
- Given a partner id the dashboard cannot map to accounts, when the portal asks, then the API answers nothing.

## Non-functional requirements

Only targets the code sets or a test measured. Otherwise: "no target set".

### Performance efficiency
| ID | Requirement | Target | How measured |
|---|---|---|---|
| NF-P1 | Answers are served from memory and refreshed in the background | refresh every 15 min (5 for minute-level health numbers) while asked in the last 24 h | settings `DASHBOARD_REFRESH_MINUTES`, `DASHBOARD_LIVE_REFRESH_MINUTES`, `DASHBOARD_KEEP_WARM_HOURS`; `PostHogHeldAnswersTest` |
| NF-P2 | Longest wait for one PostHog answer | 120 s | `DASHBOARD_QUERY_WAIT_SECONDS` |
| NF-P3 | Stay within PostHog's limits | at most 3 queries at once; at most 1,800 background requests an hour; pause below 2,000 MB of hourly read budget | `PostHogQueries`; `PostHogQueriesTest` |
| NF-P4 | Rows per answer | at most 10,000 | `LIMIT 10000` in each query file |
| NF-P5 | Page response time | no target set | |

### Reliability
| ID | Requirement | Target | How measured |
|---|---|---|---|
| NF-R1 | Kafka away, a topic missing, or a refused PostHog key never stops or restarts the service | events part retried every 60 s; module always alive and ready | `EventsRunner`; `EventsFaultTest`; local Kubernetes break test (20 Dec 2026) |
| NF-R2 | Nothing lost while PostHog is down | retries after 5 min, 1 h, 2 h, 10 h, then dead-letter topic | `ForwarderKafka`, `DeliveryTest` |
| NF-R3 | An event sent twice counts once | event id = name-based UUID of its content | `Uuid5Test`, queries count distinct ids |
| NF-R4 | One failing number never breaks another; last good answer served with its time | per number | `PostHogHeldAnswersTest`; card-level errors in the pages |
| NF-R5 | Quiet log while Kafka is away; reading resumes by itself | reconnect wait up to 30 s | `KafkaAway`, `KafkaAwayTest` (In an open PR, 206) |

### Security
| ID | Requirement | Target | How measured |
|---|---|---|---|
| NF-S1 | Only access tokens of this realm and client | signature, `iss`, `azp`, `typ`, expiry with 10 s allowance | `SecurityConfig`; `SandboxApiTest` |
| NF-S2 | A disabled user is cut off quickly | token life 5 min + 10 s | realm `accessTokenLifespan` 300 |
| NF-S3 | Requests per user | 300 a minute per pod | `RequestLimitFilter`; `RequestLimitFilterTest` |
| NF-S4 | Scope only from the token; a request may narrow, never widen | 403 outside the scope | `Scope`; `ScopeTest` |
| NF-S5 | Only allow-listed details leave | per event | `EventMapper.ALLOWED`; cleaner tests |
| NF-S6 | Container hardening | user 1001; read-only root file system; no privilege escalation; all capabilities dropped | `Dockerfile`; chart `license-sandbox-backend` |
| NF-S7 | Known library flaws in the image | 0 critical, 0 high | image scan (15 Dec 2026) |

### Usability
| ID | Requirement | Target | How measured |
|---|---|---|---|
| NF-U1 | Every number explained on its card | every number shown on a page | page tests check each shown number is explained |
| NF-U2 | Keyboard and screen readers | skip link, page title and focus move on each page | built; not tested with a screen reader |
| NF-U3 | Small screens | tables scroll sideways | browser checks |

### Maintainability
| ID | Requirement | Target | How measured |
|---|---|---|---|
| NF-M1 | One number = one SQL file plus one text | documented steps | [add-a-number.md](https://github.com/digitnxt/license-certificate/blob/dev-sandbox/docs/services/sandbox/add-a-number.md) |
| NF-M2 | Wrong settings found at start, all at once | one message naming each | `SettingsCheck`; `DashboardSettingsTest`, `EventsSettingsTest` |
| NF-M3 | Tests need no outside system | `mvn test` needs only Java 25 and Maven | backend test suite |

### Portability
| ID | Requirement | Target | How measured |
|---|---|---|---|
| NF-PO1 | Nothing host-specific in the code: installation, partner, environment, PostHog project and realm are settings | | settings; same code runs on the sandbox and locally |
| NF-PO2 | PostHog US or EU cloud | an address setting | `POSTHOG_HOST`, `TELEMETRY_DESTINATION_URL` |

### Compatibility
| ID | Requirement | Target | How measured |
|---|---|---|---|
| NF-C1 | Lives beside other modules in one service | own addresses, login rule, error handler, health entry, switch | `DashboardSwitchTest`; Help assistant module beside it (PR 204, 206, 220) |
| NF-C2 | Same Kafka group names and event ids as the base variant | no double counting after a move | comparison: same events 49 of 49, same figures 2,128 of 2,128 (15 Dec 2026) |

## Traceability

| Story | Code | Test |
|---|---|---|
| US-01, US-03, US-04, US-05, US-06 | `queries/figures/*.sql`, `Figures`, screens `Overview`, `GoingLive`, `Usage`, `Citizens`, `DataHealth` | `FiguresTest`, page tests `pages.test.tsx` |
| US-02 | `queries/lists/*.sql`, screens `AccountDetail`, `ServiceDetail` | `FiguresTest`, page tests |
| US-07, US-14 | `locales/en.json`; info boxes in `components/ui.tsx` (PR 220) | page tests; `boxes.test.ts` (PR 220) |
| US-08 | `Figures.Period`, `environment` parameter, `ScopeBar` | `FiguresTest`, page tests |
| US-09, US-10 | `SecurityConfig`, `Scope`, `DashboardController` | `SandboxApiTest`, `ScopeTest`, `KeycloakDownTest` |
| US-11 | `EventMapper`, `Uuid5`, `PaymentMatcher` | `CleanerTopologyTest`, `PaymentEventsTest`, `PaymentMatchTest`, `AccountEventsTest`, `Uuid5Test` |
| US-12 | `EventsRunner`, `DashboardHealth`, `AccountTopics`, `KafkaAway` (PR 206) | `EventsFaultTest`, `DashboardEventsTest`, `KafkaAwayTest` |
| US-13 | `DashboardModule`, `CommonSecurityConfig` | `DashboardSwitchTest` |
| US-15 | `queries/lists/admin_tasks.sql` (PR 206); `screens/Assistant.tsx`, `model/tasks.ts` (PR 220) | `FiguresTest` (PR 206); page tests (PR 220) |
| US-16 | not written | not written |
