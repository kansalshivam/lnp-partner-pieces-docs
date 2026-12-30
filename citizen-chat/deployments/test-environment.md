# Deployment: eGov's test environment

**State: Not running** (checked read-only on 30 Dec 2026).

> **Host:** LnP (licences and certificates on DIGIT) on eGov's test environment. **This part:** one release of the
> citizen chat, set up for one test account there.

| Item | Value |
|---|---|
| Image | `easeac/lpms-agent:0.1.3` |
| Replicas | 1 |
| Accounts served | one test account |
| Public address | the environment's domain, path `/lpms-agent` (Claude uses `.../lpms-agent/mcp`) |
| How it was deployed | the older route: an image line in the environment's file in DIGIT-DevOps, with the chart in DIGIT `common` chart form |
| Ran | November to early December 2026: connected from claude.ai by the link, listed the account's services |
| Today | crash-loops since about 17 Dec 2026; public health answers 503 |

## Why it is not running
The account this release was set up for no longer has its login realm. At start-up the chat reads that realm's login
settings ([13 K1](../13-status-and-roadmap.md#known-issues)); the lookup fails and the app exits, and Kubernetes restarts
it. LnP is not affected, and nothing else depends on the release.

## What brings it back
Either point the release at an account whose login exists (account code, realm, that realm's `citizen` client accepting
`<public address>/login/oauth2/code/*`, connector name and notice for that account, then redeploy), or retire it there
([12 Rollback and removal](../12-operations.md#rollback-and-removal)) and bring it back through
[the release route](egov-release-route.md). This is stage 1 of the [roadmap](../13-status-and-roadmap.md#next-stages).

## What it needs
The realm and return address above; the LnP gateway; a database (its own or the cluster's); the `lpms-agent` secret with
the two keys; an ingress path open to the internet.
