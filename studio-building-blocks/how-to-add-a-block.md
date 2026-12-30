# How to add a building block to a Studio service

**Host:** DIGIT Studio on DIGIT 3.0. This guide adds one block as a step at one action of one published Studio service, beside Studio's own
steps. Nothing in Studio's code changes.

**State: Demo.** These exact steps ran on Studio's development environment on 30 Dec 2026, on Studio's own screens, with the eligibility block
as the example.

## What you need first

1. **The block running** at an address Studio's application service can reach: inside the cluster, or on a public `https` address for a first try.
2. **A published Studio service**, and the code of the action where the block should run (for example `ACTION_2`, an officer's "Verify Doc").
   The code is in the service's configuration, under `workflow`.
3. **Write access to the account's master data (MDMS)**, where the records go.
4. **DevOps, once**, for step 1.

## Add it in five steps

### Step 1. Let Studio trust the block's host

Studio's application service (`public-service`) calls only hosts on its trusted list. Add the block's host name, without `https://` or a path,
to its setting `PLUGIN_TRUSTED_HOSTS`, in the environment's values in DIGIT-DevOps:

```yaml
name: PLUGIN_TRUSTED_HOSTS
value: "studio-calculator-service,<your block's host>"
```

- **Keep `studio-calculator-service` in the list.** The value replaces the default; without it Studio's own fee step stops.
- DevOps merges it, and `public-service` restarts (it reads the list when it starts).
- Only the host is compared. Several blocks behind one host need this once.

### Step 2. Tell Studio where the block is

One record in `Studio.PluginRegistry`:

```json
{ "pluginCode": "eligibility.check", "version": "1.1", "emits": [],
  "endpoint": "https://<your block's host>/eligibility/v1/studio/_plugin" }
```

`emits` stays empty today: the registry's schema refuses a list here.

### Step 3. Give the step a name

One record in `Studio.OperationMaster`:

```json
{ "operationCode": "ELIGIBILITY", "label": "Eligibility", "plugins": ["eligibility.check"] }
```

One operation per block. Never add a block to Studio's own `BILLING` operation: inside one operation the first failure skips the rest.

### Step 4. Add one entry to the service's `events`

Open the service's record in `Studio.ServiceConfiguration` (its id looks like `<Module>.<Service>`). **Only the `events` list changes: add one
entry at the end.** The form, workflow, documents and fees stay as they are.

```json
"events": [
  { "id": "evt_ACTION_4", "...": "Studio's own fee step" },
  { "id": "evt_payment_collected_...", "...": "Studio's own paid step" },
  { "id": "evt_ELIGIBILITY_ACTION_2",
    "trigger": { "type": "ON_ACTION", "action": "ACTION_2" },
    "post": [ { "order": 0, "operation": "ELIGIBILITY", "version": "1.1", "required": true,
                "config": { "ruleSetCode": "TL_DEMO_ELIGIBILITY", "ruleSetVersion": 1,
                            "mode": "STOP", "locale": "en" } } ] }
]
```

| Field | What to write |
|---|---|
| `id` | any new name; `evt_<OPERATION>_<ACTION>` is easy to read |
| `trigger.action` | the action's code from the workflow, not the button's label |
| `operation` | the `operationCode` from step 3, spelled the same |
| `order` | the order of steps inside this event |
| `required` | `true`: a "no" or a fault stops the action. `false`: the case goes on whatever the block says |
| `config` | the block's own settings, from the block's own guide ([eligibility](eligibility/05-low-level-design.md#step-settings)) |

**Add this entry last,** after steps 1 to 3. With `required: true`, the action fails while anything else is missing.

Two more shapes work the same way (Demo):
- **Two blocks at one action:** two entries, or two steps in one entry's `post`, each with its own operation.
- **A chain:** an entry with `"trigger": { "type": "ON_TRANSITION", "event": "<event name>" }` runs when a block's answer names that event
  in `emits`.

**Publishing the service again from the designer removes the added entry.** Add it again after each publish, until the designer keeps block
steps (Planned, Studio).

### Step 5. Wait about 10 minutes, then try it

Studio keeps master data for about 10 minutes. Then take the action on two test applications: one that should pass and one that should not.
- **Pass:** the action goes through and the case moves on.
- **Stop:** the action fails and the case stays. Today the officer sees Studio's error code for the action
  (`WF_UPDATE_ERROR_<SERVICE>_<ACTION>`), not the block's reason.

## Choose what the block's answer does

| You want | Set `required` to | The block answers | What happens |
|---|---|---|---|
| **Stop** the action on a "no" | `true` | an HTTP error (eligibility: 422) for no, 200 for yes | on no, the action fails and the case stays |
| Only **inform** | `false` | HTTP 200 | the case goes on; Studio does not keep or show the answer yet |
| Add a **fee** | `true` | HTTP 200 with `data.demandDetails` | Studio makes the bill (Studio's own calculator works this way) |

- Only an HTTP error stops. A 200 never stops anything, whatever its body says.
- With `required: true` the action also fails when the block is down, slow past Studio's limit, or a record is missing. Use it only where that
  is right.
- **Not at apply yet.** A stop at the citizen's apply action clears the citizen's form. Put a stop at an officer's action.

## The contract

**What Studio sends** (a `POST` to the block's `endpoint`):

```json
{ "requestInfo": { "...": "who pressed the action" },
  "context": { "tenantId": "<tenant>", "serviceCode": "...", "applicationNumber": "...",
               "currentState": "...", "action": "ACTION_2", "triggeredBy": "EVENT_RUNNER" },
  "config": { "...": "the step's settings from the events entry" },
  "application": { "serviceDetails": { "BusinessDetails": { "BusinessName": "...", "NumberofEmployees": 4 } },
                   "documents": [ ], "address": { }, "workflow": { "comment": "..." } } }
```

- `serviceDetails` holds the form, grouped by section: a field is named `<Section>.<Field>`.
- The address carries the map point and locality; `documents` carries each file's id and type.
- The applicant's name and phone number are not in `application`.

**What the block answers:**

```json
{ "status": "SUCCESS", "emits": [], "data": { "outcome": "ELIGIBLE", "message": "one plain sentence" } }
```

**Rules for every block**
1. Answer in a few seconds. A person is waiting.
2. Start a "no" with one plain sentence: the reason, without codes or addresses.
3. Check your own `config`. Studio passes it on as the designer saved it.
4. If you can't decide, say "not checked", and why. Never turn a fault into a yes or a no.
5. Read only the fields you need. Never log answers, names or the caller's details.
6. The same call twice gives the same answer.

## Versions

Studio passes the `version` fields on but does not compare them. So:
- **The block's main version is in its address** (`/v1/`).
- **A change that breaks the contract gets a new address** (`/v2/`), a new registry record and a new operation. Services move one at a time;
  `/v1/` runs until none uses it.
- **Settings are pinned in `config`** (eligibility: `ruleSetVersion`), so a published service never changes by surprise.
- **Every answer carries the block's own version** (eligibility: `data.blockVersion`).

## If something doesn't work

| What you see | Why | What to do |
|---|---|---|
| "plugin endpoint host not in trusted list" | step 1 missing, or `public-service` not restarted | check the list and the restart |
| "operation master lookup failed" or "plugin registry lookup failed" | a record is missing or spelled differently | check steps 2 and 3, then wait 10 minutes |
| "plugin call failed ... HTTP 422" | the block said no: the stop is working | nothing |
| "plugin call failed" with any other text | Studio could not reach the block, or the block had a fault | check the block is running, then try again |
| The action goes through and the block was never called | the 10 minutes are not over, or `trigger.action` is wrong | wait, then compare the action's code |
| It worked, then stopped after a publish | publishing from the designer removed the entry | add the entry again |

The exact text is in the answer to the failed `PUT` call, in the browser's network tab.

## Take it out

1. Remove the entry from `events`, and wait about 10 minutes. The service works as before.
2. Remove the two records.
3. Ask DevOps to take the host off the trusted list, if no other block uses it.

Never remove the records before the entry: every action with a required step would fail.
