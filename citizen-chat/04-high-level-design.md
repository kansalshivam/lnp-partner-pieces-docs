# 04. High-level design

> **Host:** LnP (licences and certificates on DIGIT). **This part:** the citizen chat, one small service per LnP account,
> beside LnP's own services. It calls LnP the way the account's citizen website does, with the citizen's own LnP login,
> and changes nothing inside LnP.

## Overview

The chat is an MCP server with its own OAuth login server and four small web pages. Claude talks to it over MCP; the
citizen's browser talks to it for the login, the permission page, the review page and the OTP page. It holds the
citizen's LnP login on their behalf and calls LnP through the gateway. LnP stays the system of record: every
application, profile, document and decision lives in LnP.

## Architectural design

```mermaid
flowchart LR
  APP["Claude app<br/>(web or phone)"]
  CL["Claude servers<br/>(Anthropic)"]
  BR["Citizen's browser"]
  subgraph ENV["eGov environment (one LnP account)"]
    ING["Ingress /lpms-agent"]
    AG["Citizen chat<br/>lpms-agent (this part)"]
    DB[("Chat's own PostgreSQL<br/>6 tables")]
    KC["Account's Keycloak realm<br/>client 'citizen'"]
    GW["LnP gateway"]
    LNP["LnP services<br/>license, individuals, workflow,<br/>calculator, localization, schema,<br/>boundary, registry, filestore"]
    WEB["Account's citizen website"]
  end
  APP -- "sends chat (HTTPS)" --> CL
  CL -- "calls tools (MCP Streamable HTTP over HTTPS, chat's bearer token)" --> ING
  BR -- "opens login, permission, review and OTP pages (HTTPS)" --> ING
  ING -- "forwards /lpms-agent (HTTP)" --> AG
  BR -- "logs in with mobile and OTP (HTTPS, OIDC)" --> KC
  AG -- "reads login settings, exchanges and renews tokens, asks permissions (HTTPS, OIDC and UMA)" --> KC
  AG -- "reads and files as the citizen (HTTPS REST, citizen's LnP token)" --> GW
  GW -- "routes calls (HTTP)" --> LNP
  AG -- "stores logins and prepared applications (JDBC)" --> DB
  AG -. "gives links to pay, download, renew (URL only)" .-> WEB
```

### Components overview

| Component | Owner | Role |
|---|---|---|
| Claude app and Claude servers | Anthropic | The citizen chats; Claude picks the tool. Claude's servers call the MCP address, so it must be public |
| **Citizen chat (`lpms-agent`)** | this part | MCP server (9 tools), OAuth login server for Claude, permission page, review and OTP pages |
| Chat's own database | this part | Registered apps, the chat's logins and approvals, the citizen's LnP tokens (encrypted), prepared applications (encrypted), hashes of rotated refresh tokens |
| Account's Keycloak realm | LnP | The citizen's real login (mobile and OTP), token renewal, run-time permissions, user info |
| LnP gateway and services | LnP | Every read and every filing; LnP checks every call itself |
| Account's citizen website | LnP | Payment, certificate download, renewal, withdrawal; the chat only links there |

## Design considerations

- **LnP decides, the chat explains.** Answers are checked against LnP's own form schema; status names come from LnP's
  own localisation; fees come from LnP's calculator. The chat never works out an amount or an eligibility itself.
- **The citizen keeps the final act.** No tool submits a new application. The declaration, consent, files and OTP go
  only through the chat's own pages ([07 ADR-4](07-decisions.md#adr-4-nothing-is-submitted-from-the-chat)).
- **LnP tokens stay server-side.** Claude holds only the chat's own short-lived token, valid for this one address.
- **Account-specific values are settings.** Account code, realm, gateway, website, connector name, notice, allowed
  assistants, country and time zone; no account logic in the code.
- **Failure stays with the chat.** Nothing in LnP depends on it. If it is slow, down or removed, LnP and its website
  work as before, and applications already filed stay ordinary LnP applications.
- **Plain-language behaviour is steered by the server.** MCP server instructions and tool descriptions tell Claude to
  ask one or two plain questions at a time, never show codes, never decide for the person, and treat officers' text as
  information.

