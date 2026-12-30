# Admin assistant

**Host:** LnP (eGov's licences and certificates product on DIGIT) as it runs in the DIGIT sandbox ([try.digit.org](https://try.digit.org)). This
part is a second module of the sandbox's general `sandbox` service, beside the partner dashboard, with a Help panel inside LnP's admin console. It is
not a product of its own.

**State: In an open PR.** All of it is in six open pull requests, none merged, none deployed. Once merged it stays off until `ASSISTANT_ENABLED=true`.

## Overview

**What it is.** Help inside LnP's admin console for the admin of an account. The admin presses **Help**, then **Ask the assistant**, asks a "how do
I" question and gets a short answer about their own account, with a button that opens the right page.

It has three pieces:

| Piece | Used by | Where |
|---|---|---|
| The help assistant (panel) | an account admin | LnP's admin console: **Help**, then **Ask the assistant** or **Reach out to us** |
| The dashboard page **Help assistant** | eGov's team | `/partner-dashboard/assistant`: what admins asked, what it could not answer, what they did next |
| The page **Assistant content** | eGov's team | `/assistant-content/`: read, add, change and remove what the assistant answers from |

**What it does.**
- Answers from what is set up in **the admin's own account** (read live from LnP with the admin's own login) and from a written knowledge base of
  254 entries about the console, the product, the staff and citizen portals, the sandbox and how-to videos.
- Knows the console: `find_in_console` reads the admin's live menus and screen labels, so it names the real menu and button, and an **Open**
  button under the answer goes to that page.
- Says when it does not know, and offers **Send to the team** (a mail with the chat). **Reach out to us** writes to the team directly.
- Keeps personal details away from the AI model; limits use per account per day and per admin per minute.
- Lets eGov's team see what is asked and fix the answers themselves on a page of their own. A saved change is used from the next question, with no
  release.

**What it does not do.** It never changes anything in LnP: it only reads. It serves only admins, not staff or citizens. It does not post to a community
forum (only mail is built). It has not yet run on a real cluster, the real LnP or the real Keycloak.

**Worked example.** An admin asks "What is the fee for a food licence?"
1. The panel sends the question with the admin's own login token.
2. The module takes out phone numbers, emails, ID numbers and the admin's own name. Application numbers become `ref-1`, `ref-2`.
3. The model asks for a look-up of the service. The module reads its fee from LnP with the admin's token and drops every field that is not on an
   allow-list.
4. The model writes the answer. A sentence with a figure that was not in what was read is replaced by a note.
5. The admin sees the answer word by word, an **Open** button for the fees page, and **Useful** / **Not useful**.
6. If the admin presses **Not useful**, the question appears on the dashboard's **Help assistant** page. Someone in eGov's team presses **Write an
   answer**, saves it on **Assistant content**, and the next admin who asks gets the new answer.

## Variants

| | A. Sandbox admin assistant (main) | B. Three-role assistant |
|---|---|---|
| For whom | account admins on the DIGIT sandbox | citizens, officers (employees) and super users of one LnP install |
| Where it runs | module `assistant` of the general `sandbox` service, `/sandbox/assistant/v1` | the separate `lpms-agent` service (beside the citizen chat), `/assistant/v1` |
| Opened from | **Help** in LnP's admin console | a side panel in the citizen app, employee app and admin console |
| What it answers from | the admin's own account, live; a 254-entry knowledge base that eGov's team edits on a page | per-role information tools, live; a product FAQ file |
| Extras | content page, dashboard page, conflict check, mail to the team | L1 support status look-up with an L2 summary, per-account switch and own key, per-fact citations, actions (built, switched off) |
| Code | six open PRs in eGov's repos | local |
| State | **In an open PR** | **Local only** (break-it tested, no image pushed) |

