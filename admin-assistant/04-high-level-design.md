# 04. High-level design

**Host:** the DIGIT sandbox, which runs LnP's admin console and the general `sandbox` service. This part is the `assistant` module inside `sandbox`,
beside the `dashboard` module, plus a panel in the admin console and two pages in the sandbox website.

## Overview

The assistant answers an admin's question with the AI model, giving the model read-only look-ups into the admin's own account and a written knowledge
base. Everything around the model is code: who may ask, what the model may see, which figures may appear, which links are offered, what is stored, and
when to stop. eGov's team reads the results and edits the knowledge base on pages of their own.

## Architectural design

```mermaid
graph TB
    subgraph Browser
        AC["LnP admin console (host)"]
        PL["Sandbox plugin: Help centre and panel (ours)"]
        DUI["Partner dashboard (neighbour) with page Help assistant (ours)"]
        CP["Page Assistant content (ours)"]
        AC -->|"loads plugin.js, passes token, links, language (JS hook)"| PL
    end
    subgraph SB["sandbox service, one pod"]
        DM["module dashboard (neighbour)"]
        AM["module assistant (ours), off unless ASSISTANT_ENABLED=true"]
    end
    PL -->|"asks, streams answer (HTTPS, SSE, admin token)"| AM
    DUI -->|"reads figures (HTTPS)"| DM
    DUI -->|"reads counts and questions (HTTPS, eGov token)"| AM
    CP -->|"reads and edits content (HTTPS, eGov token)"| AM
    AM -->|"reads set-up with admin token (HTTPS GET, one resolve POST)"| LNP["LnP APIs (host)"]
    AM -->|"fetches realm keys (HTTPS)"| KC["LnP Keycloak, one realm per account"]
    AM -->|"fetches realm keys (HTTPS)"| KD["Keycloak realm partner-dashboard"]
    AM -->|"sends cleaned question, tools (HTTPS)"| CL["AI model API"]
    AM -->|"stores chats, questions, content (JDBC)"| PG[("Postgres, schema assistant")]
    AM -->|"sends team messages (SMTP)"| ML["Mail server"]
    DM -->|"reads events (Kafka, PostHog)"| PH["Dashboard data path"]
```

**Components overview**

| Component | Repo and folder | Runs in | PR |
|---|---|---|---|
| Assistant module | `license-certificate`, `services/sandbox/src/main/java/org/egov/sandbox/assistant` | `sandbox` image, same pod as the dashboard | 204, 209 |
| Its tables (V1 to V5) | `services/sandbox/src/main/resources/db/assistant/migration` | `sandbox-db` image, an init container | 204, 209 |
| Knowledge base and rules | `services/sandbox/assistant/knowledge` | inside the `sandbox` image (can be mounted over) | 204 |
| What admins did next (one list) | `services/sandbox/src/main/resources/queries/lists/admin_tasks.sql` | dashboard module | 206 |
| Help centre and panel | `license-certificate-ui`, `apps/sandbox/src/plugin/assistant` | sandbox website (`plugin.js`), loaded by the console | 219 |
| Help button and plug-in hook | `apps/admin` (7 small files) | LnP's admin app | 219 |
| Dashboard page **Help assistant** | `apps/sandbox/src/partner-dashboard/screens/Assistant.tsx` | sandbox website | 220 |
| Page **Assistant content** | `apps/sandbox/src/assistant-content` | sandbox website, `/assistant-content/` | 226 |
| Shared sign-in and styles for eGov's pages | `apps/sandbox/src/team-pages` | sandbox website | 226 |

## Design considerations

- **A part of a host.** Own addresses (`/sandbox/assistant/v1`), settings (`ASSISTANT_*`), schema, health entry, login rule and switch. Off means
  nothing of it starts. Its faults stay inside it: a wrong setting leaves a stand-in that reports "not started"; the database, the model, LnP or
  Keycloak away fail only its answers.
- **The admin's own login.** Every LnP read uses the admin's token, so it sees exactly what the admin may see and needs no account of its own.
- **Code around the model.** The model writes; code decides what it sees (personal-data guard, allow-list), which figures stand (figure check), which
  links appear (only from the live menu), and the limits.
