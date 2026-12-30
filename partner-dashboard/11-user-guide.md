# 11. User guide

**Host:** LnP on DIGIT. This guide is for people who read the partner dashboard; on the sandbox it is the page `/partner-dashboard/` of
the sandbox website (https://try.digit.org/partner-dashboard/). The dashboard only shows; nothing you do here changes LnP.

## Sign in

1. Open the dashboard's address. You are sent to the sign-in page of the realm `partner-dashboard`.
2. Sign in with the user eGov gave you. You need the role `egov-viewer` to see numbers. Without it every page says your login has no
   installations yet.
3. You stay signed in while the page is open. Sign out with the button at the top. A user who is switched off is cut off within about
   5 minutes.

## Find your way

- **Menu.** Overview, Accounts, Data health, then "Summaries across all accounts": Going live, Use after going live, Citizen journey,
  Services and templates. With PR 220: Help assistant, when the help assistant is on.
- **Partner and environment bar** (top of each page): choose all partners or one, and an environment. Set-up and the admins doing it count
  in every environment; applications, staff, citizens and payments count in the chosen one (production by default; on the sandbox, sandbox).
- **Period** on cards that have one: 7 days, 30 days (default), 90 days or all time.
- **How is this counted?** under every card: what the number means and where it comes from. All texts are also in
  [14-every-number.md](14-every-number.md).
- **Words:** *live* = an application in the last 30 days; *stuck* = no application yet and nothing new in set-up for more than 10 days;
  *gone quiet* = had applications, none in the last 30 days; *business days* = Monday to Friday. eGov sets these limits.

## The pages

| Page | It answers | Read it like this | Then |
|---|---|---|---|
| Overview | Who needs help, and how is each partner doing? | "Needs attention" lists stuck accounts and installations not sending; the partner table shows accounts, live, stuck, gone quiet, typical time to go live, data | open an account from the list |
| Accounts | How far has each account come, and where is it stuck? | one row per account with its furthest step and days stuck; filter and search | open the account's page |
| Account page | What has this account done? | its steps with dates, its services, applications and certificates, last activity | open a service |
| Service page | Where is this service in its set-up? | set-up steps reached and when; applications and certificates | |
| Going live | How fast do accounts go live, and which step slows them? | furthest step per account; typical and "9 in 10" times; share within the target; checklist; held-up applications | look at the step with the biggest drop |
| Use after going live | Are live accounts used by offices and citizens? | applications per week, outcomes, certificates, payments by mode, active staff, admins and citizens, quiet accounts | contact accounts that went quiet |
| Citizen journey | Where do citizens drop off? | visits per step, form sections where people stop, time to apply, self-service, payments, downloads and checks | |
| Services and templates | Which templates are picked, and what is changed? | templates per account, own builds, reuse, changes after going live, optional features | |
| Data health (eGov only) | Can the numbers be trusted? | each installation sending or silent; freshness of each kind of data; accounts by environment; data without an account; duplicates | if an installation is silent, tell the team that runs it |
| Your instance | One installation's accounts | the same as Accounts, for one installation | |
| Help assistant (In an open PR, eGov only) | How do admins use the help assistant? | questions, people, accounts, share answered, thumbs up and down; answer quality and speed; whether the admin did the task within 24 hours; questions that need a look | add what is missing to the help |

## When something looks wrong

| You see | It means |
|---|---|
| One card says it could not be read | that number failed this time; the others are fine; it is tried again on the next refresh |
| "as of" a time on a card | the answer is held and refreshed every 15 minutes |
| Every number is 0 | data has not arrived yet, or another environment is chosen |
| Set-up steps empty, applications present | screen events from the LnP apps are not arriving for that installation |
| "Too many requests" | more than 300 requests in a minute; wait a minute |
| "Logins cannot be checked now" | the sign-in service cannot be reached; try again later |