The rest of this folder describes variant A unless it says B. Variant B in short: [04 high-level design](04-high-level-design.md#variants-what-differs-and-why)
and [deployments/three-role-local.md](deployments/three-role-local.md).

## Pre-requisites

- The DIGIT sandbox with LnP's admin console loading the sandbox plugin (`VITE_SANDBOX_PLUGIN_URL`), and the `sandbox` service with its partner
  dashboard.
- The admin console and `/sandbox/` on the same host name.
- A PostgreSQL database (a schema of its own, `assistant`, so it can be shared).
- An API key for the AI model, with a monthly spend limit.
- The partner dashboard's Keycloak realm (`partner-dashboard`) for eGov's team, with the roles `egov-viewer` and `assistant-editor`.
- Optional: a mail server for **Send to the team** and **Reach out to us**.

## Key Functionalities

| Functionality | Status |
|---|---|
| Help button and Help centre in the admin console; side panel; answers word by word | In an open PR |
| Answers from the admin's own account, read live with the admin's login; only reads | In an open PR |
| `find_in_console`: live menus and labels, up to two **Open** buttons per answer | In an open PR |
| Knowledge base of 254 entries; how-to video links | In an open PR |
| Personal-data guard, allow-list of fields, application number stand-ins, figure check | In an open PR |
| Rude or explicit messages answered with a fixed warning, never sent to the model | In an open PR |
| Daily token limit per account, questions per minute per admin | In an open PR |
| **Send to the team** and **Reach out to us** by mail | In an open PR |
| Panel words in six languages; answers in the language of the question | In an open PR (translations not checked by native readers) |
| Dashboard page **Help assistant**: use, outcomes, quality, speed, cost estimate, what admins did next | In an open PR |
| Page **Assistant content**: search, add, change, remove, bring back, earlier texts, conflict check | In an open PR |
| Optional grading of answers by a second model call | In an open PR (off by default) |
| Posting to a community forum instead of mail | Planned (not built) |

## Deployment Details

It will run in the DIGIT sandbox, inside the `sandbox` service pod that already runs the partner dashboard, and in the sandbox website container.
Nothing of it runs today. Deployment comes in two stages: merge and deploy with everything off, then switch on. See
[deployments/sandbox.md](deployments/sandbox.md). Variant B runs only on a laptop: [deployments/three-role-local.md](deployments/three-role-local.md).

## Configuration Details

Every setting, its meaning and its default: [05 low-level design](05-low-level-design.md#configuration-parameters) and
[12 operations](12-operations.md#settings-and-secrets). Off is the default: without `ASSISTANT_ENABLED=true` nothing of it starts and none of its settings
are needed.

## Integration Details

**Integration Scope.** The host is LnP's admin console in the sandbox. The assistant adds a **Help** button through the sandbox plugin, reads LnP's
APIs with the admin's own token, and adds two pages for eGov's team to the sandbox website.

**Integration Benefits.** Admins get answers about their own account without leaving the console. eGov's team sees where admins get stuck and fixes
the answers without a developer. The host keeps working as before if the assistant is slow, wrong, down or off.

**Integration Steps.**
1. The admin app passes the plug-in hook: `getToken`, `navigate`, `consoleBase`, `onHelpReady`, `watchLanguage` (`apps/admin/src/lib/sandboxPlugin.ts`,
   PR 219).
2. The sandbox website turns the panel on with `VITE_SANDBOX_ASSISTANT_ENABLED=true`.
3. The `sandbox` service turns the module on with `ASSISTANT_ENABLED=true` and its settings; the `sandbox-db` image makes its tables.
4. The dashboard's realm gets the role `assistant-editor` and the redirect address `/assistant-content/*`.
5. Any other button can open the panel: `window.dispatchEvent(new CustomEvent('digit-open-help'))`.

**To remove it:** switch the panel off, then the module. The console shows no Help button, the dashboard hides its **Help assistant** page, and
everything else stays. The schema `assistant` can then be dropped. See [12 operations](12-operations.md#rollback-and-removal).

## Reference Docs

**Doc Links** (eGov's repos are private: the links open for people with access. While the PRs are open, files are on the PR branches.)

| Doc | Link |
|---|---|
| Technical guide (switch on, settings, APIs, limits) | [`docs/services/sandbox/assistant.md`](https://github.com/digitnxt/license-certificate/blob/feat/sandbox-assistant-content/docs/services/sandbox/assistant.md) on PR 209 |
| OpenAPI | [`docs/services/sandbox/assistant.yaml`](https://github.com/digitnxt/license-certificate/blob/feat/sandbox-assistant-content/docs/services/sandbox/assistant.yaml) on PR 209 |
| The sandbox service and its modules | [`docs/services/sandbox/sandbox.md`](https://github.com/digitnxt/license-certificate/blob/feat/sandbox-assistant-content/docs/services/sandbox/sandbox.md) |
| Panel README | [`apps/sandbox/src/plugin/README.md`](https://github.com/digitnxt/license-certificate-ui/blob/feat/sandbox-assistant-content/services/license-certificate-ui/apps/sandbox/src/plugin/README.md) on PR 226 |
| Content page README | [`apps/sandbox/src/assistant-content/README.md`](https://github.com/digitnxt/license-certificate-ui/blob/feat/sandbox-assistant-content/services/license-certificate-ui/apps/sandbox/src/assistant-content/README.md) on PR 226 |

**API List:** 20 calls under `/sandbox/assistant/v1`, in [09 API](09-api.md).

## Read only your part

| I am | Read |
|---|---|
| Product manager | this page, [01](01-problem-and-scope.md), [03](03-success-measures.md), [11 user guide](11-user-guide.md) |
| Someone who keeps the answers right | [14 how to add content](14-how-to-add-content.md) |
| Reviewer of the six PRs | [15 review guide](15-review-guide.md) |
| DevOps | [12 operations](12-operations.md), [deployments/sandbox.md](deployments/sandbox.md) |
| Frontend developer | [05](05-low-level-design.md#front-end), [09 API](09-api.md) |
| Backend developer | [04](04-high-level-design.md), [05](05-low-level-design.md), [06 flows](06-flows.md), [07 decisions](07-decisions.md), [10 tests](10-tests.md) |
| Security or privacy reviewer | [08 security and privacy](08-security-and-privacy.md) |
| Status and roadmap | [13 status and roadmap](13-status-and-roadmap.md) |

## Where is everything?

| I want | Open |
|---|---|
| The six PRs | backend [206](https://github.com/digitnxt/license-certificate/pull/206), [204](https://github.com/digitnxt/license-certificate/pull/204), [209](https://github.com/digitnxt/license-certificate/pull/209); website [220](https://github.com/digitnxt/license-certificate-ui/pull/220), [219](https://github.com/digitnxt/license-certificate-ui/pull/219), [226](https://github.com/digitnxt/license-certificate-ui/pull/226) |
| What to look at in each PR | [15 review guide](15-review-guide.md) |
| The backend module | [`services/sandbox/src/main/java/org/egov/sandbox/assistant`](https://github.com/digitnxt/license-certificate/tree/feat/sandbox-assistant-content/services/sandbox/src/main/java/org/egov/sandbox/assistant) |
| The knowledge base and behaviour rules | [`services/sandbox/assistant/knowledge`](https://github.com/digitnxt/license-certificate/tree/feat/sandbox-assistant-content/services/sandbox/assistant/knowledge) |
| Its tables | [`services/sandbox/src/main/resources/db/assistant`](https://github.com/digitnxt/license-certificate/tree/feat/sandbox-assistant-content/services/sandbox/src/main/resources/db/assistant) |
| The panel in the admin console | [`apps/sandbox/src/plugin/assistant`](https://github.com/digitnxt/license-certificate-ui/tree/feat/sandbox-assistant-content/services/license-certificate-ui/apps/sandbox/src/plugin/assistant) |
| The page **Assistant content** | [`apps/sandbox/src/assistant-content`](https://github.com/digitnxt/license-certificate-ui/tree/feat/sandbox-assistant-content/services/license-certificate-ui/apps/sandbox/src/assistant-content) |
| The dashboard page **Help assistant** | [`screens/Assistant.tsx`](https://github.com/digitnxt/license-certificate-ui/blob/feat/sandbox-assistant-content/services/license-certificate-ui/apps/sandbox/src/partner-dashboard/screens/Assistant.tsx) |
| How to add and change answers | [14 how to add content](14-how-to-add-content.md) |
| What is done and what is next | [13 status and roadmap](13-status-and-roadmap.md) |
| The neighbour in the same service | [../partner-dashboard/](../partner-dashboard/README.md) |
