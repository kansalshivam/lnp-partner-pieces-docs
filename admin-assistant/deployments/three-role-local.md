# Deployment: variant B, the three-role assistant (local)

**State: Local only.** Built and break-it tested on a laptop. Never deployed; no image of it pushed.

**Host:** LnP itself (one install): its citizen app, employee app and admin console. Variant B lives in the separate `lpms-agent` service, beside the
citizen chat ([../../citizen-chat/](../../citizen-chat/README.md)), under `/assistant/v1`. It is off by default (`LPMS_AGENT_ASSISTANT_ENABLED=false`);
with it off the citizen chat works the same.

## What it is

A side panel in each of the three LnP apps, answering per role:

| Role | Gets |
|---|---|
| Citizen | what a service needs, its fee and documents, the state of their own application; explained form fields |
| Officer (employee) | the work in front of them: checklist questions, time left, comments needed; applicant names never sent to the model |
| Super user (admin) | the account's set-up, live: services, steps, fees, staff counts, validity and numbering |
| L1 support | a status look-up by exact application number, typed in its own box and never sent to the model, with a summary for L2 without personal data; 30 look-ups an hour per person |

Shared rules: personal-data guard with an allow-list; application numbers as stand-ins; a figure check; every answer says what was read and what was
not ("Based on / Not looked at"); a daily token limit per account; 10 messages a minute; conversations kept 180 days (6 months), configurable. Each
account switches it on in its organisation settings and may give its own model key (stored encrypted, never shown again), or one setting serves all
accounts on one key. Default models: Haiku for citizens and support, Sonnet for officers and super users. Actions (an officer action, a new licence
as a draft) are built but closed in release builds; no setting opens them.

**How it differs from A:** see [04, Variants](../04-high-level-design.md#variants-what-differs-and-why).

## How to run it

The code is in the local folder `lpms-agent/` (version 0.5.0). Its own `README.md`
has the full set-up. In short:

1. JDK 25 and Docker.
2. `docker compose up -d` (PostgreSQL on port 5433).
3. `./mvnw -B package`.
4. Run with `LPMS_AGENT_ASSISTANT_ENABLED=true`, `ANTHROPIC_API_KEY` set, and the account and Keycloak settings of an LnP install that accepts
   `http://localhost:5175` as a return address.
5. Tests: `./mvnw -B verify` (Docker running). Some tests need a live login or a model key and are skipped without them.

A demo on a stand-in LnP exists in `try-it/`; it is written for one laptop's paths and needs adapting before use elsewhere.

## What it needs to go further

A home inside the product's own release route, the same edges as variant A (own addresses, settings, schema, switch), and per-role checks on real LnP.
This is stage 6 of [13 status and roadmap](../13-status-and-roadmap.md#next-stages).
