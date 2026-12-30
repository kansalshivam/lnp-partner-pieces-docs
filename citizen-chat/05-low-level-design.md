# 05. Low-level design

> **Host:** LnP (licences and certificates on DIGIT). **This part:** the citizen chat service (`lpms-agent` 0.1.3), one
> release beside one LnP account. Package root `org.egov.lpmsagent`.

## Overview

Five packages. `config` wires two security chains and the beans. `auth` is the chat's own login server and the guards
in front of `/mcp`. `lpms` talks to LnP and Keycloak as the citizen. `tools` holds the 9 MCP tools. `apply` holds the
form, the answer check, the prepared-application store and the review and OTP pages.

**The path of one tool call.**
1. `POST /mcp` enters security chain 1 (`SecurityConfig.mcpResourceChain`).
2. mcp-security checks `Host` and `Origin` against the allow-lists.
3. The bearer token is decoded locally with the chat's signing key; the audience must be the chat's `/mcp`.
4. `LpmsLoginGate`: is the citizen's LnP login still usable (renewed if expired)? If not, 401 and the chat's logins for
   that person are deleted.
5. `McpRequestGuard`: known JSON-RPC method, under the minute's limit, body at most 1 MB.
6. The MCP library (stateless) calls the tool method.
7. The tool: `LpmsSession.current()`, `LpmsPermissions.check`, LnP calls through `LpmsClient`, then a Java record with
   named fields only, returned as JSON.

## Module: `config`

**Responsibility.** Security chains, the login server's beans, the LnP client beans. **Depends on** Spring Security,
Spring Authorization Server, mcp-security, Spring OAuth2 client.

| Class | Key methods | Job |
|---|---|---|
| `SecurityConfig` | `mcpResourceChain`, `authorizationServerAndLoginChain`, `alwaysAskToLogIn`, `resumeAfterLoginCache` | Chain 1: `/mcp` and protected-resource metadata, own tokens only, Host/Origin lists, login gate, request guard. Chain 2: login server (metadata lists auth method `none`, dynamic registration on, Client ID Metadata Documents on, refresh for public apps), permission gate, LnP login with `prompt=login`, remembers only authorize, review and OTP pages across login |
| `AuthorizationServerConfig` | `registeredClientRepository`, `assistantPolicy`, `authorizationService`, `tokenGenerator`, `authorizedClientService`, `jwkSource`, `jwtDecoder` | Issuer; app store (Client ID Metadata Documents first, then stored apps) wrapped by the public-app policy; parses the allowed-assistants setting; reuse-detecting login store; JWT plus refresh generator; encrypted LnP-token store; signing key |
| `LpmsConfig` | `lpmsSession`, `lpmsClient`, `lpmsPermissions`, `trackTools`, `applyTools`, `preparedApplications`, `requestFactory` | LnP and Keycloak clients with 10 s connect and 30 s read time-outs; reads the realm's user-info address at start |
| `SigningKeys` | `load` | RSA 2048 signing key from a JWK file; makes one if the file is missing |

## Module: `auth`

**Responsibility.** The chat's login server rules and the guards on `/mcp`. **Depends on** `lpms.LpmsSession`, the database.

