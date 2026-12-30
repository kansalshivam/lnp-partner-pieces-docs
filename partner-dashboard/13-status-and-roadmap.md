# 13. Status and roadmap

**Host:** LnP on DIGIT. The partner dashboard is one part beside LnP; on the DIGIT sandbox it is the `dashboard` module of the general
`sandbox` service and one page of the sandbox website. This page says what is built, where it runs, and the next stages of the work.

## One-liner

A read-only view of how every LnP account moves from sign-up to daily use, built only from what LnP already sends, live on the DIGIT
sandbox and running on eGov's test environment, with the partner portal view as the next major stage.

## Built so far

| What | Result | Tag |
|---|---|---|
| Push-only data path: cleaner and forwarder from LnP's Kafka to PostHog, allow-list, scrambled application keys, payment matching, retries | no change to LnP; no personal data out; nothing lost while PostHog is down | Live, Running |
| 65 numbers in eight groups, each explained on its card | the figure set agreed with eGov, with its review points applied | Live |
| Seven pages plus account, service and installation pages; partner and environment filters | eGov's onboarding team sees who needs help, how fast accounts go live, and how they are used | Live |
| The dashboard as a module of the general sandbox service | own addresses, login, settings, health entry and switch; Kafka or PostHog trouble never stops the host | Live |
| Server mark | only events from this service count | Live |
| Base variant for the LnP product app | dashboard on eGov's release route; data path running since 4 Nov 2026 | Running |
| Final tested package for the product (cleaner, forwarder and dashboard on eGov's release route) | ready for the partner API | Built and tested, held |
| Help assistant page, info boxes on every card, quiet log while Kafka is away | ready for review | In an open PR |

## Current status

| Piece | Where | Tag |
|---|---|---|
| Dashboard module (improved) | try.digit.org, since 17 Dec 2026 | Live |
| Dashboard page `/partner-dashboard/` | sandbox website, try.digit.org | Live |
| Help assistant page, `admin_tasks` list | backend PR 206, pages PR 220 | In an open PR |
| Info boxes on every card | pages PR 220 | In an open PR |
| Quiet Kafka log (`KafkaAway`) | backend PR 206 | In an open PR |
| Dashboard 0.2.0 (base) | eGov's test environment, eGov's release route | Running |
| Cleaner 0.1.3, forwarder 0.1.0 (base) | eGov's test environment, image line in DIGIT-DevOps' environment file | Running |
| Cleaner 0.1.4, forwarder 0.1.1 (security updates only) | Docker Hub | Not running |
| Final tested package for the product | not pushed | Local only |
| Partner portal view | design | Planned |
| Self or partner tag per account | design | Planned |

## Repos, branches, PRs, images, deployments

| Item | Link | State |
|---|---|---|
| Backend (improved) | [digitnxt/license-certificate, `dev-sandbox`, `services/sandbox`](https://github.com/digitnxt/license-certificate/tree/dev-sandbox/services/sandbox) | merged (PRs 203, 207, 208) |
| Pages (improved) | [digitnxt/license-certificate-ui, `dev-sandbox`, `apps/sandbox/src/partner-dashboard`](https://github.com/digitnxt/license-certificate-ui/tree/dev-sandbox/services/license-certificate-ui/apps/sandbox/src/partner-dashboard) | merged (PRs 218, 223) |
| Backend PR 206 | [license-certificate/pull/206](https://github.com/digitnxt/license-certificate/pull/206) | open |
| Pages PR 220 | [license-certificate-ui/pull/220](https://github.com/digitnxt/license-certificate-ui/pull/220) | open |
| Assistant module's review calls used by the Help assistant page | [license-certificate/pull/204](https://github.com/digitnxt/license-certificate/pull/204) | open (admin assistant) |
| Helm charts (improved) | [license-sandbox-backend](https://github.com/egovernments/helm-charts/tree/master/charts/digit3/lpms/license-sandbox-backend), [license-sandbox](https://github.com/egovernments/helm-charts/tree/master/charts/digit3/lpms/license-sandbox) | in use |
| Image (improved) | `egovio/sandbox`, built by eGov's pipeline, tag per environment by Kargo | Live |
| Base code | [digitnxt/license-certificate, `release/0.2.0`, `services/telemetry`](https://github.com/digitnxt/license-certificate/tree/release/0.2.0/services/telemetry) | Running |
| Base chart | [telemetry-dashboard](https://github.com/egovernments/helm-charts/tree/master/charts/digit3/lpms/telemetry-dashboard) | in use |
| Base images | `egovio/telemetry-dashboard:0.2.0-584239e`; `easeac/digit-telemetry-cleaner:0.1.3`; `easeac/digit-telemetry-forwarder:0.1.0` (`easeac` is a personal Docker Hub account; stage 3 moves these to eGov's) | Running |
| Base public copy | [kansalshivam/lnp-partner-dashboard](https://github.com/kansalshivam/lnp-partner-dashboard) | public, readable without eGov access |
| Final tested package | changes to the LnP repo, helm-charts and DIGIT-DevOps, not pushed | Local only |
| Deployments | [sandbox](deployments/sandbox.md), [test environment](deployments/test-environment.md), [partner portal](deployments/partner-portal.md) | |

## Next stages

1. **Merge and deploy the open PRs (206, 220).** Delivers the Help assistant page, plain info boxes on every card, and a quiet log while
   Kafka is away. Unlocks for eGov: a view of whether the help assistant actually helps admins finish tasks, and which answers need work.
2. **The partner portal view.** Delivers a partner call for the portal's server (the portal's partner id, its own key, server to server),
   partner to accounts read from the account service, answers only for that partner and nothing for an unknown one; plus the partner
   view's screens for the portal. Starts as soon as the account service gives the accounts of each partner. Unlocks: every reseller sees
   its own accounts' progress in the portal, and eGov's view gains a real filter by partner.
3. **The product on one release route.** Delivers the final tested package (cleaner, forwarder and dashboard through the LnP repo,
   helm-charts and Kargo), with the sandbox's later fixes brought over, replacing the images now in the environment file. Unlocks: one
   release route for every piece, the server mark on the product, and the fixes listed under known issues.
4. **Self or partner tag per account.** Delivers a tag on each account: signed up by itself or through a partner, and which partner, once
   the account service or the sign-up event carries it. Unlocks: onboarding numbers split by channel.
5. **Ready for many partners.** Delivers per-partner limits on the API and one query per number grouped by partner, proven with a load test
   on made-up partners. Unlocks: the portal view at scale within PostHog's shared limits.

## Known issues

| Issue | Closed by |
|---|---|
| The base variant lacks the sandbox's later fixes: refresh can stay paused after PostHog's read budget runs low; pages wait forever when a saved partner is gone or the partner list fails; a blank page after a release; week labels a day early behind UTC; wide tables on phones | stage 3 |
| Base cleaner and forwarder run from a personal Docker Hub account, outside eGov's release route | stage 3 |
| Partner means installation today, not reseller | stage 2 |
| Whether an account came through a partner is not known | stage 4 |
| Per-partner queries grow with the number of partners | stage 5 |
| Screen events carry no secret, so numbers from screens are estimates | by design: a browser cannot keep a secret |
| T04 (events that arrived twice) to count only marked events, like the other backend numbers | a change to its query file |
| At most 10,000 rows per answer; U01 reaches it first | raise its limit before it is reached |
| The store of seen licence applications grows over time | a pruning rule in the cleaner |
| One pod: an update pauses the pages for some seconds | by design ([07, ADR-6](07-decisions.md#adr-6-three-stored-copies-in-posthog-answers-held-in-memory)) |
