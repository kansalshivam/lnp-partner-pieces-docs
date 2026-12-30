# Citizen chat (`lpms-agent`)

> **Host:** LnP, eGov's licences and certificates product on DIGIT. **This part:** a small separate service beside one LnP
> account that lets the account's citizens apply for and track a licence from the Claude app. LnP stays the system of
> record and keeps every rule and decision. The citizen chat is not part of the DIGIT sandbox.

Version described: **0.1.3** (image `easeac/lpms-agent:0.1.3`). State on 30 Dec 2026: deployed on eGov's test environment
for one account, **Not running** (see [deployments/test-environment.md](deployments/test-environment.md)).

## Overview

**What it is.** An MCP server (a "connector") in Java and Spring Boot. A citizen adds it in the Claude app, logs in on
the account's own LnP login page (mobile number and one-time code), allows the app once on a permission page, and can
then ask in plain words: what can I apply for, what do I need, what happened to my application, what is the fee.

**What it does.**
- Lists the account's services and what each needs, and suggests the ones that fit a need described in plain words.
- Asks the service's form questions a few at a time, checks the answers against LnP's own form rules, and prepares the
  application.
- **Submits nothing from the chat.** The citizen gets a review link to a page of this service, checks the application,
  uploads documents, ticks the declaration and consent and presses Submit there (and enters the OTP there if asked).
- Shows the citizen's own applications, the step each is at, officers' comments, and the fee and its parts once a fee is due.
- Lets the citizen answer an officer's send-back in the chat, sent only after they agree.

It has its own login server in front of the account's Keycloak, 9 MCP tools, and a small database of its own (6 tables),
where stored logins and prepared applications are encrypted.

**What it does not do.** Take payments, download certificates, renew licences, withdraw applications, decide
eligibility, apply on someone else's behalf, or show fees before applying. These stay on the account's citizen website
or with officers. It changes nothing in LnP's code, screens or data model.

**One worked example.**
1. A shop owner opens the account's "add to Claude" link and taps Connect. The account's LnP login opens: mobile number, OTP.
2. The permission page asks: allow Claude to see your licence applications on this account and apply for you? Allow.
3. "I want to sell tea and snacks from a small stall." Claude calls `list_services`, suggests the food licence and says
   why, then calls `get_application_form` and asks two short questions at a time.
4. Claude calls `check_application_answers`, fixes what LnP's rules refuse, then `prepare_application`, and shows a
   short summary and the review link.
5. On the review page the owner checks the application, uploads an ID document, ticks both statements, presses Submit,
   and enters the OTP. LnP files the application and shows its number.
6. A week later: "what's happening with my food licence?" `get_application_status` answers: fee due, its parts as LnP
   calculates them, and a link to pay on the citizen website.

## Variants

| Variant | What separates it | State |
|---|---|---|
| Hosted, one release per account | Helm chart; public https address; account, realm, connector name, notice and allowed assistants as settings; keys from a secret; Claude only | Not running (one test account) |
| Local development | Port 5175 on a laptop; keys made on first start; local apps on any port allowed; local PostgreSQL | Built and tested |
| One setup for many accounts | One address or one directory listing for several accounts | Planned (not built; open question) |

## Pre-requisites

- An LnP account with its Keycloak realm, and that realm's `citizen` client accepting the return address
  `<public address>/login/oauth2/code/*`.
