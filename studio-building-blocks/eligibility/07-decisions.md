# 07. Decisions

**Host:** DIGIT Studio on DIGIT 3.0. This part is the eligibility block. Each decision in MADR form. Decisions about every block (sockets, one
description per block, no block login) are in [../architecture.md](../architecture.md#decisions).

## ADR-01. The rules belong to the block, saved in MDMS as versioned data

- **Status:** Accepted. Agreed with the Studio team: the rule is made in the block, chosen in the designer.
- **Context.** Conditions change with each notice. Studio's designer has no place for them, and code changes need a release.
- **Options.** (a) Rules in each service's code. (b) Rules in Studio's own designer. (c) Rules owned by the block, written in its screen and saved
  in MDMS.
- **Decision.** (c). The block's rules screen writes them; MDMS keeps them as one record per version; the step names the code and version.
- **Consequences.** A rule changes without a release, and the same rules serve Studio and LnP. Studio needs only a list to pick from (the block's
  `GET /v1/rulesets`). A folder store exists for one computer and the demo only.

## ADR-02. A published version never changes; the step pins it

- **Status:** Accepted.
- **Context.** An officer must be able to explain an old result, and a published service must not change by surprise.
- **Decision.** Each publish adds version n+1; earlier versions are never edited. The step names `ruleSetVersion`.
- **Consequences.** More records over time; a change reaches a service only when someone points the step at it.

## ADR-03. Never refuse by itself; stopping is the designer's setting

- **Status:** Accepted.
- **Context.** A wrong "no" harms an applicant; a host may still need a hard stop for a rule that can't be waived.
- **Options.** (a) Always stop. (b) Never stop. (c) Flag by default, stop where the designer chooses.
- **Decision.** (c), with one setting `mode` (`FLAG` or `STOP`), and Studio's `required` written from it.
- **Consequences.** The default is safe. A stop needs the designer's choice, and today shows the officer only an error code until Studio shows the
  reason.

## ADR-04. A fault is "not checked", never yes or no

- **Status:** Accepted.
- **Context.** Rules may be missing, MDMS or a register may be down, a field may be empty.
- **Decision.** Rules that can't run give `NOT_CHECKED` with the reason; a missing answer or a failed look-up is "an officer checks". In stop
  mode a fault lets the action go on unless `onNotChecked: BLOCK`.
- **Consequences.** No applicant is stopped by a fault unless a designer chooses it. Officers see more "check this" when registers are down.

## ADR-05. Stop as HTTP 422

- **Status:** Accepted.
- **Context.** Studio stops a required step only on an HTTP error; a 200 with `status: FAILURE` passes (seen on Studio).
- **Decision.** A stop is HTTP 422 by default, with the plain reason first in `message`. `blockAs: STATUS` is kept for a host that reads the
  status.
- **Consequences.** Works with Studio today. Studio turns it into its own error, so the reason reaches the screen only once Studio shows it.

## ADR-06. No database; the host keeps the result

- **Status:** Accepted. Studio keeping the result is Planned.
- **Context.** The host has the case; a second copy of results would drift and hold personal data.
- **Decision.** The block keeps nothing. It answers one record (`data`) per run for the host to keep, and frames a panel that shows it.
- **Consequences.** Restart and replace at will; nothing to back up. Until Studio keeps the answer, a flag reaches nobody but the log line.

## ADR-07. A time budget for all look-ups

- **Status:** Accepted.
- **Context.** A slow register would hold the officer's action.
- **Decision.** 2.5 s for all look-ups of one check; whatever is not answered in time goes to the officer.
- **Consequences.** The block answers inside the host's limit (`recommendedTimeoutMs`, 5,000 ms with the defaults).

## ADR-08. Registers are asked only yes or no, with the caller's own access

- **Status:** Accepted.
- **Context.** A rule may need a fact another office keeps (household verified as poor, a valid licence).
- **Decision.** The block asks "is there such a record?" with the caller's own access; the register decides what that person may see.
- **Consequences.** No copy of anyone's record; a refusal means "an officer checks".

## ADR-09. The block checks the publishing login itself

- **Status:** Accepted.
- **Context.** Publishing is the block's one write; a gap in the gateway must not let anyone change rules.
- **Decision.** The block checks the login's signature against the realm's keys, the account from the login, and a publishing role. An ID token
  is refused.
- **Consequences.** Publishing is off until roles and the login server are set; who published is saved with the version.

## ADR-10. Fields needing approval are listed in the rules, with reasons

- **Status:** Accepted.
- **Context.** Some services need an identity number or a health fact; a reviewer must see that at once.
- **Decision.** Names, phones and emails are never read. Sensitive fields are read only when the rule set lists them in `sensitiveFields` with a
  reason and an approver publishes it.
- **Consequences.** The rule set itself shows what personal facts a service reads, and why.

## ADR-11. Studio's call shape in one adapter

- **Status:** Accepted.
- **Context.** Studio, LnP and later hosts send different shapes.
- **Decision.** `StudioPluginController` reads Studio's shape; `EligibilityController` gives a plain check; the engine knows neither.
- **Consequences.** A new host is a new adapter, not a change to the rules engine.