| Class | Key methods | Job |
|---|---|---|
| `AssistantPolicy` | `allows`, `assistantFor` | On/off, then each allowed assistant by its return addresses (exact, prefix, or `http://localhost` for local apps on any port). Every return address of an app must match |
| `PublicClientPolicyRegisteredClientRepository` | `findById`, `findByClientId` | Applies the allowed-assistants policy to the apps assistants register (returns nothing if not allowed); sets JWT access tokens, lifetimes, refresh rotation |
| `PublicClientRefreshAuthentication` | `Converter.convert`, `Provider.authenticate` | Lets public apps use the refresh grant |
| `PublicClientRefreshTokenGenerator` | `generate` | Refresh tokens for public apps (96 random bytes) |
| `RefreshTokenReuseDetectingAuthorizationService` | `save`, `findByToken`, `remove` | Keeps SHA-256 hashes of rotated refresh tokens; a reused one revokes the whole login; one transaction per call |
| `SingleConnectionConsentService` | `save`, `findById`, `remove` | Approvals, one transaction per call |
| `ResourceIndicators` | `authorizationRequestValidator`, `tokenEndpointFilter`, `normalize` | Any `resource` other than the chat's `/mcp` is refused with `invalid_target` |
| `AgentTokenCustomizer` | `customize` | Access-token claims: `aud` = `/mcp`, `client_id`, `lpms_account` |
| `PermissionGate` | `doFilterInternal`, `hasApproved`, `isRegisteredRedirect` | Pauses `/oauth2/authorize` for an app the person has not approved; keeps the request server-side |
| `PermissionPage` | `show`, `decide` | The page; Allow stores approval `lpms:applications` and resumes; Don't allow sends `access_denied` to a registered address only |
| `LpmsLoginGate` | `doFilterInternal` | On an MCP POST with a dead LnP login: delete the person's chat logins, answer 401 `invalid_token` |
| `McpRequestGuard` | `doFilterInternal`, `overLimit` | Unknown methods get JSON-RPC -32601; tool calls per login per minute (in memory); body over 1 MB gets 413 |
| `EncryptedAuthorizedClientService` | `load/save/removeAuthorizedClient` | Citizen's LnP tokens in `oauth2_authorized_client`, AES-256-GCM, bound to registration and person |
| `TokenCipher` | `fromKeyFile`, `encrypt`, `decrypt` | AES-256-GCM, random 96-bit IV, associated data; key from a Base64 file (made if missing) |
| `DiscoveryAlias` | `doFilterInternal` | Also answers login-server metadata at `<path>/.well-known/openid-configuration` |
| `Housekeeping` | `daily`, `run` | Daily clean-up (cron setting, account time zone) |
| `HomePage` | `home` | `/`: "You're logged in, go back to the app" |

## Module: `lpms`

**Responsibility.** Calls to LnP and Keycloak as the citizen. **Depends on** the account's Keycloak and LnP gateway.

| Class | Key methods | Job |
|---|---|---|
| `LpmsClient` | `get`, `post`, `upload`, `failure`, `rejected` | Headers `Authorization`, `X-Tenant-ID`, `X-User-ID`; query values fully encoded (a `+` in a mobile number stays `%2B`); errors to `LpmsException`; an LnP 401 forgets the stored login |
| `LpmsSession` | `current`, `forPerson`, `connected` | Loads and renews the citizen's LnP login (one renewal at a time per person, 4096 lock shards); mobile number from the token or user info |
| `LpmsPermissions` | `check`, `allows`, `permissions` | Keycloak UMA request (`response_mode=permissions`, audience setting), cached per person and token for 2 minutes; `{service}` and `a|b` in the needed names |
| `LpmsLogin` | | Token, subject, mobile; `toString` hides the token |
| `LpmsException` | `kind` | `NOT_CONNECTED`, `NOT_ALLOWED`, `NOT_FOUND`, `UNAVAILABLE`, `REJECTED`, `UNCERTAIN` |

## Module: `tools`

**Responsibility.** The 9 MCP tools. Contract: [09b-mcp-tools.md](09b-mcp-tools.md).

| Class | Tools | Notes |
|---|---|---|
| `TrackTools` | `list_services`, `list_my_applications`, `get_application_status` | Ownership check over up to 20 pages of 50 for status; fee only at `PENDING_PAYMENT`; renewals under `{code}_RENEWAL`; `needsYou` per state |
| `ApplyTools` | `get_application_form`, `check_application_answers`, `prepare_application`, `create_my_profile`, `prepare_resubmission`, `resubmit_application`; `submitFromPage` (not a tool) | Organisation found or registered only at submit; declaration and consent wording from LnP's translations or the website's own |

## Module: `apply`

**Responsibility.** The form, the check, the store and the pages.

| Class | Key methods | Job |
|---|---|---|
| `ServiceForm` | `from`, `questions` | Reads `/schema/{code}/FORM/config?channel=web`: schema, schema id, labels, plain questions |
| `AnswerChecker` | `check` | JSON Schema 2020-12 with formats on; at most 20 problems, by field |
| `PreparedApplications` | `save`, `replaceEarlier`, `claim`, `release`, `submitted`, `awaitingOtp`, `otpConfirmed`, `byLink`, `state` | Encrypted payloads; atomic claim; newest version replaces earlier unsubmitted ones; personal data dropped after submit |
| `ApplyPages` | `documents`, `upload`, `submit`, `confirm`, `verify`, `resend` | Review page, uploads (PDF, JPG, PNG, 5 MB), Submit with both ticks, OTP (4 to 8 digits), new code |

