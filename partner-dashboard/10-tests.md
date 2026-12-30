# 10. Tests

**Host:** LnP on DIGIT; on the sandbox, the `dashboard` module of the `sandbox` service and its page. These are the tests of that part
only. LnP itself and the other sandbox modules are tested by their own suites.

## Strategy

| Level | What it proves | Tool | Where |
|---|---|---|---|
| Unit | mapping and allow-list, payment matching, ids, settings checks, scope, token checks, request limit, query filling, held answers, retries, key check | JUnit 5, Spring Boot test, Kafka Streams test driver; no Docker, Kafka, Keycloak or PostHog needed | `services/sandbox/src/test` (`mvn test`) |
| Integration | the API with a real token check; module switch; Keycloak down; events part faults | Spring Boot test with stand-ins | `SandboxApiTest`, `KeycloakDownTest`, `DashboardSwitchTest`, `EventsFaultTest`, `DashboardEventsTest` |
| Pages | every page renders from sample answers; each number shown is explained; errors per card | Vitest | `apps/sandbox/src/partner-dashboard` (`npm test`) |
| Browser / end to end | sign-in, sign-out, limited users, every page, info boxes; local Kafka, real local Keycloak, PostHog stand-in | browser scripts (Chromium) | run locally before each change |
| Equivalence | the same events and the same numbers as the earlier version | comparison scripts | run locally before a move |
| Kubernetes | install, probes, breaking each dependency in turn | kind on one computer | run locally |
| Real data, read only | queries answer on the real PostHog project | read-only queries | run against the sandbox's project |
| Image scan | known library flaws | Trivy | each image |

## Results

### Improved variant (sandbox)

| Date | Code | Result |
|---|---|---|
| 15 Dec 2026 | one-service version, before release | same events as the earlier version 49 of 49; same numbers 2,128 of 2,128 (every number, every period); end to end 49 of 49; pages in Chromium 31 of 31; image scan 0 critical, 0 high |
| 17 Dec 2026 | release with the stored-copy fix | 125 backend tests; on the real PostHog project, read only, 68 of 68 answers load; live with numbers the same day |
| 17 Dec 2026 | corrections after eGov's first review (backend PR 208, pages PR 223, both merged) | 126 backend tests; 66 page tests; new queries read on the real sandbox data |
| 19 Dec 2026 | `dev-sandbox` with the open PRs of the dashboard and the assistant together | 245 backend tests, 107 website tests, 18 of 18 browser checks |
| 20 Dec 2026 | same, on a local Kubernetes | each part broken once in turn: the dashboard stayed up |
| 21 Dec 2026 | pages PR 220 (info boxes, Help assistant page) | 80 page tests; all 49 info boxes opened in a browser |
| 30 Dec 2026 | `dev-sandbox` | 126 `@Test` methods in the backend suite; backend PR 206 adds `KafkaAwayTest` |

### Base variant (LnP product app)

| Date | Code | Result |
|---|---|---|
| 4 Nov 2026 | cleaner and forwarder on eGov's test environment | running; 192 events delivered, 0 failed, 0 dead-lettered |
| 7 Nov 2026 | figures on real data from eGov's test environment | 62 of 62 figures match an independent calculation |
| 24 Nov 2026 | dashboard package | service 34, pages 33, sign-in and scope 9 of 9, revoked user cut off 4 of 4, Kubernetes install 7 of 7, realm import 8 of 8 |
| 9 to 10 Dec 2026 | final tested package (held) | same events as the running pair 734 of 734; pages 32 of 32; Kubernetes 12 of 12 including 66 figures x 4 periods on the real PostHog project, read only; compose 6 of 6; recovers after a Kafka restart; image scan 0 critical, 0 high |
| public copy | `kansalshivam/lnp-partner-dashboard` | test methods in the code: common 14, cleaner 26, forwarder 18, dashboard 44; page test cases 30 |

## Not tested

- A load test of the API or of PostHog with many users or many partners.
- More than one pod.
- A screen reader on the pages; translations (only English exists).
- The Help assistant page against the deployed assistant module on try.digit.org (tested locally and on a local Kubernetes only).
- PR 206's Kafka log change on the sandbox's own Kafka.
- The partner portal view (not built).
- A penetration test.
- The base variant's held package on a shared cluster (tested on a local Kubernetes and against the real PostHog read-only).
