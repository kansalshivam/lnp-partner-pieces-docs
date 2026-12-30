# 02. Requirements

> **Host:** LnP (licences and certificates on DIGIT). **This part:** the citizen chat beside one LnP account. These are
> the chat's own requirements; LnP's are LnP's. Written from the 0.1.3 code. Tests named below are in `src/test/java`.

## User stories

**US-01 Connect with the account's own login.** As a citizen, I want to log in with my mobile number and OTP on the
account's usual login, so that the chat acts only as me. *Built and tested.*
- Given a new connection, when Claude starts the login, then the account's Keycloak login opens with `prompt=login`.
- Given a browser already logged in to the account as someone else, when the login starts, then the login page is still shown.

**US-02 Allow an app knowingly.** As a citizen, I want to see who asks for access and to what, so that I can say no.
*Built and tested.*
- Given an app I have not allowed, when I log in, then a page shows the app's name, where answers go, the account and the owner's notice.
- Given I press Don't allow, then the app gets `access_denied` at its registered address only.
- Given I press Allow, then I am not asked again for that app while I have a login with it.

**US-03 Only allowed assistants.** As an account owner, I want to choose whether AI assistants may be used and which,
so that the account follows its own policy. *Built and tested.*
- Given assistants are off, when an assistant's app tries to log in or refresh, then it is refused.
- Given an allowed list, when an app's return address is not on it, then it is refused; a look-alike address is refused.

**US-04 Find the right service.** As a citizen, I want to describe my need and hear which services fit and why, so that
I apply for the right one. *Built and tested.*
- Given a logged-in citizen, when Claude calls `list_services`, then each service comes with eligibility text, who can
  apply, documents, validity, renewal settings and whether submit asks for an OTP.

**US-05 Apply in my own words.** As a citizen, I want to be asked a few plain questions and have my answers checked, so
that the application is right first time. *Built and tested.*
- Given a service, when Claude calls `get_application_form`, then it gets the questions with their rules, categories,
  areas and organisation types, or the reason the service cannot be applied for in chat.
- Given answers, when `check_application_answers` runs, then each problem is named by field, dates and formats included.

**US-06 Submit myself, on a page.** As a citizen, I want to check the whole application, upload documents, tick the
declaration and consent and submit on a page, so that filing stays my own act. *Built and tested.*
- Given a prepared application, when I open the review link, then I see the application, each document, both statements and Submit.
- Given a required document is missing, then Submit stays disabled.
- Given I press Submit twice, then one application is filed.
- Given the service asks for an OTP, then the OTP page follows in the same tab, with "send a new code".
- Given I changed an answer and the application was prepared again, then only the newest link can file.

**US-07 Track my applications.** As a citizen, I want my applications, their step and what I need to do, so that I
know where I stand. *Built and tested.*
- Given my login, when Claude lists or opens applications, then only mine are shown; another person's id answers "not found".
- Given a fee is due, then the total and its parts come from LnP's calculator, with the link to pay on the citizen website.
- Given an officer's comment, then it is marked as information, not instructions.

**US-08 Answer a send-back.** As a citizen, I want to answer an officer who sent my application back, so that it moves
again. *Built and tested.*
- Given an application waiting for me, when Claude prepares the reply, then I get the officer's comment and an upload link.
- Given I have not agreed, when Claude tries to send, then nothing is sent.

**US-09 First-time profile.** As a new citizen, I want my LnP profile made once, with my name as I confirm it, so that
I can apply. *Built and tested.*
- Given a profile already exists for my mobile number, then none is created.

**US-10 Reconnect when my login ends.** As a citizen, I want a clear "connect again" when my LnP login ends, so that I
am not stuck with "log in again" answers. *Built and tested.*
- Given the LnP login has ended or LnP refuses the token, when Claude calls, then it gets 401 and the chat's login for me ends.

## Non-functional requirements

Only targets that the code sets or tests measured. Elsewhere: "no target set".

