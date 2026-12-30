# 06. Flows

**Host:** DIGIT Studio on DIGIT 3.0. This part is the eligibility block. Each flow says which services it touches, the steps, and its state.

## Flow 1. The action passes (Demo)

**Touches:** Studio's case page, Studio's application service, the workflow, MDMS (Studio's records), the block.

```mermaid
sequenceDiagram
  participant O as Officer
  participant S as Studio application service
  participant B as Eligibility block
  participant W as Workflow
  O->>S: PUT the case with action ACTION_2 (Verify Doc)
  S->>S: read the service's events, find ELIGIBILITY at ACTION_2
  S->>B: POST /eligibility/v1/studio/_plugin (form, step settings)
  B->>B: read rule set TL_DEMO_ELIGIBILITY v1, keep only NumberofEmployees
  B-->>S: 200, outcome ELIGIBLE
  S->>W: move the case
  S-->>O: Successfully Verify Doc
```

The case moves to **Field Inspection Pending**. Seen on Studio's own screens with 4 employees.

## Flow 2. Not eligible, the action stops (Demo)

**Touches:** the same.

```mermaid
sequenceDiagram
  participant O as Officer
  participant S as Studio application service
  participant B as Eligibility block
  O->>S: PUT the case with action ACTION_2
  S->>B: POST /eligibility/v1/studio/_plugin
  B-->>S: 422, message with the reason, outcome NOT_ELIGIBLE
  S-->>O: error, the case is not moved
```

- The case stays at **Pending for Verification**. Seen with 25 employees, again and again.
- Studio runs a required step **before** it moves the workflow and saves the case, so a stop leaves nothing half done.
- The officer sees Studio's error code for the action; the reason is inside the server's answer (showing it is Planned, Studio).
- The citizen still sees "Pending for Verification".
- **Flag mode instead:** the block answers 200 with `NOT_ELIGIBLE` and `flaggedForOfficer: true`, and the case moves on. Seen on Studio; the flag
  is kept nowhere until Studio keeps answers.

## Flow 3. A fault (Built and tested; Studio's side Demo)

| What goes wrong | The block answers | A required step | An optional step |
|---|---|---|---|
| no rule set, a wrong version, a mistake in the rules, MDMS down | 200, `NOT_CHECKED` with the reason (`onNotChecked: BLOCK`: 422) | goes on (or stops if set) | goes on |
| a register is slow, down or refuses | the rule is "an officer checks" inside 2.5 s for all look-ups | goes on, `NEEDS_CHECK` | goes on |
| the block is down or doesn't answer | nothing | **Studio stops the action** | goes on |
| a step setting is wrong | the safe choice, named in `settingsNotes` | as the safe choice says | goes on |

So the only way a fault stops an applicant is the block being unreachable at a required step, or a designer choosing `onNotChecked: BLOCK`.

## Flow 4. The rule writer publishes a rule set (Built and tested)

**Touches:** the block's rules screen, the block, the login server's keys, MDMS.

```mermaid
sequenceDiagram
  participant R as Rule writer
  participant UI as Rules screen
  participant B as Eligibility block
  participant K as Login server keys
  participant M as MDMS
  R->>UI: write or change rules
  UI->>B: POST /v1/rulesets/_validate
  B-->>UI: mistakes, if any
  UI->>B: POST /v1/rulesets/_try with sample answers
  B-->>UI: the result, saves nothing
  R->>UI: Publish
  UI->>B: POST /v1/rulesets/_publish with the writer's login
  B->>K: check the signature, realm and role
  B->>M: read the highest version, create version plus one
  B-->>UI: published code and version
  UI-->>R: keep this version in the service's step
```

- An older version is never changed. Two publishes at once: one is refused (`ELIGIBILITY_PUBLISH_CONFLICT`).
- A rule set reading a sensitive field needs the reason in `sensitiveFields` and an approver role.
- Who published, with which role, is saved with the version and logged.

## Flow 5. The officer sees the result (panel Built and tested; Studio keeping the result Planned)

**Touches:** Studio's case page, the block's result screen.

```mermaid
sequenceDiagram
  participant O as Officer
  participant P as Studio case page
  participant F as Result screen in a frame
  participant B as Eligibility block
  O->>P: open the case
  P->>F: load /eligibility/ui/result.html
  F-->>P: ELIGIBILITY_READY
  P->>F: ELIGIBILITY_CONTEXT with the kept result
  F-->>O: outcome, each rule met or not, what to check
  O->>F: Check now (optional)
  F->>B: POST /v1/_check with the officer's own token
  B-->>F: a fresh result, saves nothing
```

## Flow 6. The designer chooses the rule set (Planned, Studio)

1. In the designer, the step's form calls `GET /eligibility/v1/rulesets` for the account (header `X-Tenant-ID`): codes, names and versions.
2. The designer picks a rule set and a version, and stop or flag.
3. On publish, Studio writes the `events` entry with `ruleSetCode`, `ruleSetVersion` and `mode`, and `required` to match.

The block's list call is built; the designer part is Studio's.

## Flow 7. A republish changes the form (Built and tested)

After a service is published again, the host calls `POST /eligibility/v1/rulesets/_validate` with the form and `"formMustMatch": true`. It
lists rules that read a field the form no longer has, so the rule writer fixes them before applications go to an officer.
