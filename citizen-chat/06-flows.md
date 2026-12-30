# 06. Flows

> **Host:** LnP (licences and certificates on DIGIT). **This part:** the citizen chat beside one LnP account. Each flow
> shows the chat between Claude, the account's Keycloak and LnP. Paths are relative to the chat's public address.

## 1. Connect and log in

**Services it touches.** Claude, the chat's login server, the account's Keycloak realm (`citizen` client), the chat's database.

1. Claude calls `POST /mcp` with no token; the chat answers 401 with `resource_metadata`.
2. Claude reads the protected-resource and login-server metadata.
3. Claude registers (Client ID Metadata Document or dynamic registration). The allowed-assistants policy checks its return addresses.
4. The citizen's browser opens `/oauth2/authorize` (PKCE, `resource` = `/mcp`). The chat sends it to Keycloak with `prompt=login`.
5. The citizen logs in with mobile number and OTP. Keycloak returns to `/login/oauth2/code/...`; the chat stores the LnP tokens encrypted.
6. For an app not yet approved, the permission page shows who asks and the owner's notice. Allow.
7. Claude receives a code at its registered address and exchanges it for the chat's JWT (10 minutes, audience `/mcp`) and a rotating refresh token (12 hours).

```mermaid
sequenceDiagram
  actor C as Citizen
  participant CL as Claude
  participant AG as Citizen chat
  participant KC as Account's Keycloak
  CL->>AG: POST /mcp (no token)
  AG-->>CL: 401 + resource_metadata
  CL->>AG: GET metadata, register app
  C->>AG: GET /oauth2/authorize (PKCE)
  AG->>C: redirect to Keycloak, prompt=login
  C->>KC: mobile number, OTP
  KC-->>AG: return with code
  AG->>KC: exchange code, store LnP tokens encrypted
  AG->>C: /permission
  C->>AG: Allow
  AG-->>CL: code at Claude's return address
  CL->>AG: POST /oauth2/token
  AG-->>CL: chat JWT + rotating refresh token
```

**Where the code is.** `SecurityConfig`, `AuthorizationServerConfig`, `AssistantPolicy`,
`PublicClientPolicyRegisteredClientRepository`, `ResourceIndicators`, `PermissionGate`, `PermissionPage`,
`EncryptedAuthorizedClientService`.

## 2. Apply (nothing submitted from the chat)

**Services it touches.** LnP license (service types, categories, certificates), schema registry, boundary, registry,
individuals, localization, filestore; the chat's database.

1. The citizen describes the need; Claude calls `list_services` and suggests services with reasons.
2. `get_application_form` reads the service, its form, categories, areas and organisation types.
3. Claude asks one or two plain questions at a time and turns the answers into the form's values.
4. `check_application_answers` checks them against the form's schema; Claude fixes what is named.
5. `prepare_application` checks again, finds the citizen's profile, reads the declaration and consent wording, stores
   the payload encrypted, replaces earlier unsubmitted versions, and returns a summary and the review link (about 60 minutes).
