# 08. Security and privacy

> **Host:** LnP (licences and certificates on DIGIT). **This part:** the citizen chat beside one LnP account. This page
> covers the chat's own service, pages, tokens and database. LnP, Keycloak and the cluster are the host's and are not
> assessed here.

## Data protection and privacy

- **LnP tokens stay server-side.** No tool returns them; they are stored AES-256-GCM encrypted, bound to registration,
  person and token kind; `LpmsLogin` never prints the token.
- **Prepared applications are encrypted** and bound to row and person. After submit only the application id and number
  are kept; with an OTP pending, the payload is kept until the code is accepted or the prepared time runs out.
- **Files and one-time codes never pass through the chat.** They go from the browser to the chat's pages and on to LnP.
  Files are not stored by the chat.
- **Only named fields** of LnP's answers reach Claude. LnP response bodies and tokens are not logged.
- **Logs** hold LnP paths and status codes, Keycloak subject ids, prepared-application ids, application numbers,
  permission names, and claim names (never values) when no mobile number is found.
- **What Claude sees:** the account's services; the person's applications, steps, officers' comments and fee parts; the
  form; the summary (name, mobile, address, answers, statement wording, review link). **Never:** LnP tokens, keys,
  files, OTPs, the ticks, raw LnP answers. What Claude keeps of a conversation is under its provider's terms; the
  permission page carries the account owner's notice.

## Roles and data access

| Who | Can see or do |
|---|---|
| Citizen | Their own applications only (found by their LnP profile); review and OTP pages need the unguessable link and the same login |
| Another citizen | Nothing of someone else's: ids and links answer "not found" |
| Claude (allowed app) | What the tools return for the logged-in person |
| Account owner | Sets connector name, notice, allowed assistants |
| Database operator | Encrypted tokens and payloads, subject ids, application numbers, the chat's own tokens (not encrypted, standard schema) |
| Key holder | Could decrypt stored LnP tokens and payloads and sign chat tokens: keys stay in the cluster's secret store |

## Privacy screening (DPIA)

| Data category | Elements | Purpose | Kept how long | Deleted how |
|---|---|---|---|---|
| Identity | Keycloak subject id, mobile number | Find the person's profile and applications | Subject id with the login rows; mobile read per call, not stored apart from the prepared payload | Daily clean-up |
| Credentials | LnP access and refresh tokens | Call LnP as the person | Until a day after expiry once unused | Clean-up; at once on an LnP 401 |
| Application data | Name, mobile, address, answers, organisation, dates, file ids | Prepare and file the application | Up to the prepared lifetime (60 min) plus a day; emptied at submit | Atomic update at submit; clean-up |
| Documents | PDF, JPG, PNG | Pass to LnP's file store | Only during the upload request | Not stored |
| OTP | code | Pass to LnP | Not stored (only LnP's reference) | n/a |
| Consent records | which app the person allowed | Ask once per app | While a login with that app exists | Clean-up |

**Screening result.** The chat processes personal data only to do what the citizen asks, holds it briefly, encrypts what
is personal, and stores no documents or codes. Not provided in 0.1.3: a way for a person to export or delete what the
chat holds beyond the automatic clean-up; encryption of the chat's own token values. Data stays where the account's
deployment and database run; what Claude processes is outside the deployment.

## Threat model

### Trust boundaries

| Boundary | Between | Crossing |
|---|---|---|
| B1 | Claude's servers and the chat | MCP over HTTPS with the chat's JWT |
| B2 | Citizen's browser and the chat | login, permission, review and OTP pages (HTTPS, session cookie, CSRF tokens) |
| B3 | Chat and the account's Keycloak | OIDC code exchange, refresh, UMA, user info |
| B4 | Chat and LnP gateway | REST with the citizen's LnP token |
| B5 | Chat and its database | JDBC |

### STRIDE per component

| Component | Threat | Protection in the code | How checked |
|---|---|---|---|
| Login server | **S** A look-alike app poses as Claude | Allowed-assistants policy on every return address | `PermissionPageIT.theClaudeAppsOwnReturnAddressWorksAndNoOtherDoes`, `AssistantPolicyTest` |
| Login server | **S** Someone else's browser session is reused | `prompt=login` on every LnP login | `PermissionPageIT.lpmsLoginAlwaysAsksInsteadOfReusingABrowserSession` |
| Login server | **S** A token for another server is replayed | Audience = `/mcp`; other `resource` refused | `TokenLifecycleIT.tokenRequestForAnotherResourceIsRefused` |
| Login server | **E** A copied refresh token is used | Rotation; reuse revokes the login | `TokenLifecycleIT.reusingARotatedRefreshTokenRevokesTheLogin` |
| Login server | **E** Chat login outlives the LnP login | Login gate deletes chat logins, answers 401 | `TrackToolsIT.withoutALiveLpmsLoginTheClientIsToldToConnectAgain` |
| Permission page | **T** Forged Allow | CSRF token; request kept server-side; deny goes to a registered address only | `PermissionPageIT.postingWithoutCsrfTokenIsRefused`, `denyReturnsAccessDeniedToTheRegisteredAddress` |
| MCP endpoint | **S** A web page drives `/mcp` | Host and Origin allow-lists | mcp-security library; chart sets the lists (kind check) |
| MCP endpoint | **D** Flooding LnP through a public address | 60 tool calls a minute per login; 1 MB body | `McpRequestGuardIT` |
| Tools | **I** Reading another person's application | Ownership check against the person's own list | `TrackToolsIT.someoneElsesApplicationIsNeverRead` |
| Tools | **E** A login without the permission uses a tool | Keycloak UMA check; LnP checks every call | `TrackToolsIT.aLoginWithoutTheNeededPermissionIsRefusedBeforeCallingLpms` |
| Tools | **T** Officer text steers the assistant | Marked as information, not instructions | `TrackToolsIT.statusUsesTheOwnershipCheckedCallAndLabelsOfficerComments` |
| Review page | **T** Filed data differs from what was shown | Encrypted payload bound to row and person; submit by prepared id | `ApplyToolsIT.submitsOnceWithExactlyWhatWasShownAndTheCitizenWebsitesShape` |
| Review page | **R** "I never agreed" | Both ticks by the person on the page; no submit tool | `ApplyToolsIT.nothingIsSubmittedWithoutBothAgreements` |
| Review page | **I** Another person opens the link | 24-byte random link plus same login | `ApplyToolsIT.someoneElseCantSubmitAPreparedApplication` |
| Review page | **D** Large or wrong files | 5 MB, PDF/JPG/PNG only, 6 MB request | `ApplyToolsIT.documentsAreUploaded...` |
| Database | **I** A copy leaks | LnP tokens and payloads encrypted; keys apart from the database | `TokenCipherTest` |
| Database | **D** Pool exhausted, tables grow | One connection per lookup; indexes; daily clean-up | `ConnectionPoolIT`, `McpRequestGuardIT.cleanUpRemovesEndedLoginsAndKeepsLiveOnes` |
| Calls to LnP | **D** LnP hangs | 10 s connect, 30 s read | code review |
| Calls to LnP | **R** Unclear if a submit went through | `UNCERTAIN`: no blind retry | code review |

**Open points in our part** are tracked as next stages in [13](13-status-and-roadmap.md#next-stages). No penetration test was done on 0.1.3. Image scan: 0 critical, 0 high
(records, 11 Nov 2026).
