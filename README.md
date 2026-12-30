# LnP partner pieces: documentation

Four pieces built around **LnP**, eGov's licences and certificates product on DIGIT, the **DIGIT sandbox**
([try.digit.org](https://try.digit.org)) and **DIGIT Studio** on DIGIT 3.0, eGov's low-code builder for public services. None of them is a
product on its own: each plugs into a host and sits beside other parts.

This repo holds their functional and technical documentation. The code lives in eGov's repos; this repo links to it. The Studio building
blocks' code is not in an eGov repo yet: bringing it there is their next stage.

## The four pieces

| Piece | What it does | Host | State today |
|---|---|---|---|
| [Partner dashboard](partner-dashboard/README.md) | Shows how accounts move from sign-up to going live and to daily use | The DIGIT sandbox (a module of the general `sandbox` app); later the partner portal | Live on the sandbox. Base version running on eGov's test environment. Partner portal view planned |
| [Citizen chat](citizen-chat/README.md) | Lets a citizen apply for and track an LnP licence from the Claude app | LnP: it calls LnP's own services for one account | Deployed on eGov's test environment, not running now. See its status page |
| [Admin assistant](admin-assistant/README.md) | Answers account admins' questions about setting up LnP, from Help in the admin console, with a page where eGov's team keeps its answers right | The DIGIT sandbox (a second module of the `sandbox` app) and LnP's admin console | In six open pull requests, off until switched on. A three-role version is local only |
| [Studio building blocks](studio-building-blocks/README.md) | Small services that plug into any Studio service at a place Studio offers, starting with an eligibility check that can stop or flag an action | DIGIT Studio on DIGIT 3.0: a step at a workflow action, or an app a person opens | Eligibility: Demo on Studio's development environment, built and tested locally. The way of plugging in any block: planned, with the use cases tried on Studio's development environment (the document check not yet on DIGIT 3.0) |

## Read only your part

| I am | Open |
|---|---|
| Product manager | each piece's `README.md`, `01-problem-and-scope.md`, `11-user-guide.md` |
| DevOps | `12-operations.md` and the `deployments/` folder |
| Frontend developer | `05-low-level-design.md`, `09-api.md` |
| Backend developer | `04-high-level-design.md`, `05-low-level-design.md`, `06-flows.md`, `07-decisions.md`, `10-tests.md` |
| Security or privacy reviewer | `08-security-and-privacy.md` |
| Status and roadmap | `13-status-and-roadmap.md` |

## Same files in every piece

| File | What it holds |
|---|---|
| `README.md` | What it is, a worked example, its variants, how a host plugs it in, where everything is |
| `01-problem-and-scope.md` | Who it is for, the problem, the goal, what is in and out |
| `02-requirements.md` | User stories with acceptance criteria, non-functional requirements, and where each is in the code and tests |
| `03-success-measures.md` | How to know it works |
| `04-high-level-design.md` | Where it sits in the host, its parts, how data moves, how it is deployed |
| `05-low-level-design.md` | Module by module, errors, database, every setting |
| `06-flows.md` | The main flows, step by step |
| `07-decisions.md` | Why it is built this way |
| `08-security-and-privacy.md` | Data protection, roles, privacy screening and threat model |
| `09-api.md` | Every call, with links to the API files in the code repo |
| `10-tests.md` | How it was tested, the results, and what was not tested |
| `11-user-guide.md` | For the person using it |
| `12-operations.md` | Health, logs, settings, runbooks, maintenance, rollback and removal |
| `13-status-and-roadmap.md` | Where each part stands today, every repo, pull request, image and deployment, known issues and what comes next |
| `deployments/` | One file per place it runs or will run |

A piece may have one or two extra files (for example every number on the dashboard, or how to add the assistant's content).
The Studio building blocks have a shared part first (the architecture every block follows, how to add a block, the use cases, what was tried
on Studio and what Studio would add), then one folder per block with the same files.

## Links to eGov's repos

`digitnxt/license-certificate` and `digitnxt/license-certificate-ui` are private: their links open for people with access.
`egovernments/helm-charts` and `egovernments/DIGIT-DevOps` are public.

Code-level documents (service README, API files, how to add a number, the assistant guide) stay next to the code, so they change with it.
This repo links to them and never copies them.

## Status words

| Word | Meaning |
|---|---|
| Live | Running where its users can reach it |
| Demo | Working with the host on a test environment, from a demo address outside eGov's cluster |
| Running | Up on a test environment |
| Not running | Deployed, but down |
| In an open PR | Written and tested, waiting for review and merge |
| Built and tested | In the code and tested on a laptop; part of a piece whose other parts are further along |
| Local only | Built and tested on a laptop, not pushed |
| Planned | Designed or agreed, not built |

## What comes next

Each piece's `13-status-and-roadmap.md` says where it stands today and what comes next.