6. On the review page the citizen checks the application and uploads each document (to LnP's file store).
7. The citizen ticks the declaration and consent and presses Submit. An organisation is found or registered in LnP's
   registry, then the application is filed.
8. If LnP asks for an OTP, the same tab shows the OTP page; the code goes to LnP. The page shows the application number.

```mermaid
sequenceDiagram
  actor C as Citizen
  participant CL as Claude
  participant AG as Citizen chat
  participant L as LnP (gateway)
  CL->>AG: list_services, get_application_form
  AG->>L: service type, form, categories, areas, organisation types
  CL->>AG: check_application_answers
  CL->>AG: prepare_application
  AG->>L: profile by mobile, wording, own open applications
  AG-->>CL: summary + reviewLink
  C->>AG: GET /apply/documents/{link}
  C->>AG: upload document
  AG->>L: POST /filestore/v3/files/upload
  C->>AG: ticks + Submit
  AG->>L: POST /license/certificate-types/{code}/certificates
  opt OTP on submit
    L-->>AG: PENDING_VERIFICATION + reference
    C->>AG: code on /apply/confirm/{link}
    AG->>L: POST /license/certificates/{id}/_verify
  end
  AG-->>C: application number
```

**Where the code is.** `ApplyTools`, `ServiceForm`, `AnswerChecker`, `PreparedApplications`, `ApplyPages`, `LpmsClient`.

## 3. Track and fee

**Services it touches.** Keycloak (UMA), LnP individuals, license, workflow, localization, calculator.

1. `list_my_applications` finds the profile by mobile number and lists the person's applications per service.
2. `get_application_status` checks the application is the person's own, reads it and its workflow history, and names
   steps as the citizen website does.
3. At `PENDING_PAYMENT` it asks LnP's calculator for the fee, reads the fee rules, and explains each part.
4. `needsYou` says what the person must do (pay, answer a send-back, download) with the website link.

```mermaid
sequenceDiagram
  participant CL as Claude
  participant AG as Citizen chat
  participant KC as Keycloak
  participant L as LnP
  CL->>AG: get_application_status
  AG->>KC: UMA permissions (cached 2 min)
  AG->>L: profile, own applications (ownership)
  AG->>L: application, workflow history, step names
  opt PENDING_PAYMENT
    AG->>L: calculator estimate, fee rules, fee names
  end
  AG-->>CL: status, step, history, needsYou, feeDue, websiteLink
```

**Where the code is.** `TrackTools`, `LpmsPermissions`.

## 4. Answer an officer's send-back

**Services it touches.** LnP individuals, license, workflow, filestore.

1. `prepare_resubmission` checks the application is the person's own and waiting at `PENDING_RESUBMISSION`, and returns
   the officer's comment, the documents that can be replaced and an upload link.
2. The citizen uploads a corrected file on the link, if needed.
3. Claude shows what will be sent; after the person agrees, `resubmit_application` sends action `RESUBMIT` under the
   application's own workflow (renewals under `{code}_RENEWAL`).

```mermaid
sequenceDiagram
  actor C as Citizen
  participant CL as Claude
  participant AG as Citizen chat
  participant L as LnP
  CL->>AG: prepare_resubmission
  AG->>L: ownership, application, workflow state
  AG-->>CL: comment, documents, uploadLink, preparedId
  C->>AG: upload corrected file
  CL->>AG: resubmit_application(personAgreed=true)
  AG->>L: POST .../certificates/{id} action RESUBMIT
```

**Where the code is.** `ApplyTools.prepareResubmission`, `resubmitApplication`, `ApplyPages.upload`.

## 5. LnP login ended

**Services it touches.** Keycloak, the chat's database.

1. Claude calls `/mcp` with a valid chat token.
2. The chat tries to renew the LnP login; Keycloak refuses (or LnP answers 401 on a call).
3. The chat deletes the person's chat logins and answers 401 `invalid_token`; the Claude app shows Connect.

```mermaid
sequenceDiagram
  participant CL as Claude
  participant AG as Citizen chat
  participant KC as Keycloak
  CL->>AG: POST /mcp
  AG->>KC: renew LnP login
  KC-->>AG: refused
  AG-->>CL: 401 invalid_token
```

**Where the code is.** `LpmsLoginGate`, `LpmsSession.connected`, `LpmsClient.failure`.

A reused, already rotated refresh token revokes the whole login in the same way
(`RefreshTokenReuseDetectingAuthorizationService`).

## The pages a citizen sees

| Page | Address | Shows |
|---|---|---|
| Permission | `/permission` | "Allow Claude?", what it may do, the account, where answers go, the owner's notice; Allow, Don't allow |
| Review and documents | `/apply/documents/{link}` | The application as prepared; each document with Upload or Replace; declaration and consent; Submit (off until required documents are in) |
| OTP | `/apply/confirm/{link}` | Code field, Confirm, Send a new code |
| Logged in | `/` | "You can close this window and go back to the app" |

Plain error pages: 400 (app not allowed), other 4xx (old or wrong link), 5xx.
