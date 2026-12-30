# 10. Tests

**Host:** the `sandbox` service and LnP's admin console in the DIGIT sandbox. This part is the `assistant` module with its panel and two pages.
Every result below ran on a laptop. **None ran on a real cluster, the real LnP or the real Keycloak with this code.**

## Strategy

| Level | What | Tool | Where |
|---|---|---|---|
| Unit and database (backend) | settings check, login rules, personal-data guard, stand-ins, rude words, answer check, look-ups, measures, CSV, content store and history, mail, Kafka-away log of the dashboard module | JUnit, a real Postgres | `services/sandbox/src/test`; `mvn test`. Database tests need an empty Postgres (`TEST_DB_URL`) and **empty the database they are given** |
| Unit (website) | panel mounting and events, plugin, dashboard page and info boxes, content page, shared sign-in | Vitest | `apps/sandbox`, `npm test` |
| Browser, end to end | the content page and the panel on built images | Playwright | scripts kept outside the code repos |
| Kubernetes | the whole sandbox on a laptop cluster with chart drafts; each neighbour broken once | kind, Helm | drafts kept outside the code repos |
| Answer quality | sets of admin questions on the real model with a stand-in LnP; a grader marks each answer; a person reads the doubtful ones | Python scripts | kept outside the code repos |
| Image scan | not recorded for these images | | |

How to run the backend tests: [assistant.md, "Run the tests"](https://github.com/digitnxt/license-certificate/blob/feat/sandbox-assistant-content/docs/services/sandbox/assistant.md#run-the-tests).

## Results

| Date (2026) | Code | What | Result |
|---|---|---|---|
| 30 Dec | images from PR 209 and PR 226 | end to end with stand-in LnP and Keycloak and the real model: ask, "couldn't find", add an entry, ask again, remove, bring back | **7 of 7, 0 browser errors** |
| 30 Dec | PR 209 | `assistant.yaml` against the controllers | 20 of 20 calls match |
| 21 Dec | PR 209 (247 test methods today) | backend tests with a real database | **247 of 247** (230 for PR 204 alone) |
| 21 Dec | PR 220, PR 226 | website tests | 80 on PR 220, 110 on PR 226, all pass; all 49 dashboard info boxes opened in a browser |
| 21 Dec | PR 226 | browser checks of the content page with the real model | 18 of 18 |
| 20 Dec | all six joined | laptop Kubernetes rehearsal (below) | passed |
| 16 Dec | conflict check | planted conflicts found | 5 of 5, three runs |
| 16 Dec | knowledge of 16 Dec | 386 questions never seen before, real model, stand-in LnP, three test accounts | 2 missed; 29 with a claim the grader doubted, read and fixed where wrong |
| 15 to 16 Dec | same | 40 new general questions, read by a person | 35 right, 0 wrong, 5 incomplete or "couldn't find" (4 fixed after) |
| 15 to 16 Dec | same | 77 questions on a real sandbox account, read-only | 14 wrong or incomplete at first reading; faults fixed and asked again on a saved copy |
| 15 to 16 Dec | same | volume across all sets | more than 3,400 answers, about 1,400 different admin questions |

**Laptop Kubernetes rehearsal (20 Dec)**, real model, stand-ins for LnP, Keycloak and PostHog:
- Off: the dashboard works as before. On without the key: the dashboard works, the assistant says what is wrong. On with the key: all works.
- Content page in the browser 18 of 18; Help panel 4 of 4; five questions at once, about 6 seconds.
- Taken away one at a time: database (also during start), model key, Kafka, Keycloak, LnP. The dashboard answered each time; the assistant came back
  by itself; only a new key needs a restart.
- Switched off again: the team's edits stay. One version back on the newer tables: works.
- With the database away, a new pod took about 75 seconds to start. Memory at most about 350 MB of a 1.8 GB limit.

The answer-quality runs predate the last knowledge changes; many earlier sets were questions the knowledge base was tuned on, so their scores mean
"passes our own questions", not more.

**Variant B** (local only, see [deployments/three-role-local.md](deployments/three-role-local.md)): 25 Nov, version 0.4.0: 413 unit and 130
integration tests pass; Kubernetes test 102 of 102 (upgrading from earlier versions); image scan 0 critical, 0 high; six break-it rounds (guards,
logins, mutation testing, generated junk against the API, instructions hidden in data on the real model, pod killed mid-answer) found and fixed 12
real faults. 7 Dec, version 0.5.0: 438 unit and 139 integration tests, panel 43 of 43; the Kubernetes test not rerun.

## Not tested

- A real cluster, eGov's Helm charts and eGov's build pipeline.
- The real LnP and its Keycloak with this code; the newest account look-ups ran only on a stand-in LnP.
- The dashboard's real Keycloak realm with the editor role and the `/assistant-content/*` redirect.
- The **Help** button inside the deployed admin app.
- A real mail server, and the weekly mail.
- The cluster's database rights (create schema, read and write).
- The "what admins did next" match on real dashboard data.
- Translations by native readers.
- Load above five questions at once, and more than one pod.
- The whole question set after the last knowledge changes.
- An image scan of these images.

**Build note:** images built from a Windows checkout of `license-certificate-ui` fail (nginx entry-point scripts get CRLF line ends, the container
exits with 127). Build from a checkout with `core.autocrlf=false`, or on Linux or macOS.
