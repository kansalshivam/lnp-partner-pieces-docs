# 14. Every number

**Host:** LnP on DIGIT. The partner dashboard sits beside LnP; on the DIGIT sandbox it is the `dashboard` module of the general `sandbox` service and one page of the sandbox website. This page explains that part's numbers.

For product managers and anyone reading the dashboard. Each number below says what it means, what it is counted from, and on which page
it is shown. The meaning and the source are the same texts the pages show under **How is this counted?**, so this page and the dashboard
never disagree. Setup and deployment are in [sandbox.md](https://github.com/digitnxt/license-certificate/blob/dev-sandbox/docs/services/sandbox/sandbox.md); how to add a number is in [add-a-number.md](https://github.com/digitnxt/license-certificate/blob/dev-sandbox/docs/services/sandbox/add-a-number.md).

**Words used here**

| Word | Means |
|---|---|
| account | one LnP account (a tenant), for example one municipality |
| instance | one installation of LnP that sends data, for example the sandbox |
| live | the account got an application in the last `DASHBOARD_DORMANT_DAYS` days (30) |
| stuck | no application yet, and no new set-up step for more than `DASHBOARD_STALL_DAYS` days (10) |
| business days | Monday to Friday |
| kind | **exact** or **direct**: counted from events; **partial**: some cases can't be seen, for example a step done outside the admin console; **entered**: uses a setting eGov typed in |

There are **65 numbers** and **4 lists** (the fourth, `admin_tasks`, is in an open PR). `GET /sandbox/dashboard/v1/figures` returns the same list. The settings in
brackets are eGov's and can be changed ([sandbox.md, settings](https://github.com/digitnxt/license-certificate/blob/dev-sandbox/docs/services/sandbox/sandbox.md#the-steps)).

## Accounts and instances

| Number | What it means | Counted from | Page | Kind |
|---|---|---|---|---|
| **A06** Live accounts | At least one application in the last `DASHBOARD_DORMANT_DAYS` (30) days, in the counted environment (`DASHBOARD_HEADLINE_ENVIRONMENT`). | the licence system | Overview | exact |
| **A07** Live share | Live accounts, out of all accounts. | the licence system | Overview | partial |
| **A08** Partner instances, reporting or silent | Sending: its regular signal arrives. Silent: it stopped. Screens only: no licence or payment data comes from it, only what people do on its screens. | the signal each instance sends every few minutes | Accounts, Data health, Overview, Your instance | entered |
| **A09** Instances by lifecycle stage | All accounts of the instance, and how many had an application in the last `DASHBOARD_DORMANT_DAYS` (30) days. | everything the accounts' systems and screens send | Data health | exact |
| **A10** Accounts per instance | All accounts seen on the instance. | everything the accounts' systems and screens send | Data health, Overview | exact |
| **A11** Excluded accounts | Accounts eGov chose not to count anywhere, such as the master catalogue account. | eGov's own list | Data health | entered |
| **A12** Accounts without history | Usually they were created before data collection started. | everything the accounts' systems and screens send | Data health | exact |
| **A13** Dormant live accounts | Had applications before, but none in the last `DASHBOARD_DORMANT_DAYS` (30) days. | the licence system | Accounts, Overview, Use after going live, Your instance | exact |

## Environments

| Number | What it means | Counted from | Page | Kind |
|---|---|---|---|---|
| **E01** Accounts by environment | Accounts seen in production, UAT and sandbox. | the licence system | Data health | exact |
| **E02** Time from sandbox or UAT to production (days) | Days from an account's first activity in a sandbox or UAT to its first in production. Only accounts with the same code in both. | the licence system; the admin console | Data health | partial |
| **E03** Set-up and go-live per partner and environment | For each partner and environment: all accounts, those that published a service, and those that got applications. | the licence system; the admin console | Going live, Overview | partial |
| **E04** Set up outside production, not live in production | Published a service in a sandbox or UAT, but no application in production yet. | the licence system; the admin console | Going live, Overview | partial |

## Data arriving

| Number | What it means | Counted from | Page | Kind |
|---|---|---|---|---|
| **H06** Last data received, per instance and data type | When each kind of data last came in from each instance. | everything the accounts' systems and screens send | Data health | exact |

## Set-up and going live

| Number | What it means | Counted from | Page | Kind |
|---|---|---|---|---|
| **O01** Onboarding funnel (accounts by furthest step) | Each account is counted once, at the furthest of the six steps it has reached. Services taken live outside the admin console skip the set-up steps. | the licence system; the admin console | Accounts, Going live, Your instance | partial |
| **O06** Time to go live (business days) | From the account being created to its first published service. If nothing was published in the admin console, to its first application. | the licence system; the admin console | Going live, Your instance | partial |
| **O07** Time to go live with a template, per service (business days) | From adding a template to publishing that service. | the admin console | Going live, Services and templates | direct |
| **O08** Time to onboarding confirmed (business days) | From the account being created to the first activity in its admin console. | the licence system; the admin console | Going live | partial |
| **O09** Time from live to first application (business days) | From the first published service to the first application. | the licence system; the admin console | Going live | partial |
| **O10** Time to first certificate (business days) | From the account being created to its first certificate. | the licence system | Going live | exact |
| **O11** Template configuration time, per service (business days) | From adding a template to setting that service's document checklist. | the admin console | Going live, Services and templates | direct |
| **O12** Go-live checklist completion, per account | Services that started the checklist, and how many of them finished it. | the admin console | Going live | direct |
| **O13** Admin configuration funnel (services per step) | Services that reached each step. Template viewed is different: it counts templates looked at, before a service exists. | the admin console | Accounts, Going live, Services and templates, Your instance | direct |
| **O14** Portfolio time to go live (median, p90, cases) | Half of the accounts are faster than this. Only Monday to Friday are counted, and less than a day means under one business day. "9 in 10" is the time nearly all accounts stay within. | the licence system; the admin console | Going live, Overview, Your instance | partial |
| **O15** Share live within target | Accounts that went live in `DASHBOARD_TARGET_BUSINESS_DAYS` (5) business days or less. eGov sets the target. | the licence system; the admin console | Going live | partial |

## Stuck accounts and issues

| Number | What it means | Counted from | Page | Kind |
|---|---|---|---|---|
| **S01** Stalled accounts | No application yet, and nothing new in the set-up for more than `DASHBOARD_STALL_DAYS` (10) days. Saving a step again counts as something new. | the licence system; the admin console | Accounts, Going live, Overview, Your instance | partial |
| **S02** Stalled share | Stuck accounts, out of the accounts with no application yet. | the licence system; the admin console | Going live | partial |
| **S03** Days stalled, per account | Days since the last set-up step. | the licence system; the admin console | Accounts, Going live, Your instance | partial |
| **S04** Open setup issues, by type | They wait because the account's payment set-up isn't finished, or they are paid but haven't moved on. | the licence system | Going live | partial |
| **S05** Accounts with an open issue | Accounts with at least one of them. | the licence system | Going live | partial |
| **S07** Time to resolve an issue (payment set-up pending) | Business days from the payment set-up problem showing up to it being cleared. | the licence system | Going live | partial |
| **S08** Attention list | Stuck accounts, and instances that stopped sending data. | the licence system; the admin console; the signal each instance sends every few minutes | Overview | partial |

## Data quality

| Number | What it means | Counted from | Page | Kind |
|---|---|---|---|---|
| **T01** Freshness per data type against target | On time means the data came in within eGov's target of `DASHBOARD_FRESHNESS_TARGET_MINUTES` (60) minutes. Nothing new: the regular signal is on time, there was just nothing of this kind to send. Late: the regular signal is late too. | everything the accounts' systems and screens send | Data health | exact |
| **T02** Accounts without telemetry in the period | Accounts we know, with no activity at all in the period. Being created doesn't count as activity. | everything the accounts' systems and screens send | Data health | partial |
| **T03** Events without a valid account | Data that came in without a valid account code. Sign-up steps are left out: an account gets its code only when its sign-up is finished. | everything the accounts' systems and screens send | Data health | direct |
| **T04** Duplicate events | Data that came in more than once. It is counted only once. | everything the accounts' systems and screens send | Data health | exact |

## Use after going live

| Number | What it means | Counted from | Page | Kind |
|---|---|---|---|---|
| **U01** Applications submitted per account, service, day | Applications submitted. | the licence system | Accounts, Overview, Services and templates, Use after going live | direct |
| **U02** Application outcomes | Every application once, by where it stands now: submitted, in progress, approved (its certificate is issued), or another decision such as rejected. | the licence system | Use after going live | direct |
| **U03** Certificates issued per account and service | Certificates issued. | the licence system | Accounts, Overview, Services and templates, Use after going live | exact |
| **U05** Payments completed (count only) | Completed payments, by how people paid. Amounts are not collected. | the licence system | Use after going live | direct |
| **U06** Citizen journey funnel (sessions per step) | Visits that reached each step, not people: one person can visit more than once. | the citizen website | Citizen journey, Services and templates | direct |
| **U07** Form drop-off by step | Visits that finished each section of the form, and how many stopped there without submitting it. Forms have different numbers of sections, so a short form is not a drop-off. | the citizen website | Citizen journey, Services and templates | direct |
| **U08** Sign-in success rate (employees) | Sign-ins that worked, out of all attempts. | the staff app | Use after going live | partial |
| **U09** Payment success rate (citizens) | Payments completed, out of payments started. | the citizen website | Citizen journey | direct |
| **U10** Citizen time to apply (seconds) | From starting an application to submitting the form, in one visit. | the citizen website | Citizen journey | direct |
| **U11** Citizen self-service rate | Applications citizens submitted on their own, out of all submitted online or at the counter. | the citizen website; the staff app | Citizen journey | direct |
| **U12** Verification portal usage (platform) | QR codes read successfully on the public verification page, out of all scans. | the public verification page | Citizen journey | partial |
| **U13** Active employees in the period | Different people who used the staff app in the period. Counted, never named. | the staff app | Accounts, Use after going live | direct |
| **U14** Employee workload actions | Applications they opened, searched for or moved on. | the staff app | Use after going live | direct |
| **U15** Employee engagement depth (events per active employee per week) | Actions of one active staff member in a week, typically. | the staff app | Use after going live | direct |
| **U16** Active account admins in the period | Different people who used the admin console in the period. Counted, never named. | the admin console | Accounts, Use after going live | direct |
| **U17** Active citizens in the period | Different people who used the citizen website in the period. Counted, never named. | the citizen website | Accounts, Use after going live | direct |
| **U18** Days since last activity | Days since anything was last seen from the account. | everything the accounts' systems and screens send | Use after going live | direct |
| **U19** Licences downloaded by citizens in the period | How many licences citizens downloaded, how many times, and by how many citizens. | the citizen website | Citizen journey | direct |
| **U20** Licence checks on the verification portal in the period | Checks on the public verification page: started, QR codes read or not read, and results shown. | the public verification page | Citizen journey, Use after going live | direct |

## Services and templates

| Number | What it means | Counted from | Page | Kind |
|---|---|---|---|---|
| **V01** Services per account (active / inactive) | Services each account added: published or in use, or still being set up. A service and its renewal count as one. There can be more: ones set up outside the admin console are not always seen. | the admin console; the licence system | Accounts, Services and templates | partial |
| **V02** Average service types per account | Counted over accounts with at least one service. | the admin console; the licence system | Services and templates | partial |
| **V03** Catalogue adoption (accounts per template) | How many accounts added each template. | the admin console | Services and templates | partial |
| **V04** Services from a template vs independent | Services added from a ready-made template, and services the account built itself. | the admin console | Services and templates | partial |
| **V05** Template reuse | Accounts that added the same template for more than one service. | the admin console | Services and templates | partial |
| **V07** Configuration changes after go-live | Published again after first going live, which means something in the set-up was changed. | the admin console | Services and templates | partial |
| **V08** Feature set-up rate | Accounts that set up each optional feature, out of all accounts. | the admin console; the staff app; the licence system | Services and templates | partial |
| **V09** Feature use rate | Payments made online, and applications filled in by office staff instead of the citizen. | the licence system; the staff app; the citizen website | Services and templates | partial |
| **V10** Published services per account | Services each account has published. | the admin console | Services and templates | direct |
| **V11** Services by how they were added: template, own in the console, outside the console | From a template, made as the account's own in the admin console, or no set-up seen there: added before its screens were recorded, or through the API or another tool. | the admin console; the licence system | Services and templates | partial |
| **V12** What changed after going live, per service | Set-up steps saved again after the service went live, and how many times. | the admin console | Services and templates | partial |

## Lists

Lists give the rows behind the numbers (`GET /sandbox/dashboard/v1/details/{id}`).

| List | What it holds |
|---|---|
| `accounts` | Accounts with their furthest step |
| `admin_tasks` | What admins did in the console that people also ask the help assistant about, last 92 days. In an open PR (backend 206) |
| `service_steps` | Admin set-up steps reached, per service |
| `services` | Services of each account |

## Help assistant page (In an open PR)

The page (pages PR 220, eGov view only) shows how admins use the help assistant. Its counts come from the assistant module's review calls,
except "Did they get it done?", which also uses the list `admin_tasks`. People are counted, never named. Periods: 7, 30 or 90 days.

| Card | What it counts |
|---|---|
| How much is the assistant used? | questions; different people; different accounts; share answered; questions sent on to the team; thumbs up; thumbs down; questions per day (per week for 90 days) |
| Are the answers good? | grounded and relevant (a separate check by Claude after each answer, out of the answers checked); did not work (asked again, said it was wrong, or wrote to the team within a day); rephrased within 3 minutes; disputed; thumbs-up share; share voted; links opened; left without a sign; how often a person's own check agrees |
| Why the thumbs down | the reasons given |
| How fast are the answers, and what do they cost? | time to the full answer (median and 95 of 100); time to the first word; Claude's working time; time to read the account's settings; cost per answer; cost of answers and of checking in the period |
| Did they get it done? | per task (take a service live, add a staff member, change the theme): questions about it, and how many were followed by that task in the same account within 24 hours |
| Which answers need a look? | open questions it could not answer or that did not help, thumbs-down answers, and answers the check rated low |
| What do people ask about? / What kind of help? / How did the questions end? / Which accounts use it? | questions by area, by kind, by outcome (answered, no answer found, declined with a warning, cut short, no answer in time, daily limit reached, something broke), and by account |