- **The whole knowledge base in every question.** It answered more questions right than sending the five best entries, and prompt caching keeps the
  cost low. The size is capped at 180,000 characters.
- **Cheapest good model first.** The default is a Haiku model (`ASSISTANT_CLAUDE_MODEL`); the choice was made on more than 200 admin questions.
- **eGov edits without a release.** The team's entries lie over the files and win; history is kept; the model only points out conflicts.
- **Why each outside system is needed:** LnP (the account's own set-up), Keycloak (token checks), the AI model (the answer), Postgres (chats on any
  pod, the review, the team's content), mail (reaching a person).

## Data design

**High-level data flow**
1. The panel sends the question and the admin's token.
2. The module checks the token, cleans the question, and asks the model with the rules, the knowledge base and the chat so far.
3. Look-ups read LnP with the admin's token; results pass the allow-list.
4. The answer is checked and streamed back; the cleaned chat, the question row and the token count are stored.
5. eGov's pages read counts and questions, and write content entries.

**Key data entities**

| Entity | Holds |
|---|---|
| Chat and its messages | the cleaned conversation, per admin and account |
| Number stand-in | `ref-n` and the real application number, per chat |
| Question | one row per question: outcome, labels, look-ups, vote, times, tokens, cost estimate, review state |
| Token use | tokens per model call per account (no text, no person) |
| Team message | what the admin sent to the team, with reply-to |
| Content entry and history | the team's entries and every earlier text |

Detail: [05 low-level design](05-low-level-design.md#database-schema) and [08 security and privacy](08-security-and-privacy.md).

## Technology stack

| Layer | Technology |
|---|---|
| Backend | Java, Spring Boot, Spring Security (JWT resource server), JdbcTemplate, HikariCP, Flyway (in `sandbox-db`) |
| Model | Anthropic Messages API with tools, streaming and prompt caching; default model `claude-haiku-5-5` |
| Database | PostgreSQL, schema `assistant` |
| Panel | TypeScript and a web component (`lpms-assistant`) in a shadow DOM, inside the sandbox plugin |
| Pages | React, Vite, Keycloak JS; served by nginx with its own security headers |
| Tests | JUnit, Vitest, Playwright for browser checks |

## Deployment architecture

One `sandbox` pod runs both modules (one replica, `Recreate`). The `sandbox-db` init container runs the tables step before each start, with
`GO_ON_AFTER_FAILURE=true` so a database fault never stops the dashboard. The sandbox website container serves the plugin, the dashboard and the
content page. The ingress must not buffer `/sandbox/assistant/` and must wait up to 240 seconds. Images: `sandbox`, `sandbox-db`, `license-sandbox`,
`license-admin`, built by eGov's pipeline. State and stages: [deployments/sandbox.md](deployments/sandbox.md).

## Variants: what differs and why

| | A. Sandbox admin assistant | B. Three-role assistant |
|---|---|---|
| Users | account admins on the sandbox | citizens, officers (employees), super users; L1 support |
| Host and service | module of the general `sandbox` service | its own service, `lpms-agent`, beside the citizen chat |
| Addresses | `/sandbox/assistant/v1` | `/assistant/v1` (conversations, reach-out, settings, support look-ups, actions) |
| Accounts | every sandbox account, one key | each account switches it on in its organisation settings, with its own key (stored encrypted), or all accounts on one key |
| Knowledge | 254 entries, edited by eGov's team on a page | live tools per role and a product FAQ file |
| Models | one model (Haiku by default) | per role: Haiku for citizens and support, Sonnet for officers and super users (defaults) |
| Answers | figure check, page links | per-fact citations ("Based on / Not looked at"), figure check, number stand-ins |
| Support | Send to the team (mail) | L1 status look-up by application number, never sent to the model, with an L2 summary without personal data |
| Actions | none | officer action and new licence as draft: built, closed in release builds |
| Retention | 180 days | 180 days (6 months), configurable |
| State | In an open PR | Local only |
| Why it differs | the sandbox needs admin help for every sign-up, managed centrally by eGov | the product needs each role served inside its own app, paid and switched per account |
