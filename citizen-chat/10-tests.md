# 10. Tests

> **Host:** LnP (licences and certificates on DIGIT). **This part:** the citizen chat beside one LnP account. Most tests
> use a stand-in LnP and Keycloak; some runs used eGov's test environment on test accounts, as recorded.

## Strategy

| Level | What | Tool |
|---|---|---|
| Unit | Answer checking, assistant policy, encryption, renewal lock, renewal fields, status wording | JUnit (Maven Surefire), `*Test.java` |
| Integration | The whole app with real PostgreSQL and a stand-in LnP inside the test: MCP end to end, login server, permission page, token rotation and reuse, limits, clean-up, every tool, review and OTP pages | Spring test, Testcontainers (Maven Failsafe), `*IT.java` |
| Kubernetes | The Helm chart on a local kind cluster with PostgreSQL, a DIGIT-like `egov-config` and `db` secret, and the secret from the cluster-configs template | `deploy/test/run_k8s_test.py` |
| Image scan | Critical and high findings in the image | Trivy |
| Load and robustness | Many simulated citizens on whole journeys; scripted odd cases | `stress-test/` with a stand-in LnP |
| End to end | Claude driving the chat; runs on the test environment with test accounts | Claude Code and the Claude app |

## Results

| Run | Version | Date | Result |
|---|---|---|---|
| `mvnw verify` | 0.1.3 | 11 Nov 2026 | **65 tests, 0 failures**: 17 unit, 48 integration (test reports in the build) |
| kind install | 0.1.3 | 11 Nov 2026 | **10 of 10**: secret renders; a missing setting stops the install and names it; pod ready with its tables; non-root uid 10001; tables in the cluster database; login settings and protected-resource document name the public address; `/mcp` refuses without login and points to it; readiness at the context path; same signing key after a restart |
| Image scan | 0.1.3 | 11 Nov 2026 | 0 critical, 0 high (records) |
| Load | 0.1.1 | 31 Oct 2026 | 0 errors at 10, 50, 100, 200 and 400 simulated citizens (laptop, stand-in LnP at 100 ms a call); at 400 tool p50 1.3 s, p95 2.3 s |
| Robustness | 0.1.1 | 31 Oct 2026 | 72 of 72 checks in 14 scenarios (expiry, rotation and reuse, four Submit presses file one, another citizen's link refused, OTP mistakes, LnP down or silent, login ending mid-chat, minute limit, restart) |
| Test environment, read-only | 0.1.1 | 31 Oct 2026 | 4 questions, tools 0.6 to 1.0 s, nothing filed |
| Test environment, filings | before 0.1.1 | 27 to 30 Oct 2026 | Applications filed through the chat on test services (with and without documents, OTP, organisation, area, dates), correct on the citizen website; a send-back answered in the chat |
| Deployed on the test environment | 0.1.3 | November to early December 2026 | Connected from claude.ai by the link; services listed |

0.1.3 carries the same code paths as 0.1.1 plus renewal, download-notice and security updates; load and robustness were
not re-run on 0.1.3.

## Not tested

- The tests as they stand today: the integration and kind tests read a real Keycloak realm's login settings at start,
  and that realm is gone, so they stop before running (a next stage gives them the stand-in's addresses).
- More than one pod (not supported).
- Many accounts at once.
- Load on a real pod or with real people.
- The Claude app on a phone; Team or Enterprise Claude accounts.
- Assistants other than Claude.
- Organisation applicants and applicant-chosen dates in automated tests (live runs only).
- Switching assistants off on a live deployment; rollback to an older image.
- Keycloak's "revoke refresh token" setting on the account.
- Accessibility of the pages.
- Penetration test.