## Error handling

| Scenario | Code or status | Recovery |
|---|---|---|
| No stored LnP login, renewal refused, or LnP answered 401 | `NOT_CONNECTED`; on `/mcp` HTTP 401 `invalid_token` | The Claude app shows Connect; the person logs in again |
| Keycloak says a needed permission is missing; LnP 403; login without a mobile number | `NOT_ALLOWED` | None in the chat; the account's roles decide |
| LnP 404; application not among the person's own; no profile yet | `NOT_FOUND` | The message says what to do (list applications, create the profile) |
| LnP refused with 400, 409 or 422; the chat's own checks (address, category, area, organisation, dates, documents, answers) | `REJECTED` with LnP's message (first 600 characters) or the check's reason | Fix the answer and prepare again; a refused submit releases its claim |
| LnP unreachable or another error status | `UNAVAILABLE` | Try again later |
| A POST got no answer | `UNCERTAIN` | Check applications before trying again; a new-application submit stays claimed |
| Over the minute's limit | tool result `isError`, "wait a minute" | Wait; nothing reached LnP |
| Unknown JSON-RPC method | JSON-RPC -32601 | none needed |
| Body over 1 MB | HTTP 413 | none |
| Review or OTP link not the person's | HTTP 404 page | Ask the assistant again for a fresh link |
| Prepared application expired or replaced | page message; tool `REJECTED` | Prepare again |
| App not allowed for the account | HTTP 400 page "This app can't connect" | Account owner's setting |
| Clean-up fails | log warning | Runs again the next day |

LnP response bodies and tokens are never logged or passed on. Officers' comments are returned with a note that they
are information, not instructions. Times are UTC; the server instructions tell Claude to use the account's time zone.

## Database schema

PostgreSQL, Flyway, created by the service at start.

| Table | One row holds | Encrypted | Removed |
|---|---|---|---|
| `oauth2_registered_client` | An app registered by dynamic registration: id, client id (up to 512 characters, as metadata-document apps use a URL), name, return addresses, settings | no (no personal data) | 7 days after issue when no login or approval refers to it |
| `oauth2_authorization` | One chat login: app, person (Keycloak subject), codes, the chat's own access and refresh tokens and their times | no (standard Spring schema; the chat's own tokens, not LnP's) | A day after all its tokens end; at once when the LnP login ends or a refresh token is reused |
| `oauth2_authorization_consent` | Who allowed which app (`lpms:applications`) | no | When the person has no login left with that app |
| `oauth2_authorized_client` | The citizen's LnP access and refresh tokens and their times | **yes**, AES-256-GCM, bound to registration, person and token kind | A day after expiry when no chat login uses it; at once on an LnP 401 |
| `oauth2_rotated_refresh_token` | SHA-256 hash of a rotated refresh token, its login, time | hash only | Refresh lifetime plus a day |
| `prepared_application` | A prepared application (`APPLY`) or send-back reply (`RESUBMIT`): person, account, service, payload, created, expires, submitted, replaced, link token, OTP reference, application id and number | payload **yes**, AES-256-GCM bound to row and person | Payload emptied on submit or OTP confirmation; row deleted a day after its time |

| Migration | Adds |
|---|---|
| V1 | Spring Authorization Server and OAuth2 client tables, adapted to PostgreSQL |
| V2 | `oauth2_rotated_refresh_token` |
| V3 | `prepared_application` |
| V4 | link token (unique) and OTP reference |
| V5 | kind and replaced time |
| V6 | hash indexes on token columns, b-tree on person, app and expiry |

## API surface

`POST /mcp` (MCP), the login server's standard OAuth endpoints and metadata, `/permission`, `/apply/documents/{link}`,
`/apply/confirm/{link}`, `/`, `/actuator/health`. Full list: [09-api.md](09-api.md). Tools: [09b-mcp-tools.md](09b-mcp-tools.md).

## Configuration parameters

Environment variable, then property, then default from the code. Defaults are for local development; the chart sets
the hosted values (chart value in the last column).

