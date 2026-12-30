# 15. Review guide: the six PRs

**Host:** the DIGIT sandbox's general `sandbox` service and website, and LnP's admin app. This page is for reviewers of the six open PRs that add the
help assistant, its dashboard page and its content page.

Three small parts of the one sandbox app. Each has a backend PR (`digitnxt/license-certificate`) and a website PR (`digitnxt/license-certificate-ui`).
All six are open, mergeable without conflicts, and target `dev-sandbox`. All three parts stay off until the assistant is switched on, so merging
changes nothing a user sees, except the dashboard's info boxes.

## Merge order

Backend: **206, then 204, then 209**. Website: **220, then 219, then 226**. Each builds on the one before. On GitHub, 209 and 226 also show the files
of the PRs under them until those are merged: review only their own files (below). The last pair holds everything, and exactly that code was tested.

## 1. Dashboard: info boxes and the Help assistant page

| PR | What it does | What to look at |
|---|---|---|
| [license-certificate 206](https://github.com/digitnxt/license-certificate/pull/206) (10 files) | one list for the new page (what admins did after asking), and a quieter log when Kafka is away | `queries/lists/admin_tasks.sql`, `KafkaAway.java` |
| [license-certificate-ui 220](https://github.com/digitnxt/license-certificate-ui/pull/220) (17 files) | plain text in every info box, and the **Help assistant** page, hidden until the assistant is on | `locales/en.json` (the words), `screens/Assistant.tsx` |

**For a product reviewer:** read the info boxes on the dashboard (the **i** on each card). They say exactly what each number counts.

## 2. The help assistant in the admin console

| PR | What it does | What to look at |
|---|---|---|
| [license-certificate 204](https://github.com/digitnxt/license-certificate/pull/204) (100 files) | the assistant as a second module of the sandbox backend: answers from the admin's own account and the knowledge base, only reads, keeps personal details from the model | the switch (`AssistantModule`, off by default), the login rule (`login/`), what reaches the model (`safety/`), the knowledge base (`assistant/knowledge/`) |
| [license-certificate-ui 219](https://github.com/digitnxt/license-certificate-ui/pull/219) (20 files) | **Help** in the console's top bar, with **Ask the assistant** and **Reach out to us** | the panel (`plugin/assistant/`); **7 small changes in LnP's admin app** (`apps/admin/`: the Help button and the plug-in hook). They show nothing unless the sandbox plugin has the assistant on. This part needs the LnP admin app owners' review |

**For a product reviewer:** `services/sandbox/assistant/knowledge/` is what it answers from (after merging, also editable on the page below).

## 3. The page Assistant content

| PR | What it does | What to look at |
|---|---|---|
| [license-certificate 209](https://github.com/digitnxt/license-certificate/pull/209) (its own part: `assistant/content/`) | stores the team's changes, their history, and the conflict check; the docs `assistant.md` and `assistant.yaml` | `content/`, `db/assistant/migration/V5__content.sql`, the role check (`assistant-editor`) |
| [license-certificate-ui 226](https://github.com/digitnxt/license-certificate-ui/pull/226) (its own part: `apps/sandbox/src/assistant-content/`) | the page at `/assistant-content/`: search, add, change, remove, earlier texts, conflicts | the page, and the shared sign-in moved to `team-pages/` |

## Documentation that comes with the code

| For | Open |
|---|---|
| Everything about the assistant: switch on, settings, APIs, limits | [`docs/services/sandbox/assistant.md`](https://github.com/digitnxt/license-certificate/blob/feat/sandbox-assistant-content/docs/services/sandbox/assistant.md) (PR 204, extended in 209) |
| The APIs (OpenAPI) | [`docs/services/sandbox/assistant.yaml`](https://github.com/digitnxt/license-certificate/blob/feat/sandbox-assistant-content/docs/services/sandbox/assistant.yaml) |
| The whole sandbox backend and its modules | [`docs/services/sandbox/sandbox.md`](https://github.com/digitnxt/license-certificate/blob/feat/sandbox-assistant-content/docs/services/sandbox/sandbox.md) |
| Adding and changing answers, step by step | [14 how to add content](14-how-to-add-content.md) (this repo) |

## After merging

eGov's pipeline builds `sandbox` (which also makes `sandbox-db`), `license-sandbox` and `license-admin`. Nothing changes for admins until the
assistant is switched on. What switching on needs: [deployments/sandbox.md](deployments/sandbox.md).

## A quick self-check for reviewers

- With `ASSISTANT_ENABLED` unset, `/sandbox/health` lists only the dashboard and `/sandbox/assistant/` is refused.
- No call in `lnp/LnpClient` writes to LnP (one `POST`, `ui/resolve`, only reads).
- A field added to a look-up result does not reach the model until it is on the list in `PersonalDataGuard`.
- `apps/admin` shows no **Help** button when the plugin has no assistant.
