# Architecture: how any building block plugs into Studio

**Host:** DIGIT Studio on DIGIT 3.0. Studio owns the service, the application, the workflow, roles and every screen inside Studio. A block is one
part inside it. Other blocks sit beside it, and so do other products on the same cluster, gateway and sign-in. Studio must keep working when any
block is slow, wrong, down, switched off or removed.

**State: Planned** as a whole. Each part below carries its own tag: **Demo** (works on Studio's development environment today, with no Studio
code change), **Built and tested** (in a block's code, tested locally), **Planned** (designed, waits for a Studio change or a decision).

## In one page

- **A block is a separate service** that does one job Studio does not do. It plugs into Studio only through a closed list of **sockets**:
  places in Studio where an outside piece may attach, each with a fixed contract, one safety rule and one way to switch it off.
- **A block type is not a new mechanism; it is a recipe of sockets.** A check is one socket; an inspector's app is another; a booking uses
  three. Two blocks of the same type plug in the same way.
- **Start from what Studio already has.** Studio already runs steps at workflow actions (its own fee calculator is one), chains events, and
  lets a person's app call its public APIs with that person's login. Most blocks need nothing more than these. Only a few new places are asked
  of Studio, most useful first ([what-studio-would-add.md](what-studio-would-add.md)).
- **Three rules hold for every block.**
  1. **The workflow judges every move; the block advises or stops only where the designer chose.** A block never writes the form, the
     address, the documents or the application's extra details.
  2. **Same door as a person.** A block that changes anything does it through the same public call and roles a person uses. No private
     back door.
  3. **One description per block, one install per account.** Each block ships one description file; from it, the records an account needs
     are made, installed, upgraded and removed in an order that never leaves Studio broken.

## Sockets: where a block can plug in

| # | Socket | Direction | What happens | State |
|---|---|---|---|---|
| S1 | **Step call** | Studio → block | At a workflow action, Studio calls the block with the form and the step's settings, and waits | **Demo**: works at any action. The designer can't add the step yet; it is added by hand to the service's `events` |
| S2 | **Chain** | block → Studio | The block's answer names an event; Studio runs that event's steps at once with the block's data | **Demo**: works, also from one block to another. The chained answer is not kept |
| S3 | **Act on a case** | block → Studio | The block takes its own workflow action, with a comment and files | **Planned**: no block login; how Studio hands a block access for a later action is Studio's decision |
| S4 | **Person's app** | person → block → Studio | A person uses the block's own screens; the block calls Studio's public APIs with that person's login | **Demo** for the calls (tried with an inspector's and a citizen's own login). The app's own sign-in address needs a Studio change |
| S5 | **Fee line** | Studio → block | Studio's fee calculator asks the block for one amount | **Planned** for outside blocks: Studio's calculator has its own allowed list of hosts. Studio's own fee works beside block steps |
| S6 | **List** | block → Studio data | A master-data list Studio's dropdowns read, kept up to date | **Planned**: written by a person or a Studio job, not by the block |
| S7 | **Listen** | Studio → block | The block hears that an application was saved or moved | **Planned**: through a Studio-side forwarder that sends only what the block needs |
| S8 | **Result record** | Studio keeps | Studio saves every block answer with the case, where the applicant can't change it | **Planned** (Studio) |
| S9 | **Screen slot** | Studio's screens | (a) a question type in forms and checklists, (b) a result panel of a fixed kind, (c) a link that opens a block's app | **Planned** (Studio) |
| S10 | Official output (later) | block → Studio | The block returns a file; Studio attaches it as the issued document of a stage | Planned, not asked now |
| S11 | Open or link a case (later) | block → Studio | The block opens a case in one declared service; Studio keeps the link | Planned, not asked now |
| S12 | System reader (later) | block → Studio | A read-only view of declared fields of declared services | Planned, not asked now |
| S13 | Form-time step (later) | Studio ↔ block | Studio calls the block while a person fills the form, before submit | Planned, not asked now |

S10 to S13 are named now so a block that needs them waits for them, instead of reaching for a wider door.

**Not a socket, on purpose:**
- **Code inside Studio's page.** Loaded code would run with all the page's rights and join Studio's release. A block's screens live at its own
  address; Studio links to them (S9c).
- **A direct call inside the cluster** that skips the gateway. Every call a person's app makes goes through the gateway with that person's login.
- **Writing the application's data.** A block may suggest; a person or Studio writes.

**Not a block** (so nobody tries): payment's own life (gateways, refunds) is the platform's; consent and audit over all blocks must run before
Studio sends anything to any block, so it is Studio's; the workflow's shape (stages, parallel approvals) is drawn in the designer; translation
and accessibility of Studio's own screens are Studio's.

### What each socket does when a block fails

| Socket | Block is slow | Block is down | Switched off or removed |
|---|---|---|---|
| S1, optional step | the person waits (today until Studio's own limit, about 30 s); the case goes on | the case goes on; nothing is recorded today | the step is skipped once its `events` entry is removed |
| S1, required step | the officer waits | **the action stops for everyone** (Demo: tried) | remove the `events` entry **before** the records, or every action with the step fails |
| S2 | inside the same click | logged by Studio | the event is not emitted |
| S4 | the person waits in the block's screen | the person uses Studio's own screens | the link hides |
| S5 | the action waits | the action fails for every applicant | must fall back to a fixed amount (Planned) |
| S6 | the old list stays | the old list stays | the list stays as last written |
| S7 | messages wait | messages wait | the forwarder stops sending |

**Fails open or closed, chosen per socket.** An optional step fails open (the case goes on, "not checked" is recorded once Studio keeps answers).
A required step fails closed, only where the designer chose it and can turn it back to optional. A fee fails closed, because a wrong bill is
worse than a late one. Two kinds of "no" are never mixed: a **business answer** ("not eligible") and a **technical failure** ("not checked,
and why").

## Block types as recipes of sockets

| Type | Sockets | Who decides | Examples | State |
|---|---|---|---|---|
| T1 **Instant advice or stop** | S1 (+S8, S9b) | the officer, or the stop the designer chose | eligibility, documents present, risk score | **Demo** (eligibility); keeping and showing the answer Planned |
| T2 **Slow advice** | S1 or S7 to start, S3 to finish from a waiting stage | the officer | reading a document with a model, plan checks | Planned |
| T3 **App a person opens** | S4 + S9c | the person, within their roles | field inspection, a citizen's assistant | Studio's calls **Demo**; sign-in and link Planned |
| T4 **Question in Studio's form** | S9a + S1 | the officer | inspector's location, photo | Planned (a Studio question type) |
| T5 **Fee** | S5 | Studio | a fee from another register | Planned for outside blocks |
| T6 **Document maker** | S1 + S10 | Studio | a certificate Studio's PDF can't print | Planned (later socket) |
| T7 **Staff notification** | S2 or S7 | nobody: informs | reminders to staff, a daily digest | Planned |
| T8 **Look-up** | S1 (facts, no judgement) or S6 | the officer | a register look-up | **Demo** for the call; keeping the answer Planned |
| T9 **Scheduling** | S4 + S3 + S6 | the person, within limits | booking a visit, an inspector's day plan | Planned; parts tried |
| T10 **Another office answers** | S3 | that office | another department answers a query | Planned |
| T11 **Reader** | S4 with a person's view rights | nobody | a dashboard, an assistant that answers | Planned |

## What every block shares

### One description file
Each block has one description (`block.yaml`, **Planned**), and the running block serves the same content at its `/info` address (**Built and
tested** for eligibility: `GET /eligibility/v1/info` gives version, contract version, step modes, time limits and screens).

| Part | Holds |
|---|---|
| `id`, `name`, `version`, `contractVersion` | one lower-case name used everywhere; the block's version; the contract it speaks |
| `paths` | the block's address for each socket it uses; nothing else is called |
| `owner` | the team, a security contact and a support window |
| `does`, `doesNot`, `limits` | plain lines officers can trust it for |
| `sockets` | one entry per socket it uses, with its own settings (below) |
| `data` | fields it reads; personal or sensitive ones with a reason; what it keeps and for how long; outside hosts it calls |
| `settings` | the shape of what a designer sets for each step, with its own version, kept under the block's own name in the step's `config` |
| `runtime` | image, health addresses, resources, setting names (each starting with the block's id) |
| `messages` | message codes with plain text in each language it supports |
| `switch` | the setting that turns it off |

| Socket | The block declares |
|---|---|
| S1 | address, time budget, modes it offers (flag, stop), the fields it reads; its answer never carries bill lines |
| S2 | the events it may emit, named after itself only |
| S3 | its own action, the waiting stage it acts from, and a separate time-out action |
| S4 | its address prefix, sign-in client, the roles allowed, every Studio call it makes |
| S5 | the fee codes it answers and a maximum amount per code |
| S6 | the list, at most 100 entries, and who writes it |
| S7 | the messages it needs, and why |
| S9 | (a) the question type it checks, (b) the panel kind, (c) the link pattern, with the application number only |

### Registry, switch and install, per account
- **Today (Demo):** two master-data records per block: `Studio.PluginRegistry` (the address) and `Studio.OperationMaster` (the step's name).
  Studio's application service calls only hosts on its trusted list, a setting DevOps changes once.
- **Planned:** one install record per block per account (`Studio.BlockInstall`: block, version, contract version, switch, sockets, address);
  the trusted list made from installed blocks, the whole address compared, with no restart; the switch read by Studio's step runner, so a
  switched-off block is skipped and recorded as "not checked (switched off)". Until then, no step of a block whose switch lives only inside the
  block is set to required.
- **One account at a time.** A block is in an account only when that account installs it; new accounts get none by default.
- **Caches.** Studio keeps its master data for about 10 minutes (seen on the development environment), so each install, change and removal step
  waits that long before the next.

### Versions
- Three versions: the **block's** (its code), the **contract's** (per socket; Studio would support the current and the previous major), and
  the **settings'** (what a designer saved for one step).
- **The main version is in the address** (`/v1/`). A change that breaks the contract gets a new address and a new registry record; services move
  one by one, and the old address runs until none uses it (Built and tested for eligibility; versions are passed on by Studio, not compared).
- **Settings are pinned in the step** (for eligibility: `ruleSetVersion`), so a published service never changes by surprise.
- **Pinned with the case (Planned, Studio):** a case keeps the block steps and settings of the service version it started on.
- Requests and answers: unknown fields ignored. Stored records: unknown fields refused.

### Sign-in and roles
- **S1, S5:** Studio calls the block inside its own request; the block takes no login of its own.
- **S3:** no block login. The block acts only with access Studio passes on, under Studio's existing roles (Planned).
- **S4:** the person signs in with the account's sign-in; Studio's roles decide what they may read and do (Demo: Studio's role limits held for an
  inspector and a citizen).
- **S6:** a person or a Studio job writes the list.

### Data a block may see
- A block reads only the fields its settings name, and never logs answers or names (Built and tested for eligibility).
- Personal data: none by default. A sensitive field needs a reason and the account's approval.
- No block receives applicants' contact details; messages to applicants go through Studio's own notifications.
- **Planned (Studio):** Studio sends only the fields a block declares.

### Where the answer is kept and shown
- **Kept (Planned, Studio):** one record per run, with the case, where the applicant can't change it: block, version, action, status, reason,
  time and a small `data`. One record for every time the step runs. For a first phase the Studio team proposes the application's extra
  details, provided the applicant can't change that part; the final place is the Studio team's decision.
- **Shown (Planned, Studio):** one panel per block on the case page, titled "Advice from <block>", of one fixed kind (text, check list, key and
  value, map point, file list). Block text is always plain text. Screen words: "Advice: no issue found", "Advice: look at this", "Advice not
  available (reason)".
- **Today:** Studio reads the answer, uses only fee lines and further events from it, and drops the rest. A stop shows the officer only an
  error code.

### Health
Each block has liveness and readiness addresses, and every outside call it makes has a time limit.

## The answer a block gives

**Today (Demo)**, Studio acts on the HTTP status and on `emits` (further events); fee lines come from Studio's own fee step:

| The block answers | Required step | Optional step |
|---|---|---|
| HTTP 200 | the action goes on | goes on |
| HTTP 4xx or 5xx, or no answer | **the action stops** | goes on; Studio logs it |
| HTTP 200 with `"status": "FAILURE"` | goes on: Studio reads only the HTTP status | goes on |

**Planned shape** for every block, so Studio can keep and show it the same way:

```json
{
  "block": "eligibility", "runId": "issued by Studio", "status": "FLAGGED", "reason": null, "stopRecommended": false,
  "messageCode": "ELIGIBILITY_NOT_MET", "message": "plain words",
  "checks": [ { "code": "MAX_EMPLOYEES", "result": "FLAGGED", "found": "25", "limit": "at most 10" } ],
  "versions": { "block": "0.2.5", "contract": "1.1", "settings": "TL_DEMO_ELIGIBILITY@1" },
  "checkedAt": "...", "data": { }
}
```

- `status`: `PASSED`, `FLAGGED`, `INFO` (facts, no judgement), `NOT_CHECKED`, `PENDING`; `STOPPED` is written by Studio only.
- `reason`, only with `NOT_CHECKED`: `SWITCHED_OFF`, `INPUT_MISSING`, `SETTINGS_INVALID`, `DEPENDENCY_DOWN`, `QUOTA`, `BLOCK_ERROR`; and, written
  by Studio, `HOST_TIMEOUT`, `HOST_SWITCHED_OFF`, `NOT_REACHED`.
- A missing required input is `FLAGGED`; a fault is `NOT_CHECKED`. Never a silent pass.
- A block other than a fee block never sends bill lines.

The eligibility block's answer today has its own shape (`outcome`: `ELIGIBLE`, `NOT_ELIGIBLE`, `NEEDS_CHECK`, `NOT_CHECKED`); moving it to this
shape is a block change, done once Studio agrees the shape.

## Never harm Studio or the other blocks

| Rule | How |
|---|---|
| Advice by default | A step is optional unless the designer chooses stop for that action |
| Nothing at the apply action that clears the form | Until Studio keeps the citizen's form when a step stops it, a stop sits at an officer's action, not at apply (tried: at apply, the citizen loses the form) |
| Short | A block answers in a few seconds; slower work becomes slow advice (T2). Planned (Studio): a per-step time limit and a breaker per block |
| Safe to repeat | The same call twice gives the same answer and no second effect (Built and tested for eligibility) |
| One step entry per block | Each block has its own operation, never added to another's; inside one operation the first failure skips the rest |
| No loops | A block emits only events named after itself; Studio would refuse cycles (Planned) |
| Neighbours untouched | Names carry the block's id (address, settings, roles); one block's switch, settings and address never touch another's |
| Put the fee step last | A failed required step ends the whole action, other steps included |
| Other hosts later | A block's core knows nothing of Studio's shapes; Studio's request shape sits in a thin adapter, so the same block can sit in another product (eligibility already serves two shapes) |

## Install, upgrade, remove (per account)

**Install** (today by hand, Planned as one install run per account, numbered and safe to rerun like Studio's own account set-up):

| Socket | What an account gets |
|---|---|
| any | the install record, settings defaults, the block's messages per language |
| S1 | `OperationMaster` + `PluginRegistry` records; the trusted host |
| S4 | the app's sign-in client; its address behind the gateway; access rules for its own paths |
| S5 | the calculator's allowed host |
| S9 | the slot entry, once the slot exists |

**Upgrade.** Same contract: a new version runs beside the old one, and accounts move one at a time, a trial account first. New contract: a new
id beside the old; services move one by one; the old one is removed only when no live case still expects it.

**Remove, in this order:**
1. Switch the block off.
2. Take its steps out of every service's `events`; point fee slabs elsewhere.
3. Wait for Studio's cache (about 10 minutes), and for cases waiting on the block's own action, if any.
4. Remove routes, access rules and sign-in clients, then the registry records and the install record.
5. Uninstall the block.

Removing the registry records **before** step 2 makes every required step at that action fail (Demo: tried).

## Decisions

| # | Decision | Status |
|---|---|---|
| D1 | Sockets are a closed list (S1-S9 now, S10-S13 named); types are recipes of sockets | Proposed to the Studio team |
| D2 | A block changes nothing through a back door; writes go through the same call and roles a person uses | Proposed |
| D3 | No outside code inside Studio's page; a block's screens live at its own address | Proposed |
| D4 | Advice by default; stop only where the designer chose it, never at apply until Studio keeps the form | Proposed; works today |
| D5 | One description per block; one install per account, like Studio's own account set-up | Proposed |
| D6 | No block login: a block acts only with access Studio passes on | Agreed with the Studio team |
| D7 | Apps a person opens are blocks too, with the account's existing sign-in | Agreed with the Studio team |
| D8 | The rule is made in the block, chosen in the designer, and Studio keeps and shows the result | Agreed in principle with the Studio team; where the result is kept is theirs to confirm; Studio side Planned |

## Not known, not tried
- A block deployed inside eGov's cluster: not yet; the first block runs outside the cluster at a demo address.
- S3 (a block taking its own action), S5 from an outside block, S6 and S7: designed, not tried.
- A block opening an applicant's uploaded files on DIGIT 3.0: waits for a way Studio and DevOps choose.
- The account's time zone and language are not in the step call today.
