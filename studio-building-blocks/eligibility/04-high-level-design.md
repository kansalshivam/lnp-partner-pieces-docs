# 04. High-level design

**Host:** DIGIT Studio on DIGIT 3.0, with its application service (`public-service`), its workflow, MDMS and its screens. This part is the
eligibility block, a separate service Studio calls as a step, beside Studio's own fee step and other blocks.

## Overview

The block checks a form's answers against versioned rules and answers with an outcome and a plain reason per rule. It keeps nothing. The host
decides what the answer does (stop or go on), keeps the result and shows it. The rules are the block's own: written in its rules screen and saved
in MDMS.

## Architectural design

```mermaid
flowchart LR
  subgraph Studio [DIGIT Studio, the host]
    designer[Service designer]
    officer[Officer's case page]
    ps[Application service: runs the steps in events]
    wf[Workflow]
  end
  subgraph Block [Eligibility block]
    plug[Step address: /v1/studio/_plugin]
    check[Plain check: /v1/_check]
    engine[Rule engine and field policy]
    screens[Rules screen, officer's panel]
  end
  mdms[(MDMS: rule sets, versioned)]
  reg[DIGIT Registry]
  lnp[LnP certificate service]
  officer -->|action| ps
  ps -->|form and step settings| plug
  plug --> engine
  engine -->|read rule set, version| mdms
  engine -->|yes/no, caller's own access| reg
  engine -->|holds a valid licence?| lnp
  plug -->|200 go on, or 422 stop| ps
  ps -->|go on| wf
  screens -->|publish a new version, with a login| mdms
  officer -. frames .-> screens
```

**Components**

| Component | What it does | State |
|---|---|---|
| Step address `POST /v1/studio/_plugin` | takes Studio's step call, checks the step's settings, runs the rules, answers in Studio's shape (stop as HTTP 422) | Demo |
| Plain check `POST /v1/_check` | the same check for any other product (LnP), with the user's own token | Built and tested |
| Rule engine | decides each rule: from the form (`ANSWER`), from a register (`RECORD`), or sends it to a person (`PERSON`) | Built and tested |
| Field policy | drops every answer the rules don't read; never reads names, phones, emails; sensitive fields only with a published reason | Built and tested |
| Rule store | reads and publishes rule sets in MDMS (or a folder, for one computer) | Built and tested against a fake MDMS |
| Look-ups | asks the DIGIT Registry and LnP yes or no, with the caller's access, inside a shared time budget | Built and tested against stand-ins |
| Rules screen | write, check, try and publish rules | Built and tested |
| Officer's panel | shows a kept result, framed by the host | Built and tested; shown once Studio keeps results |
| `/v1/info` | version, contract version, step modes, time limits, screens, whether publishing is on | Built and tested |

## Design considerations

- **Part of a host.** The block owns no form, login, workflow or decision. Off or removed, the host works as before.
- **Never guesses.** A missing answer, a refused or slow look-up, or rules that can't run never become yes or no.
- **No database.** The host keeps the result; the block can be restarted or replaced at any time.
- **Rules as versioned data.** A published version never changes, so an old result can always be explained; a step pins the version it uses.
- **One thin adapter per host.** The rule engine knows nothing of Studio. Studio's call shape lives in one controller; another host gets another
  (LnP's plain check already exists).
- **Least data.** Only the answers the rules name are used; the rest is dropped before any rule runs.
- **Studio's settings are checked by the block.** Studio passes the step's `config` as saved; the block falls back to the safe choice and names
  the mistake.

## Data design

**Data flow of one check**
1. Studio sends the application (form by section, address, documents' ids), the step's settings and who pressed.
2. The block reads the rule set and version from MDMS.
3. It keeps only the answers the rules read, by name (`<Section>.<Field>`).
4. It runs each rule; `RECORD` rules ask the Registry or LnP yes or no, with the caller's access, inside 2.5 s for all.
5. It answers: outcome, a plain message, each rule's result. One log line, no answers, no names.
6. The host keeps the answer's `data` (Planned on Studio) and shows it in the officer's panel.

**Key entities**

| Entity | Where | Fields that matter |
|---|---|---|
| Rule set | MDMS schema `Eligibility.RuleSet`, one record per version | `code`, `version`, `name`, `appliesTo`, `rules[]`, `questions`, `sensitiveFields`, `published` (who, role, when) |
| Rule | inside a rule set | `id`, `kind` (ANSWER, RECORD, PERSON), `label`, `source`, `when`, `check` or `record`, `failReason`, `nextStep`, `onFail` |
| Step settings | the service's `events` entry, `config` | `ruleSetCode`, `ruleSetVersion`, `mode`, `onNeedsCheck`, `onNotChecked`, `blockAs`, `locale` |
| Result | the answer's `data`; kept by the host | `operation`, `applicationNumber`, `action`, `outcome`, `flaggedForOfficer`, `blockVersion`, `checkedAt`, `ruleSet` (code and version), `reasons`, `eligibility` (every rule's result), `settingsNotes` (mistakes in the step's settings), `error` (on not checked) |

## Technology stack

| Part | Choice |
|---|---|
| Service | Java 25, Spring Boot 4.1.1 |
| Screens | plain HTML and JavaScript, no build step, opened in a frame |
| Rules | JSON in MDMS v2 |
| Image | built from source in Docker, runs as a non-root user |
| Chart | Helm, on eGov's common chart, with a network policy (Planned on eGov's route) |

## Deployment architecture

```mermaid
flowchart LR
  subgraph today [Demo]
    ps1[Studio's application service] -->|https, trusted host| gate[Gate: only the step address] --> c1[Block container, rules in a folder]
  end
  subgraph next [Planned: inside eGov's cluster]
    ps2[Studio's application service] -->|in-cluster, trusted host| svc[eligibility service]
    gw[Gateway, for the screens and the plain check] --> svc
    svc --> mdms2[(MDMS)]
    svc --> reg2[Registry, LnP]
  end
```

## The variants

| | Demo on Studio | Inside eGov's cluster | LnP on DIGIT 3.0 |
|---|---|---|---|
| Address | public `https`, one path open | in-cluster service name | the same service, through the gateway |
| Rules | a folder | MDMS | MDMS |
| Look-ups | made-up records | real Registry and LnP | real |
| State | Demo | Planned | Planned |