| Environment variable | Meaning | Default | Chart value |
|---|---|---|---|
| `LPMS_AGENT_PORT` | HTTP port | `5175` | `httpPort` |
| `SERVER_SERVLET_CONTEXT_PATH` | Path the service runs under | none | `/<ingress.context>` |
| `LPMS_AGENT_ISSUER` | Public address; login-server issuer | `http://localhost:5175` | `agent.publicAddress` (required) |
| `LPMS_AGENT_RESOURCE` | The protected resource (token audience) | `<issuer>/mcp` | derived |
| `LPMS_AGENT_FORWARD_HEADERS` | Trust `X-Forwarded-*` | `none` | `framework` |
| `LPMS_AGENT_ALLOWED_HOSTS` | Host allow-list for `/mcp` | localhost, 127.0.0.1, [::1], any port | the public host |
| `LPMS_AGENT_ALLOWED_ORIGINS` | Origin allow-list for `/mcp` | localhost and 127.0.0.1, any port | public origin and `https://claude.ai` |
| `LPMS_AGENT_CIMD_ALLOW_LOOPBACK` | Accept metadata-document apps on loopback addresses | `true` | `false` |
| `LPMS_AGENT_ACCOUNT` | LnP account (tenant) code | a test account code | `agent.account` (required) |
| `LPMS_AGENT_DISPLAY_NAME` | Connector name people see | `Licences and permits (<account>)` | `agent.displayName` |
| `LPMS_AGENT_KEYCLOAK_ISSUER` | The account's Keycloak realm | a realm on eGov's test environment | `agent.keycloakIssuer` (required) |
| `LPMS_AGENT_LPMS_BASE_URL` | LnP gateway | eGov's test environment | `agent.lpmsBaseUrl` (required) |
| `LPMS_AGENT_CITIZEN_WEBSITE` | Citizen website for links | `<base>/license/citizen/<account>` | `agent.citizenWebsite` |
| `LPMS_AGENT_APPLY_COUNTRY` | Country on the address | `IN` | `agent.country` |
| `LPMS_AGENT_TIME_ZONE` | Account's time zone, for spoken times and the clean-up | `Asia/Kolkata` | `agent.timeZone` |
| `LPMS_AGENT_OWNER_NOTICE` | Owner's notice on the permission page | a placeholder notice | `agent.ownerNotice` |
| `LPMS_AGENT_ASSISTANTS_ENABLED` | Whether any assistant may be used | `true` | `agent.assistants.enabled` |
| `LPMS_AGENT_ASSISTANTS_ALLOWED` | `Name=return address(es);Name=...` | Claude (claude.ai and claude.com callbacks) and local apps | `agent.assistants.allowed` (Claude only) |
| `LPMS_AGENT_ACCESS_TOKEN_TTL` | Chat access-token lifetime | `PT10M` | `agent.accessTokenTtl` |
| `LPMS_AGENT_REFRESH_TOKEN_TTL` | Chat refresh-token lifetime | `PT12H` | `agent.refreshTokenTtl` |
| `LPMS_AGENT_PREPARED_LIFETIME` | Time to submit a prepared application | `PT60M` | `agent.preparedLifetime` |
| `LPMS_AGENT_TOOL_CALLS_PER_MINUTE` | Tool calls per login per minute (0 = none) | `60` | `agent.toolCallsPerMinute` |
| `LPMS_AGENT_HOUSEKEEPING_CRON` | Daily clean-up | `0 30 3 * * *` | `agent.housekeepingCron` |
| `LPMS_AGENT_APPLY_CHANNEL` | Channel stored on applications | `web` | not set |
| `LPMS_AGENT_DB_URL`, `_USER`, `_PASSWORD` | Database | local PostgreSQL, `lpms_agent`, a local placeholder | `agent.dbUrl` and secret, or the cluster's `egov-config db-url` and `db` secret |
| `LPMS_AGENT_SIGNING_KEY_FILE` | Signing key file | `~/.lpms-agent/signing-key.jwk.json` | `/secrets/signing-key.jwk.json` |
| `LPMS_AGENT_TOKEN_KEY_FILE` | Encryption key file | `~/.lpms-agent/token-encryption.key` | `/secrets/token-encryption.key` |

Fixed in `application.properties` (no environment variable in 0.1.3): login registration id; Keycloak client id
`citizen`, public, PKCE; scopes `openid,profile,email,phone`; permission audience `auth-server` and cache `PT2M`; the
needed permission names per tool (`lpms-agent.permissions.required.*`); file-store module `identity`; upload limits 5 MB
a file and 6 MB a request; MCP server name, version, instructions; only the `health` actuator endpoint exposed.
