# 01. Problem and scope

> **Host:** LnP (licences and certificates on DIGIT). **This part:** the citizen chat, a separate service beside one LnP
> account that gives its citizens a second way in, through the Claude app. The account's citizen website stays the main
> way in and keeps everything the chat does not do.

## The user and their need

| | |
|---|---|
| **User** | A citizen of one LnP account (a shop owner, a trader, a driver) who needs a licence or permit, or wants to know where an application stands |
| **Need** | To find the right service, answer what it asks, file it, and follow it, without learning the form's terms |
| **Insight** | People describe what they do ("bread and cold drinks near the station"), not the form's categories and codes. Many already use an AI assistant. What they must keep is the final say over a legal declaration, their files and their one-time codes |
| **Need statement** | A citizen needs to apply for and track a licence in their own words, from the assistant they already use, while filing stays their own act on the account's terms |

## The broader problem

- **Context.** LnP gives every account a citizen website with forms built from each service's configuration: categories,
  area levels, organisation types, documents, validity, declarations, OTP.
- **Problem.** The form is written in the account's terms. A citizen who does not know which service fits, or what a
  category means, either stops or asks at a counter. Status pages name workflow steps that a citizen may not read as
  "you need to pay" or "an officer sent it back".
- **Impact.** Fewer complete applications, more counter visits and calls, and slower answers to officers' send-backs.

## The goal

Give each LnP account an optional chat entry point where the assistant does the asking and the explaining, LnP keeps
every rule, check and decision, and the citizen keeps the final act: submitting on a page of the account's chat service,
never by a "yes" in a chat.

## Scope

### Must
| Item | State |
|---|---|
| Login on the account's own LnP login (mobile number, OTP), always asked | Built and tested |
| Permission page before an app gets access, with the account owner's notice | Built and tested |
| Account owner's switch for AI assistants and the list of allowed ones | Built and tested |
| The account's services and what each needs | Built and tested |
| The person's own applications, status, current step, officers' comments | Built and tested |
| Form questions from LnP, answers checked against LnP's schema | Built and tested |
| Prepared application and review page: documents, declaration and consent, Submit, OTP | Built and tested |
| Nothing submitted from the chat | Built and tested |
| LnP tokens never reach the assistant; stored logins and prepared applications encrypted | Built and tested |

### Should
| Item | State |
|---|---|
| Fee and its parts once a fee is due, with how each part is worked out | Built and tested |
| Answer an officer's send-back in the chat, after the person agrees | Built and tested |
| First-time LnP profile, only after the person confirms their name | Built and tested |
| Organisation applicants, areas, categories, applicant-chosen validity dates | Built and tested (areas, categories); built, no automated test (organisation, dates) |
| Warning about an open application for the same service | Built and tested |
| Renewal window on a licence | Built and tested |
| Limit on tool calls per login; daily clean-up | Built and tested |

### Could
| Item | State |
|---|---|
| One setup for many accounts, or one listing in Claude's directory | Planned (not built) |
| Mark applications as coming from the chat (a "chat" channel) | Planned (setting exists, kept at `web`) |
| Usage figures for eGov | Planned (not built) |
| Other assistants than Claude | Built not tested (the allowed list accepts any assistant by its return address) |

### Won't
| Item | Why |
|---|---|
| Payments, certificate downloads, withdrawals | Done on the citizen website; the chat links there |
| Renewing a licence | Done on the citizen website; the chat shows the window |
| Applying on someone else's behalf | Out of scope |
| Fees before applying | Prices next to categories invite choosing the cheaper one |
| Deciding eligibility | Officers decide |
| Any change to LnP's code, screens or data model | The chat is a part beside LnP |