- LnP's gateway reachable from the service; LnP services the tools call (see [09b-mcp-tools.md](09b-mcp-tools.md)).
- A public https address (Claude's servers and citizens' browsers must reach it).
- PostgreSQL (its own database or schema, or the cluster's if that user may create tables).
- Two keys kept in the cluster's secret store: a token-signing key and a token-encryption key.
- For citizens: a personal Claude account (records: the Free plan allows one custom connector).

## Key Functionalities

| Functionality | State |
|---|---|
| Login on the account's own LnP login, always asked (`prompt=login`) | Built and tested |
| Permission page before any app gets access; owner's notice | Built and tested |
| Allowed assistants per account (on/off, then a list) | Built and tested |
| List services; list own applications; status, history, officers' comments | Built and tested |
| Fee and its parts once due, with how each part is worked out | Built and tested |
| Form questions, answer check against LnP's schema, prepared application | Built and tested |
| Review page: documents, declaration and consent, Submit, OTP | Built and tested |
| First-time LnP profile, only after the person confirms the name | Built and tested |
| Answer an officer's send-back in the chat | Built and tested |
| Renewal window shown (renewing itself is on the citizen website) | Built and tested |
| Reconnect prompt when the LnP login ends | Built and tested |
| Tool-call limit per login, daily clean-up | Built and tested |

## Deployment Details

One Helm release per LnP account, 1 replica, ingress at `/<context>` (default `lpms-agent`) straight to the service.
Today: one release on eGov's test environment, Not running. Details: [deployments/test-environment.md](deployments/test-environment.md).
The planned route through eGov's own pipeline: [deployments/egov-release-route.md](deployments/egov-release-route.md).

## Configuration Details

Every setting, its meaning and default: [05-low-level-design.md](05-low-level-design.md#configuration-parameters).
Secrets, health and logs: [12-operations.md](12-operations.md).

## Integration Details

**Integration Scope.** The chat sits beside one LnP account. It reads and files through LnP's public APIs at the gateway,
with the citizen's own LnP login and the same headers as the citizen website. It needs one return address in the
account's Keycloak `citizen` client. It adds no screen to LnP.

**Integration Benefits.**
- Citizens get a second way in, in plain words, without LnP changing.
- LnP checks every call as it does for its own website; applications filed this way are ordinary LnP applications.
- The account owner decides whether AI assistants may be used, and which.

**Integration Steps (plug in).**
1. Choose the account; set its code, realm, gateway address, connector name, owner's notice and allowed assistants as
   release values.
2. Add `<public address>/login/oauth2/code/*` to the realm's `citizen` client.
3. Provide the database and the two keys; deploy the release.
4. Publish the account's "add to Claude" link and QR code (format in [11-user-guide.md](11-user-guide.md)).

**Removing it.** Switch assistants off, or uninstall the release, drop its own tables and secret, remove the return
address and the published link. Nothing in LnP needs undoing. See [12-operations.md](12-operations.md#rollback-and-removal).

## Reference Docs

**Doc Links (LnP repo, needs eGov access).**
- [LnP high-level design](https://github.com/digitnxt/license-certificate/blob/dev-sandbox/docs/design/architecture/high-level-design/README.md)
- [Citizen apply flow](https://github.com/digitnxt/license-certificate/blob/dev-sandbox/docs/design/architecture/low-level-design/flows/citizen-apply.md),
  [payment](https://github.com/digitnxt/license-certificate/blob/dev-sandbox/docs/design/architecture/low-level-design/flows/payment.md),
  [renewal](https://github.com/digitnxt/license-certificate/blob/dev-sandbox/docs/design/architecture/low-level-design/flows/renewal.md),
  [access control](https://github.com/digitnxt/license-certificate/blob/dev-sandbox/docs/design/architecture/low-level-design/flows/access-control.md)
- [LnP security](https://github.com/digitnxt/license-certificate/blob/dev-sandbox/docs/design/security.md)

**API List.** The chat's own addresses: [09-api.md](09-api.md). The 9 tools and the LnP calls each makes:
[09b-mcp-tools.md](09b-mcp-tools.md). The code is not yet in an eGov repository, so there is no OpenAPI file to link.

## Read only your part

| You are | Read |
|---|---|
| Product manager | [01](01-problem-and-scope.md), [02](02-requirements.md), [03](03-success-measures.md), [11](11-user-guide.md) |
| DevOps | [04 Deployment architecture](04-high-level-design.md#deployment-architecture), [12](12-operations.md), [deployments/](deployments/test-environment.md) |
| Frontend | No LnP screen to add. The chat's own four pages are in [06](06-flows.md#the-pages-a-citizen-sees). An "add to Claude" button on the citizen website is optional; the link format is in [11](11-user-guide.md#the-link-for-an-account) |
| Backend | [04](04-high-level-design.md), [05](05-low-level-design.md), [06](06-flows.md), [07](07-decisions.md), [09](09-api.md), [09b](09b-mcp-tools.md), [10](10-tests.md) |
| Security reviewer | [08](08-security-and-privacy.md) |
| Status and roadmap | [13](13-status-and-roadmap.md) |

## Where is everything?

| I want | Open |
|---|---|
| Who it is for, and what is in and out | [01-problem-and-scope.md](01-problem-and-scope.md) |
| User stories and where each is in code and tests | [02-requirements.md](02-requirements.md) |
| What can be measured today | [03-success-measures.md](03-success-measures.md) |
| The picture: Claude, the chat, Keycloak, LnP | [04-high-level-design.md](04-high-level-design.md) |
| Classes, errors, tables, every setting | [05-low-level-design.md](05-low-level-design.md) |
| Login, apply, track, send-back step by step | [06-flows.md](06-flows.md) |
| Why it is built this way | [07-decisions.md](07-decisions.md) |
| What is stored, what Claude sees, threat model | [08-security-and-privacy.md](08-security-and-privacy.md) |
| Every HTTP address | [09-api.md](09-api.md) |
| The 9 tools | [09b-mcp-tools.md](09b-mcp-tools.md) |
| Test counts and what was not tested | [10-tests.md](10-tests.md) |
| Steps for a citizen | [11-user-guide.md](11-user-guide.md) |
| Health, logs, secrets, what to check when it fails | [12-operations.md](12-operations.md) |
| State of every piece, known issues, next steps | [13-status-and-roadmap.md](13-status-and-roadmap.md) |
| Where it runs | [deployments/test-environment.md](deployments/test-environment.md), [deployments/egov-release-route.md](deployments/egov-release-route.md) |
