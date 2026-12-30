# 07. Decisions

> **Host:** LnP (licences and certificates on DIGIT). **This part:** the citizen chat beside one LnP account. Eight
> decisions that shape it, in MADR form. "Accepted (agreed)" means agreed with eGov's product side.

## ADR-1. MCP over stateless Streamable HTTP, tools only

- **Status:** Accepted.
- **Context:** The Claude app reaches outside systems through MCP connectors. Citizens should not need anything but a Claude account.
- **Options considered:**
  - *MCP server, stateless Streamable HTTP.* Pro: standard; works from the Claude app as a custom connector; any MCP client can use it. Con: citizens need a Claude account.
  - *A chat built into the citizen website.* Pro: no outside account. Con: eGov builds and pays for the whole assistant and its screens.
  - *Stateful MCP sessions.* Pro: server can keep conversation context. Con: ties a citizen to one pod; nothing in the tools needs it.
- **Decision:** MCP server on the official MCP Java SDK, stateless, at `/mcp`, tools only (no resources or prompts).
- **Consequences:** Positive: standard and light. Negative: depends on the assistant's connector support. Risk: connector rules in Claude plans change (records: Free plan allows one custom connector; on Team or Enterprise only owners add them).

## ADR-2. Own login server in front of the account's Keycloak, LnP login always asked

- **Status:** Accepted.
- **Context:** Claude needs OAuth with dynamic or metadata-document registration, PKCE, rotating refresh tokens and a
  token for one resource. LnP's Keycloak `citizen` client serves LnP's own apps. A browser may already hold a session
  with the account, possibly someone else's.
- **Options considered:**
  - *Claude logs in directly at the account's Keycloak.* Pro: no extra login server. Con: Claude would hold LnP tokens; needs Keycloak changes for registration and audience.
  - *Own login server, LnP login behind it.* Pro: LnP tokens never leave the chat; only one return address added in Keycloak; the chat's token can end when the LnP login ends. Con: more code, a database and two keys.
- **Decision:** Spring Authorization Server with mcp-security as the chat's own login server. The citizen logs in on the
  account's Keycloak with `prompt=login` every time; every `/mcp` call needs a login.
- **Consequences:** Positive: tokens separated; no silent reuse of someone's session. Negative: one OTP before the first question. Risk: start-up depends on the realm being present (known issue).

## ADR-3. One deployment per account, one replica

- **Status:** Accepted (agreed).
- **Context:** Each account has its own realm, citizen website, time zone, notice and policy on assistants.
- **Options considered:**
  - *One release per account.* Pro: no account logic in the code; each account isolated. Con: many accounts mean many releases.
  - *One service for many accounts.* Pro: one address or listing. Con: needs account selection, per-account settings in the code and product decisions.
- **Decision:** One release per account, 1 replica.
- **Consequences:** Positive: simple and isolated. Negative: login steps and the review page keep state in pod memory, and the minute limit is per pod, so no scaling out. Risk: operating cost grows with accounts; the many-accounts shape is a next stage.

## ADR-4. Nothing is submitted from the chat

- **Status:** Accepted (agreed).
- **Context:** Filing carries a legal declaration and consent; documents and one-time codes are sensitive.
- **Options considered:**
  - *Submit tool after a "yes" in the chat.* Pro: one place. Con: a typed "yes" is weak as a declaration; files and OTP would pass through the AI chat.
  - *Review page of the chat that submits.* Pro: the person's own act on a page; files and OTP go browser to chat to LnP. Con: one switch from chat to browser.
- **Decision:** `prepare_application` returns a review link; the page shows the application, takes documents, both
  ticks, Submit and the OTP. No submit tool. A send-back reply (not a new declaration) is sent from the chat with
  `personAgreed=true`, files still through an upload page.
- **Consequences:** Positive: exactly what was shown is filed, once. Negative: the reply path relies on Claude asking first (the tool is marked destructive so the app can ask too).

## ADR-5. Allowed assistants per account

- **Status:** Accepted (agreed).
- **Context:** Account owners differ on whether AI assistants may be used, and which.
- **Options considered:**
  - *Any MCP client.* Pro: open. Con: no owner control.
  - *On/off plus a named list, each assistant known by its login return address.* Pro: what OAuth gives reliably; a new assistant is a new entry. Con: recognition rests on return addresses.
- **Decision:** Two settings, `assistants.enabled` and `assistants.allowed`; an assistant's app not on the list cannot log in or refresh.
- **Consequences:** Positive: owner decides without code changes.

## ADR-6. Own small database; LnP tokens and prepared applications encrypted

- **Status:** Accepted.
- **Context:** Logins must survive restarts; a prepared application holds personal data until submit.
- **Options considered:**
  - *In memory only.* Pro: nothing stored. Con: every restart logs everyone out and loses prepared applications.
  - *Database, encrypted where personal.* Pro: survives restarts; a database copy alone reveals no LnP token or personal data. Con: two keys to keep.
- **Decision:** PostgreSQL of its own (or the cluster's), Flyway; AES-256-GCM bound to row and person; personal data dropped after submit; daily clean-up.
- **Consequences:** Negative: losing or changing a key logs everyone out (safe; they log in again).

## ADR-7. No fees before applying

- **Status:** Accepted (agreed).
- **Context:** Showing prices next to categories invites choosing the cheaper one.
- **Options considered:** *Expected fee in the summary.* Pro: no surprise later. Con: steers choices. *Fee only once due, with its parts.* Pro: no steering; amounts are LnP's own. Con: "how much?" is answered "shown when due".
- **Decision:** Fees and their parts only at `PENDING_PAYMENT`, from LnP's calculator.
- **Consequences:** Positive: the chat never computes or quotes amounts itself.

## ADR-8. Checks in layers: own token at the door, Keycloak permissions, LnP last

- **Status:** Accepted.
- **Context:** The chat's address is public. Claude never holds an LnP token to show LnP's gateway rules.
- **Options considered:**
  - *Route through Kong like LnP's services.* Pro: one gateway. Con: the chat checks its own tokens, which Kong does not know.
  - *Straight to the service, own checks, then LnP.* Pro: each layer checks what it knows. Con: the chat's own code is the first guard.
- **Decision:** Ingress straight to the chat; the chat checks its token, audience, Host and Origin; before a tool calls
  LnP it asks the account's Keycloak for the login's permissions (as LnP's employee app does), names in settings; LnP
  checks every call.
- **Consequences:** Positive: clear "not allowed" before LnP is called; no roles fixed in code. Negative: one extra Keycloak call per token every 2 minutes.
