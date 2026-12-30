# 01. Problem and scope

**Host:** LnP in the DIGIT sandbox. This part is the help assistant, a module of the sandbox's `sandbox` service beside the partner dashboard, with
its panel in LnP's admin console and two pages for eGov's team.

## The user and their need

| | |
|---|---|
| **User** | The admin of an LnP account on the sandbox. Anyone can sign up and become the admin of a new account. |
| **Need** | To set up services, forms, fees, workflow steps, documents, boundaries, staff and the theme, and get the account live, without reading manuals or waiting for a reply. |
| **Insight** | Every account is set up differently, so a general FAQ is not enough: the right answer depends on what this account already has, and on the exact words of this console. |

**Need statement:** an account admin needs a short, correct answer about their own account, inside the console, with a link to the right page,
because general help does not know their set-up and waiting for a reply stops the work.

A second user is **eGov's team**, who need to see where admins get stuck and fix the answers themselves, without a developer or a release.

## The broader problem

- **Context.** The sandbox lets anyone try LnP on an account of their own. The admin is usually new to LnP and to DIGIT.
- **Problem.** Without help on the screen, the admin either gets stuck and leaves, or writes to eGov's team. The team answers the same questions
  again and again and does not see, in numbers, where admins get stuck.
- **Impact.** Fewer sign-ups reach a live account, and the team's time goes into repeated answers.

## The goal

An admin gets a right answer about their own account in the console, in seconds, and eGov's team can see and improve those answers week by week.
The sandbox and its partner dashboard keep working whatever happens to the assistant.

## Scope

**Must**

| Item | Status |
|---|---|
| **Help** in the console's top bar, with **Ask the assistant** and **Reach out to us** | In an open PR |
| Answers from the admin's own account (live, with the admin's login) and the written knowledge base | In an open PR |
| Only reads; never changes LnP | In an open PR |
| Personal details kept from the AI model | In an open PR |
| Off by default; its faults never stop the dashboard or the console | In an open PR |
| Daily limit per account; questions per minute per admin | In an open PR |

**Should**

| Item | Status |
|---|---|
| **Open** buttons to the page the answer names, from the admin's live menu | In an open PR |
| **Send to the team** when it cannot answer; **Reach out to us** directly (mail) | In an open PR |
| **Useful** / **Not useful** under each answer, with a reason | In an open PR |
| Dashboard page **Help assistant** for eGov's team: use, outcomes, quality, speed, cost estimate | In an open PR |
| Page **Assistant content**: eGov's team reads and changes the answers, used from the next question, history kept | In an open PR |
| Conflict check: the model points out entries that disagree; a person decides | In an open PR |

**Could**

| Item | Status |
|---|---|
| Panel words in six languages | In an open PR (not checked by native readers) |
| A weekly mail of unanswered questions | In an open PR (not tried on a real mail server) |
| Grading of answers by a second model call, and a hand check | In an open PR (off by default) |
| Matching questions with what the account did next (going live, staff, theme) | In an open PR (not checked on real data) |
| A tool that drafts knowledge-base changes after a product release | In an open PR |

**Won't (in this version)**

| Item | Why | Status |
|---|---|---|
| Changing anything in LnP for the admin | safe to open to every sign-up | Not built, by choice |
| Staff and citizens as users of the sandbox assistant | admins come first on the sandbox; variant B already covers three roles | Planned (from variant B) |
| Posting to a community forum | only mail exists today | Planned |
| Changing the behaviour rules (tone, refusals) on the page | needs a developer's care | Not built, by choice |