| Needs from the host | If it is slow, wrong or down |
|---|---|
| Keycloak realm, at start | The service does not start (known issue, [13](13-status-and-roadmap.md#known-issues)) |
| Keycloak, while running | New logins and renewals fail; the person is asked to connect again |
| Return address in the realm's `citizen` client | Login fails at Keycloak with a redirect error |
| LnP gateway | Tools answer "isn't reachable"; a submit with no answer is marked "not certain, check first", never retried |
| Chat's own database | Logins and tools fail; readiness goes down |

## Data design

### High-level data flow
1. Claude calls `/mcp` without a token, gets 401 and a pointer to the chat's login settings.
2. Claude registers (Client ID Metadata Document or dynamic registration) and starts a PKCE login. The chat sends the
   browser to the account's Keycloak with `prompt=login`.
3. After the LnP login and the permission page, Claude gets the chat's own JWT (audience = the chat's `/mcp`). The
   citizen's LnP tokens are stored encrypted.
4. On each tool call the chat loads the citizen's LnP login, renews it if needed, asks Keycloak whether the login may
   make the tool's calls, then calls LnP with the citizen's token and the website's headers. Only named fields of LnP's
   answers go back to Claude.
5. A prepared application is stored encrypted. On the review page, files go from the browser through the chat to LnP's
   file store; Submit and the OTP go from the chat to LnP. After submit only the application number is kept.

### Key data entities

| Entity | Held in | Personal data | Lifetime |
|---|---|---|---|
| Registered app | `oauth2_registered_client` | no | 7 days unused |
| Chat login (codes, chat tokens) | `oauth2_authorization` | Keycloak subject id | a day after its last token ends |
| Approval | `oauth2_authorization_consent` | subject id | while a login with that app exists |
| Citizen's LnP tokens | `oauth2_authorized_client` | yes, encrypted | a day after expiry once unused; at once on an LnP 401 |
| Rotated refresh-token hash | `oauth2_rotated_refresh_token` | no (hash) | refresh lifetime plus a day |
| Prepared application or reply | `prepared_application` | yes, payload encrypted | payload emptied at submit; row a day after its time |

Full schema: [05](05-low-level-design.md#database-schema).

## Technology stack

| Layer | Choice |
|---|---|
| Language and runtime | Java 25 (Eclipse Temurin JRE base image) |
| Framework | Spring Boot 4.1.1 |
| MCP | Spring AI 2.0.1 (official MCP Java SDK), stateless Streamable HTTP, tools only |
| Login server | Spring Security and Spring Authorization Server 7.1.1, spring-ai-community mcp-security 0.1.14 |
| LnP login | Spring OAuth2 client against the account's Keycloak (OIDC, PKCE) |
| Form checks | networknt JSON Schema validator (draft 2020-12) |
| Database | PostgreSQL 16, Flyway migrations V1 to V6 |
| Tests | JUnit, Spring test, Testcontainers PostgreSQL |
| Packaging | Docker image (non-root uid 10001, port 5175), Helm chart in DIGIT `common` chart 0.0.5 form |

## Deployment architecture

- **One release per LnP account**: its own address path, settings, database (or schema) and keys. Another account is
  another release of the same chart.
- **1 replica**: login steps and the review page keep state in the pod's memory, and the minute limit and renewal lock
  are per pod.
- **Ingress** at `/<context>` (default `lpms-agent`) straight to the service, not through Kong; body size 6 MB. An optional
  second route serves the login settings where MCP clients look first.
- **Secret** `lpms-agent` mounted read-only at `/secrets` (signing key, encryption key, optional database password).
- **Database**: its own if `agent.dbUrl` is set, else the cluster's (`egov-config db-url`, `db` secret); the chat creates
  its own tables at start.
- **Probes**: `/<context>/actuator/health/liveness` and `/readiness`. Resources: requests 100m CPU and 384Mi, limits 500m and 768Mi.
- Image today: `easeac/lpms-agent:0.1.3` (amd64 and arm64) on a personal Docker Hub account, to move to eGov's registry.

Where it runs: [deployments/test-environment.md](deployments/test-environment.md). Planned route:
[deployments/egov-release-route.md](deployments/egov-release-route.md).

## Variants: what differs and why

| | Hosted, one release per account | Local development | One setup for many accounts |
|---|---|---|---|
| State | Not running (one test account) | Built and tested | Planned |
| Address | public https, `/<context>` | `http://localhost:5175` | one address or directory listing |
| Keys | from the secret | made on first start in the user's profile | from the secret |
| Allowed assistants | Claude only (chart default) | Claude and local apps on any port | per account |
| Client ID Metadata Documents on loopback | off | on | off |
| Why | each account has its own realm, website, notice and policy | run and test on a laptop | fewer releases when many accounts use it; needs code and product decisions |
