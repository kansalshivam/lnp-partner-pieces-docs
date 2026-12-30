# Deployment: Studio's development environment (demo address)

**State: Demo** (working on 30 and 31 Dec 2026).

> **Host:** DIGIT Studio on DIGIT 3.0, on eGov's Studio development environment. **This part:** one eligibility block, running outside eGov's
> cluster at a public demo address, called by Studio's application service as a step of one test service.

| Item | Value |
|---|---|
| Block | eligibility 0.2.5, one container |
| Rules | one made-up rule set (`TL_DEMO_ELIGIBILITY` version 1: at most 10 employees), in a folder (`ELIGIBILITY_STORE=file`) |
| Look-ups | made-up records (`ELIGIBILITY_REGISTRY_MODE=standin`); the demo rule uses none |
| What is open from outside | only `POST /eligibility/v1/studio/_plugin`, through a small gate in front of the container; the screens, rule sets and publishing are not reachable |
| Address | a fixed public `https` address |
| Studio's trusted list | the address's host is in `PLUGIN_TRUSTED_HOSTS` of Studio's application service (a change in DIGIT-DevOps for this environment, merged) |
| Studio records | `Studio.PluginRegistry` `eligibility.check` (that address, version 1.1); `Studio.OperationMaster` `ELIGIBILITY` |
| Service | one test service, a published copy of a trade-licence service, with one entry in `events`: `ACTION_2` (Verify Doc), required, stop mode |
| Applications | test applications with made-up details |

## What it shows
An officer presses Verify Doc: 4 employees moves on to Field Inspection Pending; 25 employees is stopped and stays at Pending for Verification.
See [../../tried-on-studio.md](../../tried-on-studio.md) for every other run on this environment.

## How it was set up
1. The block started in its container, with the demo rule set in its folder.
2. The gate opened only the step address, and the public address pointed at the gate.
3. DevOps merged the host into Studio's trusted list; Studio's application service restarted.
4. The two records written to the test account's MDMS.
5. One entry added to the test service's `events`; in force after about 10 minutes.

## What it needs to keep working
The container and the gate running, the public address up, the host on the trusted list, the two records, and the `events` entry (a republish
of the test service from the designer removes it).

## Taking it out
1. Remove the `events` entry from the test service; after about 10 minutes the service works as before.
2. Remove the two records.
3. Take the host off Studio's trusted list (a DIGIT-DevOps change).
4. Stop the container, the gate and the public address.

Nothing else on the environment was changed, and the block wrote nothing to Studio's data.

## What comes next
This demo is replaced by the block running inside eGov's cluster, at an in-cluster address, with rules in MDMS:
[egov-release-route.md](egov-release-route.md).
