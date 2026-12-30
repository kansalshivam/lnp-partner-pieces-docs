# 13. Status and roadmap

> **Host:** LnP (licences and certificates on DIGIT). **This part:** the citizen chat, a separate service beside one LnP
> account. Where every piece stands on 30 Dec 2026, what is known to need work, and the next stages.

## One-liner

A connector that lets an LnP account's citizens find, apply for and track a licence from the Claude app, with LnP
keeping every rule and the citizen submitting on a page of their own.

## Current status

| Piece | State |
|---|---|
| Citizen chat 0.1.3 code (9 tools, login server, review and OTP pages, own database) | Built and tested (65 tests, kind 10/10) |
| Image `easeac/lpms-agent:0.1.3` (amd64, arm64) | Live on Docker Hub (scan 0 critical, 0 high per records) |
| Helm chart (DIGIT `common` chart form) | Built and tested |
| Release on eGov's test environment, one account | Not running (since about 17 Dec 2026) |
| Code in an eGov repository | Planned |
| eGov-built image, chart in helm-charts, Argo/Kargo entries | Planned |
| Renewal and download improvements | Local only (later unreleased line) |
| One setup for many accounts | Planned |

## Repos, branches, PRs, images, deployments

| Item | Link or place | State |
|---|---|---|
| Code 0.1.3 | delivery package (source, chart, tests); identical to the image | Not yet in an eGov repository; no branch or PR |
| Image | `easeac/lpms-agent:0.1.3` on Docker Hub | Live; personal account, to move to eGov's registry |
| Deployment | [deployments/test-environment.md](deployments/test-environment.md) | Not running |
| Release route | [deployments/egov-release-route.md](deployments/egov-release-route.md): [LnP repo](https://github.com/digitnxt/license-certificate) `services/lpms-agent/` and `build/build-config.yml`, [helm-charts](https://github.com/egovernments/helm-charts) `charts/digit3/lpms/lpms-agent/`, [DIGIT-DevOps](https://github.com/egovernments/DIGIT-DevOps) Argo and Kargo entries | Planned |

Changelog: 0.1.3 is the security-update release (Tomcat, Jackson, patched base image) of the citizen chat; fixes for
renewal and download exist in a later unreleased line.

## Known issues

Each is in the chat's own code and is closed by a stage below.

| # | Issue | Effect | Closed in stage |
|---|---|---|---|
| K1 | Start-up reads the account's Keycloak realm | If the realm is missing the service does not start; today's state | 1 |
| K2 | Integration and kind tests read a real realm at start | They need a stand-in login before they run again | 2 |
| K3 | Code tidy-up before the move into eGov's repository: one error message names a tool that does not exist, two stale comments, version labels, build inside the image, default settings | Clearer code, eGov's pipeline builds it | 2 |
| K4 | Missing key files are made inside the container | Mount the two keys as a secret so logins survive a restart | 2 |
| K5 | Application lists read at most 50 per service | Older applications beyond 50 are not shown | 3 |
| K6 | Minute limit and login and page state live in one pod's memory | Runs as one replica | 5 |

## Roadmap

### Built so far

| Delivered | State |
|---|---|
| Plain-language apply and track for any configured LnP service, from the Claude app | Built and tested |
| Own login server on the account's phone and OTP login; permission page; allowed assistants per account | Built and tested |
| Review page with documents, declaration, consent and OTP; nothing filed from the chat | Built and tested |
| Fee and its parts when due; send-back answered in the chat; first-time profile | Built and tested |
| Encrypted storage, refresh rotation and reuse detection, limits, daily clean-up | Built and tested |
| Load: 0 errors up to 400 simulated citizens | Built and tested (0.1.1) |
| Helm chart, image, release on eGov's test environment, connected from claude.ai | Ran; Not running since about 17 Dec |

### Next stages

1. **Back up on a working account.** Point the test release at an account whose login exists (or let it start without the realm,
   K1), publish its link and QR. *Unlocks:* a live demo and real use on eGov's test environment again.
2. **Into eGov's repository and release route.** Code in the LnP repo with K2 to K4 closed, tests on the stand-in, an
   eGov-built image, the chart in helm-charts, Argo and Kargo entries, the old image line removed. *Unlocks:* one way to
   deploy, eGov's own builds and reviews.
3. **Renewal and download improvements released,** with K5 closed. *Unlocks:* renewals and licence downloads
   guided end to end from the chat.
4. **Usage figures.** A "chat" channel on applications (once LnP confirms officers' views still work) or counters.
   *Unlocks:* eGov can see how many applications come through the chat ([03](03-success-measures.md)).
5. **Many accounts.** One setup for many accounts or one directory listing, with state moved out of pod memory (K6).
   *Unlocks:* rollout to every LnP account and scaling past one replica.
6. **More assistants.** Allowed-assistant entries tried with other assistants and agents. *Unlocks:* accounts that
   prefer another assistant.