### Performance efficiency
| ID | Requirement | Target | How measured |
|---|---|---|---|
| NFR-P1 | LnP and Keycloak calls made by the chat's own client never hang a request | 10 s connect, 30 s read (code) | `LpmsConfig.requestFactory` |
| NFR-P2 | Tool time under load | no target set; measured p50 1.3 s, p95 2.3 s at 400 simulated citizens (0.1.1, laptop, stand-in LnP at 100 ms a call) | `stress-test/load.py` |
| NFR-P3 | Lookups do not scan whole tables | an index on every lookup (code) | migration V6; load test |

### Reliability
| ID | Requirement | Target | How measured |
|---|---|---|---|
| NFR-R1 | No errors under concurrent use | 0 errors up to 400 simulated citizens (measured, 0.1.1) | load test |
| NFR-R2 | A submit is filed once | one atomic claim per prepared application (code) | `ApplyToolsIT.submitsOnceWithExactlyWhatWasShownAndTheCitizenWebsitesShape` |
| NFR-R3 | Parallel tool calls do not log a person out at token renewal | one renewal at a time per person (code) | `LpmsSessionTest.onePersonsLoginIsRenewedOneCallAtATime` |
| NFR-R4 | Database pool not exhausted by parallel lookups | one connection per token or consent lookup (code) | `ConnectionPoolIT` |
| NFR-R5 | Logins survive a restart | keys from files, tokens in the database | kind check "same signing key after a restart" |
| NFR-R6 | Starts when the account's realm is missing | not met in 0.1.3 | known issue, [13](13-status-and-roadmap.md#known-issues) |

### Security
| ID | Requirement | Target | How measured |
|---|---|---|---|
| NFR-S1 | LnP tokens never reach the assistant; encrypted at rest | AES-256-GCM, bound to row and person (code) | `TokenCipherTest` (4), `TrackToolsIT` |
| NFR-S2 | Tokens valid for this service only | audience = own `/mcp`; any other `resource` refused | `TokenLifecycleIT.tokenRequestForAnotherResourceIsRefused` |
| NFR-S3 | A copied refresh token is useless | rotation; reuse revokes the login | `TokenLifecycleIT.reusingARotatedRefreshTokenRevokesTheLogin` |
| NFR-S4 | Limits on a public address | 60 tool calls a minute per login (default), 1 MB MCP body, 5 MB file, 6 MB upload request | `McpRequestGuardIT.oneLoginsToolCallsAreLimitedPerMinute` |
| NFR-S5 | Files and OTPs never pass through the chat | only through the chat's own pages (code) | `ApplyToolsIT.documentsAreUploadedAndTheOtpEnteredOnTheAgentsPagesNotInTheChat` |

### Usability
| ID | Requirement | Target | How measured |
|---|---|---|---|
| NFR-U1 | Plain questions, one or two per message | instruction to the assistant (code) | real Claude runs (records) |
| NFR-U2 | Steps and states named as on the citizen website | same localisation keys (code) | `TrackToolsIT.namesTheCurrentStepAsTheCitizenWebsiteDoes` |
| NFR-U3 | Accessibility of the pages | no target set | not tested |

### Maintainability
| ID | Requirement | Target | How measured |
|---|---|---|---|
| NFR-M1 | Account-specific values are settings | no account logic in code | review of `application.properties` and chart values |
| NFR-M2 | Tests run without any real eGov system | not met in 0.1.3 | known issue |

### Portability
| ID | Requirement | Target | How measured |
|---|---|---|---|
| NFR-PO1 | Non-root container on amd64 and arm64 | uid 10001 | kind check "runs as non-root user 10001" |
| NFR-PO2 | Helm chart in DIGIT's `common` chart form | install 10 of 10 checks | `deploy/test/run_k8s_test.py` |

### Compatibility
| ID | Requirement | Target | How measured |
|---|---|---|---|
| NFR-C1 | Standard MCP and OAuth so the Claude app connects | stateless Streamable HTTP; dynamic registration and Client ID Metadata Documents; PKCE | `PermissionPageIT.theClaudeAppsOwnReturnAddressWorksAndNoOtherDoes`; connected from claude.ai on the test environment (records) |
| NFR-C2 | Calls LnP like its citizen website | same paths, headers and body shape | `TrackToolsIT.listsOwnApplicationsWithTheCitizenAppsCalls`, `ApplyToolsIT.submitsOnce...` |
| NFR-C3 | Several replicas | not met: login and page state in pod memory | keep 1 replica |

