# 13. Status and roadmap

**Host:** the DIGIT sandbox (`sandbox` service, sandbox website, LnP's admin app), and for variant B the LnP product itself. This part is the help
assistant, the dashboard's **Help assistant** page and the **Assistant content** page. State as of 30 Dec 2026.

## One-liner

An in-console assistant that answers LnP admins from their own account and a knowledge base eGov's team edits live; complete and tested on a laptop,
in six open PRs, with a three-role version for the product built alongside.

## Current status

| Piece | Status |
|---|---|
| Assistant module in `sandbox` (answers, look-ups, guards, limits, mail) | In an open PR (204) |
| Knowledge base, 254 entries, and behaviour rules | In an open PR (204) |
| Content store, history and conflict check (backend) | In an open PR (209) |
| Technical guide `assistant.md` and OpenAPI `assistant.yaml` | In an open PR (209) |
| What admins did next (list for the dashboard) | In an open PR (206) |
| Help centre and panel in the sandbox plugin; hook in the admin app | In an open PR (219) |
| Dashboard page **Help assistant**; info-box texts | In an open PR (220) |
| Page **Assistant content** | In an open PR (226) |
| Deployment on the sandbox | Not running (stages in [deployments/sandbox.md](deployments/sandbox.md)) |
| Chart and environment changes for switching on | Planned (drafted, not raised) |
| Community forum instead of mail | Planned |
| Variant B: three-role assistant in `lpms-agent` | Local only |

## Repos, branches, PRs, images, deployments

Both eGov repos are private; all six PRs target `dev-sandbox`, are open and mergeable, with no human review yet.

| Order | PR | Branch | Head | Size | State |
|---|---|---|---|---|---|
| 1 | [license-certificate 206](https://github.com/digitnxt/license-certificate/pull/206) | `feat/sandbox-dashboard-help-page` | `3d73f75` | +149, 10 files | open |
| 2 | [license-certificate 204](https://github.com/digitnxt/license-certificate/pull/204) | `feat/sandbox-assistant` | `a5437c9` | +10,659, 100 files | open |
| 3 | [license-certificate 209](https://github.com/digitnxt/license-certificate/pull/209) | `feat/sandbox-assistant-content` | `40b85a5` | +12,132 incl. 204 | open |
| 1 | [license-certificate-ui 220](https://github.com/digitnxt/license-certificate-ui/pull/220) | `feat/sandbox-dashboard-help-page` | `daf4ca2` | +1,280, 17 files | open |
| 2 | [license-certificate-ui 219](https://github.com/digitnxt/license-certificate-ui/pull/219) | `feat/sandbox-assistant` | `77d4853` | +1,600, 20 files | open; touches LnP's admin app (7 small files), needs the LnP admin app owners' review |
| 3 | [license-certificate-ui 226](https://github.com/digitnxt/license-certificate-ui/pull/226) | `feat/sandbox-assistant-content` | `53a27bb` | +4,562 incl. 219, 220 | open |

Merge order: backend 206, 204, 209; website 220, 219, 226. Details per PR: [15 review guide](15-review-guide.md).

| Item | State |
|---|---|
| Images `sandbox`, `sandbox-db`, `license-sandbox`, `license-admin` | built by eGov's pipeline after merge; none pushed for this part |
| Sandbox deployment | Not running; In an open PR |
| Variant B code | local folder `lpms-agent/` (0.5.0); no image of it pushed |
| Earlier standalone package | an admin-only package in a separate public repo, superseded by the sandbox module |

## Known issues

Each is closed by a stage below.

| Issue | Closed by |
|---|---|
| Not yet run on a real cluster, the real LnP or the real Keycloak | stages 2 and 3 |
| Two sentences in `assistant.md` not yet in PR 209: that empty review settings leave eGov's team no way in, and that messages to the team go by mail (forum not built); plus a link to a step-by-step editors' page | stage 1 |
| Website images fail when built from a Windows checkout (CRLF); build with `core.autocrlf=false` | stage 2 |
| The per-minute limit is counted per pod | stage 5 |
| The model can be wrong; only figures are checked against what was read | ongoing, stage 4 |
| Panel translations not checked by native readers; the content page is English only | stage 4 |
| The "what admins did next" match not checked on real data | stage 3 |

## Built so far

| Variant | Done |
|---|---|
| A. Sandbox admin assistant | the assistant module, 254-entry knowledge base, console map with live menus and **Open** buttons, guards, limits, mail; the dashboard's **Help assistant** page with quality, speed and cost readings; the **Assistant content** page with history and conflict check; 247 backend and 110 website tests; laptop Kubernetes rehearsal with each neighbour broken; end to end 7 of 7 |
| B. Three-role assistant | citizen, officer and super user panels; L1 support status look-up with an L2 summary; per-account switch and key; allow-list, number stand-ins, figure check, per-fact citations; cost per query measured; 6-month retention; actions built and closed; break-it tested in six rounds; 438 unit and 139 integration tests |

## Next stages

1. **Review and merge the six PRs.** Delivers the code on `dev-sandbox` with the doc sentences added. Unlocks eGov's pipeline building the images.
2. **Deploy with the assistant off.** Delivers the dashboard's info boxes and a hidden **Help assistant** page, with nothing visible to admins.
   Unlocks a safe base: the sandbox and dashboard proven unchanged.
3. **Switch it on for the sandbox.** Backend first, then the **Help** button, with the key, editor role and mail in place. Unlocks real use: every
   sign-up gets help, and eGov sees real readings for the first time.
4. **Tune on real use.** Weekly gap answers, a first set of targets for [03](03-success-measures.md), native-reader translations, a retention
   rule for content history. Unlocks measurable answer quality and cost per account.
5. **Harden.** Name detection without cues, a shared per-minute count across pods, a scan of the images, load beyond five at once. Unlocks
   wider opening of the sandbox.
6. **Bring the three-role capabilities into the product.** Citizen and officer panels, L1 support look-ups and per-account keys from variant B,
   on the same module shape as variant A. Unlocks the assistant for every LnP install, not only the sandbox.
7. **Community forum.** When a forum exists, **Send to the team** and **Reach out to us** post there. Unlocks shared answers between partners.

## Changelog

- 30 Dec 2026: end to end on the images of PRs 209 and 226, 7 of 7; OpenAPI checked against the code, 20 of 20.
