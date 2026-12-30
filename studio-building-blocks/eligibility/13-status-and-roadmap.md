# 13. Status and roadmap

**Host:** DIGIT Studio on DIGIT 3.0 (eGov's Studio development environment), and later LnP on DIGIT 3.0. This part is the eligibility block, the
first building block on Studio. State as of 31 Dec 2026.

## One-liner

A rules check any Studio service can call at any action, stop or flag, with a plain reason for each rule; working on Studio's own screens from a
demo address, with no change to Studio's code.

## Current status

| Piece | Status |
|---|---|
| A check at any Studio action, called by Studio's own step runner | Demo |
| Stop mode (HTTP 422) and flag mode | Demo |
| Four outcomes, plain reasons in three languages | Built and tested (English seen on Studio) |
| Rules owned by the block, saved in MDMS as versions | Built and tested against stand-ins; the demo uses a folder |
| Rules screen: write, check, try, publish with a login | Built and tested |
| Officer's result panel | Built and tested |
| Registry and LnP look-ups with the caller's access | Built and tested against stand-ins |
| Field policy (no names, sensitive fields only with approval) | Built and tested |
| List of rule sets for the designer (`GET /v1/rulesets`) | Built and tested |
| Plain check for other products (`POST /v1/_check`) | Built and tested |
| Studio keeps the result and shows it | Planned (Studio) |
| The designer picks the rule set and keeps the step | Planned (Studio) |
| The reason shown to the officer and the citizen on a stop | Planned (Studio) |
| Code in an eGov repo, eGov-built image, chart, release route | Planned (next stage) |
| LnP calls the check | Planned |

## Repos, images, deployments

| What | Where |
|---|---|
| Code | runs from a build outside eGov's repos. **Bringing it into an eGov repo is the next stage** |
| Image | built locally for the demo; no published image yet |
| Chart | written for eGov's common chart; tested on a local cluster; not yet in eGov's chart repo |
| Studio's trusted list | the development environment trusts the demo address (a change in DIGIT-DevOps, merged) |
| Studio records | `Studio.PluginRegistry` `eligibility.check` and `Studio.OperationMaster` `ELIGIBILITY` on a test account |
| Deployments | [deployments/studio-dev.md](deployments/studio-dev.md) (Demo), [deployments/egov-release-route.md](deployments/egov-release-route.md) (Planned) |

## Known issues
All on Studio's side, and each is a next stage on the roadmap, not a fault of the block:
- A flag is not seen: Studio does not keep or show a block's answer yet.
- A stop shows only an error code: the reason is in the server's answer, not on the screen.
- A designer's republish removes the hand-added step.
- A stop at apply clears the citizen's form, so stops sit at officers' actions.

## Roadmap

**Built so far**
- The rule engine with three rule kinds, versions, field policy and look-ups.
- Two call shapes: Studio's step and a plain check.
- The rules screen and the officer's panel, in English and Portuguese.
- The chart, tested on a local cluster with upgrade and rollback.
- The check running on Studio's own screens, stop and flag, at apply and at officers' actions, beside Studio's fee and in a chain.
- A guide for adding any block to a Studio service, and the architecture every block shares.

**Next stages**
1. **Code into an eGov repo**, with an eGov-built image, the chart in eGov's chart repo and the release route; the block runs inside the cluster
   next to Studio's application service, with rules in MDMS.
2. **The designer picks the rule set**: Studio lists the block's rule sets and writes the step on publish, and keeps it on republish.
3. **Studio keeps and shows the result**: one record per run with the case, out of the applicant's reach, shown in a panel (the block's
   result screen, or Studio's common renderer).
4. **The reason on screen**: the block's `message` shown to the officer and the citizen on a stop.
5. **The answer in the shared block shape**, once Studio agrees it ([../architecture.md](../architecture.md#the-answer-a-block-gives)).
6. **LnP on DIGIT 3.0** calls the check after submit.
7. **The next blocks** on the same path: the document verifier, the risk score, the inspection app and booking
   ([../use-cases.md](../use-cases.md)).