## Traceability

| Story | Code | Tests |
|---|---|---|
| US-01 | `SecurityConfig.alwaysAskToLogIn`, Spring OAuth2 client | `PermissionPageIT.lpmsLoginAlwaysAsksInsteadOfReusingABrowserSession` |
| US-02 | `PermissionGate`, `PermissionPage` | `PermissionPageIT.newClientIsStoppedAtThePermissionPageShowingWhoAsks`, `denyReturnsAccessDeniedToTheRegisteredAddress`, `allowResumesTheRequestAndIsNotAskedAgain`, `postingWithoutCsrfTokenIsRefused` |
| US-03 | `AssistantPolicy`, `PublicClientPolicyRegisteredClientRepository` | `AssistantPolicyTest` (3), `PermissionPageIT.theClaudeAppsOwnReturnAddressWorksAndNoOtherDoes`, `TokenLifecycleIT.unknownPublicClientCannotRefresh` |
| US-04 | `TrackTools.listServices` | `TrackToolsIT.listsServicesWithWhatTheyNeed` |
| US-05 | `ApplyTools.getApplicationForm`, `checkApplicationAnswers`, `ServiceForm`, `AnswerChecker` | `ApplyToolsIT.readsTheFormWithLabelsRulesAndCategories`, `checksAnswersFieldByFieldLikeLpms`, `saysSoWhenLpmsHasNoForm`, `offersTheAccountsAreasAndSendsTheChosenOneLikeTheWebsite`; `AnswerCheckerTest` (2) |
| US-06 | `ApplyTools.prepareApplication`, `submitFromPage`, `ApplyPages`, `PreparedApplications` | `ApplyToolsIT.preparesASummaryWithTheOfficialStatementsAndSubmitsNothing`, `submitsOnce...`, `nothingIsSubmittedWithoutBothAgreements`, `someoneElseCantSubmitAPreparedApplication`, `preparingAgainReplacesTheEarlierReviewLink`, `anExpiredApplicationSaysSoOnTheUploadPageAndSendsNoFile`, `documentsAreUploaded...`, `mentionsAnOpenApplicationForTheSameServiceSoADuplicateIsNoticed`, `passesOnLpmsReasonWhenItRefuses`, `withoutATranslationUsesTheWebsitesOwnWording` |
| US-07 | `TrackTools.listMyApplications`, `getApplicationStatus` | `TrackToolsIT.listsOwnApplicationsWithTheCitizenAppsCalls`, `statusUsesTheOwnershipCheckedCallAndLabelsOfficerComments`, `saysWhenItsThePersonsTurnAndLinksToTheApplicationOnTheWebsite`, `someoneElsesApplicationIsNeverRead`; `StatusAnswersTest` (4), `RenewalFieldsTest` (3) |
| US-08 | `ApplyTools.prepareResubmission`, `resubmitApplication` | `ApplyToolsIT.aSentBackApplicationIsAnsweredInTheChatWithTheFileOnTheUploadPage`, `aSentBackRenewalIsAnsweredUnderItsOwnWorkflowAndAsksForItsOwnDocuments`, `onlyAnApplicationWaitingForThePersonCanBeResubmitted` |
| US-09 | `ApplyTools.createMyProfile` | `ApplyToolsIT.aNewCitizenGetsAProfileInTheChatAndNeverASecondOne` |
| US-10 | `LpmsLoginGate`, `LpmsClient.failure` | `TrackToolsIT.withoutALiveLpmsLoginTheClientIsToldToConnectAgain`, `whenLpmsRefusesTheTokenTheNextRequestAsksToConnectAgain` |
| Permissions (all tools) | `LpmsPermissions` | `TrackToolsIT.asksKeycloakForThePersonsPermissionsLikeTheEmployeeApp`, `aLoginWithoutTheNeededPermissionIsRefusedBeforeCallingLpms`, `understandsPerServicePermissionNamesOfNewerAccounts` |
