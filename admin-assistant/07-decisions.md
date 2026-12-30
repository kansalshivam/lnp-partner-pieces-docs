# 07. Decisions

**Host:** the `sandbox` service and LnP's admin console in the DIGIT sandbox. This part is the `assistant` module with its panel and pages. Each
record is in MADR shape. All are **Accepted** and in the open PRs.

## ADR-01. A module of the general sandbox service

- **Status:** Accepted.
- **Context:** the sandbox has one general backend, `sandbox`, with the partner dashboard as a module. The assistant needs a backend too.
- **Options considered:**
  - *A separate service.* Pro: fully isolated. Con: one more image, chart, release route and database login for a small part.
  - *A second module of `sandbox`.* Pro: one image and release route; the host keeps the general name. Con: shares a pod with the dashboard.
- **Decision:** a second module, `org.egov.sandbox.assistant`, with its own addresses, settings, schema, health entry, login rule and switch.
- **Consequences:** positive: simple deployment, clear edges. Negative: each switch-on restarts the one pod, so the dashboard is away briefly.
  Risk: an assistant fault reaching the dashboard, closed by ADR-02.

## ADR-02. Off by default, and a broken assistant never stops the dashboard

- **Status:** Accepted.
- **Context:** the assistant needs a key and a database that the sandbox does not need otherwise; the dashboard is already in use.
- **Options considered:**
  - *Fail fast on a wrong setting.* Pro: loud. Con: takes the dashboard down with it.
  - *Stand-in that reports "not started".* Pro: dashboard unaffected. Con: someone must read health or the log.
- **Decision:** nothing loads without `ASSISTANT_ENABLED=true`; a wrong setting leaves a stand-in; database, model, LnP or Keycloak away fail only its
  answers; health is always alive; the tables step runs with `GO_ON_AFTER_FAILURE=true`.
- **Consequences:** positive: no harm to neighbours, tried on a laptop Kubernetes. Negative: a fault is quiet; health must be checked after switching on.

## ADR-03. The admin's own login, and only reads

- **Status:** Accepted.
- **Context:** the assistant must read the account's set-up, and anyone can sign up.
- **Options considered:**
  - *A service account with wide read rights.* Pro: works without the admin's session. Con: sees more than the admin; one more secret.
  - *The admin's own token, reads only.* Pro: sees exactly what the admin may see; a new account works at once. Con: cannot act for the admin.
- **Decision:** every LnP call uses the admin's token, passed per call, never stored or sent to the model. No tool writes.
- **Consequences:** positive: no privilege beyond the admin. Negative: admins still click through each step. Risk: none new to LnP.

## ADR-04. Personal details kept from the model, by code

- **Status:** Accepted.
- **Context:** questions are free text; LnP records can hold citizens' and staff details.
- **Options considered:**
  - *Rely on the model's instructions.* Pro: simple. Con: no guarantee.
  - *Mask typed text, allow-list look-up fields, stand-ins for numbers.* Pro: enforced in code. Con: names are found by cue words; detection without cues is a later hardening step.
- **Decision:** `PersonalDataGuard` and `NumberStandIns` on every question and look-up; a new field never reaches the model until added to the list.
- **Consequences:** positive: personal data stays on eGov's side. Negative: each new look-up needs its allow-list entry.

## ADR-05. Its own database schema, not the dashboard's event path

- **Status:** Accepted.
- **Context:** a chat must continue on any pod, open only for its own admin; eGov needs what was asked.
- **Options considered:**
  - *Events through Kafka and PostHog, like the dashboard.* Pro: one data path. Con: free-text questions would leave for an outside analytics service.
  - *Postgres schema `assistant`.* Pro: text stays in eGov's database; counts read directly. Con: a database login and a tables step.
- **Decision:** Postgres, schema `assistant`, retention `ASSISTANT_KEEP_CHATS_DAYS` (180).
- **Consequences:** positive: privacy and simple reads. Negative: one more thing to back up.

## ADR-06. Whole knowledge base with every question, cheapest good model

- **Status:** Accepted.
- **Context:** answers must be right and the cost per question low.
- **Options considered:**
  - *Send the five best entries (search).* Pro: short prompt. Con: missed answers when the right entry was not picked.
  - *Send the whole knowledge base with prompt caching.* Pro: more right answers; caching makes repeats cheap. Con: the base must stay small.
- **Decision:** `ASSISTANT_HELP_IN_PROMPT=true`, capped at 180,000 characters; Haiku first (`ASSISTANT_CLAUDE_MODEL`), chosen on more than 200
  admin questions.
- **Consequences:** positive: better answers at low cost. Negative: removing old entries matters more than adding new ones.

## ADR-07. eGov edits the answers on a page, no approval step, model only flags conflicts

- **Status:** Accepted.
- **Context:** eGov's team must view and change all content, only the team may edit, a save must apply at once, and conflicts must be visible.
- **Options considered:**
  - *Edit files and release.* Pro: reviewed in code. Con: needs a developer and a release for each answer.
  - *Inside the dashboard.* Pro: one page. Con: the dashboard only shows numbers; editing every account's answers is a different job.
  - *A page of its own with an editor role.* Pro: right job, right role. Con: a wrong save is live everywhere at once.
- **Decision:** `/assistant-content/`, read with `egov-viewer`, edit with `assistant-editor`; entries lie over the files; every text kept; the model
  points out conflicts and never blocks a save.
- **Consequences:** positive: no release for content. Negative: mistakes go live; **Earlier texts** and **Bring back** are the way back.

## ADR-08. The panel lives in the sandbox plugin, with a small hook in the admin app

- **Status:** Accepted.
- **Context:** the panel must appear in LnP's admin console without putting sandbox code into the product.
- **Options considered:**
  - *Build the panel into the admin app.* Pro: no hook. Con: sandbox code inside the product.
  - *Plugin with a hook.* Pro: sandbox pieces stay out of LnP; an older app shows nothing. Con: 7 small files in the admin app still change.
- **Decision:** Help centre and panel in `plugin.js`, drawn in a shadow DOM; the admin app gets a **Help** button and the hook.
- **Consequences:** positive: the console cannot be broken by the panel. Negative: PR 219 needs the LnP admin app owners' review.
