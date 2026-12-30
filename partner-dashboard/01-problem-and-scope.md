# 01. Problem and scope

**Host:** LnP, eGov's licences and certificates product on DIGIT. The partner dashboard sits beside LnP and only reads what LnP already
sends; on the DIGIT sandbox it is the `dashboard` module of the general `sandbox` service and one page of the sandbox website.

## The user and their need

| | |
|---|---|
| **User** | eGov's product and onboarding team, who help accounts (tenants) and partners take LnP live. Later, each reseller partner for its own accounts |
| **Need** | to see, in one place, which accounts are moving, which are stuck and where, how long going live takes, and whether live accounts are used |
| **Insight** | the answers already exist as Kafka messages and screen events, but scattered; and eGov may not read a partner's or the product's database |
| **Need statement** | eGov's onboarding team needs one trusted, explained view of every account's progress and use, built only from what LnP already sends, so that it can help the right account at the right step |

## The broader problem

**Context.** LnP is set up account by account. An account signs up, adds services from templates or builds its own, sets the document
checklist and payments, publishes, and only then receives applications and issues certificates. Partners help accounts do this.

**Problem.** Without the dashboard eGov cannot see:
- which accounts are stuck, at which step, and for how many days;
- how long going live takes, and which step slows accounts down;
- whether live accounts are really used by office staff and citizens;
- where citizens drop off when they apply online;
- whether data from each installation is arriving at all.

**Impact.** Help reaches accounts late or not at all; time to go live cannot be measured or improved; a quiet installation goes unnoticed.

## The goal

One read-only view across all accounts, with every number explained in plain words, that changes nothing in LnP, keeps no database, and
sends no personal data out of the installation. The same API later serves each partner only its own accounts.

## Scope

Tags: Live (try.digit.org), Running (eGov's test environment), In an open PR, Planned, Won't.

### Must

| Item | Tag |
|---|---|
| Read LnP's Kafka topics as one more consumer; keep only an allow-list of details | Live, Running |
| Scramble application numbers with a secret of the installation | Live, Running |
| Send clean events to PostHog; retry when PostHog is down; count an event sent twice once | Live, Running |
| eGov view of all accounts behind a Keycloak sign-in | Live, Running |
| Numbers for set-up, going live, stuck accounts, use, citizen journey, services and templates, data health | Live, Running |
| Explain every number on its card | Live, Running |
| Its own edges in the host: addresses, login rule, settings, health entry, switch | Live (improved variant) |
| Only events from this service count (server mark) | Live (improved variant) |

### Should

| Item | Tag |
|---|---|
| Filters by partner and environment on every page | Live |
| Account, service and installation pages | Live |
| Plainer info boxes on every card | In an open PR |
| Help assistant page: how admins use the help assistant and whether they did the task next | In an open PR |
| Partner view limited to named installations | Running (base); built, not used on the sandbox |

### Could

| Item | Tag |
|---|---|
| Partner view inside eGov's partner portal, partner = reseller id, accounts read from the account service | Planned |
| Tag per account: signed up by itself or through a partner, and which partner | Planned (LnP does not send it today) |
| Another language for the pages (one more texts file) | Planned |

### Won't

| Item | Why |
|---|---|
| Change LnP: new fields, API calls into it, database reads | the dashboard must never slow or change LnP |
| Any person's data: names, phones, emails, addresses, form answers, documents, payment amounts | not needed for counts; must not leave the installation |
| Act on an account (reminders, set-up changes) | the dashboard only shows |
| A database of its own | PostHog stores and counts; Keycloak holds logins |
