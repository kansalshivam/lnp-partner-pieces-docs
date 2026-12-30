# 09. API

> **Host:** LnP (licences and certificates on DIGIT). **This part:** the citizen chat's own HTTP addresses. LnP's APIs
> are LnP's; the LnP calls each tool makes are in [09b-mcp-tools.md](09b-mcp-tools.md).

Paths are relative to the chat's public address (`LPMS_AGENT_ISSUER`, by the chart `https://<domain>/<context>`).
The MCP tools are JSON-RPC calls on `POST /mcp`, not addresses of their own.

**OpenAPI and Postman.** The code is not yet in an eGov repository, so there is no OpenAPI file to link. When the code
moves there, the OpenAPI file sits next to it and this page links to it. A Postman collection is not planned: MCP calls
need the full login flow first; the tool contract covers them.

| Method | Path | Who may call | Returns | Errors | Rate limit |
|---|---|---|---|---|---|
| POST | `/mcp` | An allowed app with the chat's bearer token | JSON-RPC: `initialize`, `ping`, `tools/list`, `tools/call` | 401 with `resource_metadata` (no or bad token); 401 `invalid_token` (LnP login ended); 413 (over 1 MB); -32601 (unknown method); Host/Origin refusal (library) | 60 tool calls a minute per login (setting) |
| GET | `/.well-known/oauth-protected-resource`, `/.well-known/oauth-protected-resource/mcp` | Anyone | Resource `/mcp`, its name, the login server | none | none |
| GET | `/.well-known/oauth-authorization-server` | Anyone | Login-server metadata (issuer, endpoints, auth method `none`, PKCE) | none | none |
| GET | `/.well-known/openid-configuration` | Anyone | Same metadata (where MCP clients look when the service runs under a path) | none | none |
| POST | dynamic registration endpoint (library default path) | Anyone | Registered app | refused if return addresses not allowed | none |
| GET | `/oauth2/authorize` | Citizen's browser | Code to the app's return address, after LnP login and permission page | `invalid_target` (other resource); error page 400 (app not allowed) | none |
| POST | `/oauth2/token` | Registered app (PKCE or refresh token) | Chat JWT (10 min) and rotating refresh token (12 h) | `invalid_target`, `invalid_client`, `invalid_grant` | none |
| GET | `/oauth2/jwks` | Anyone | Public signing key (library default) | none | none |
| GET, POST | `/permission` | Citizen's browser, logged in | Permission page; POST `decision=allow` or `deny` with CSRF token | 400 "No pending request" | none |
| GET | `/oauth2/authorization/{registration id}` | Citizen's browser | Redirect to the account's Keycloak (`prompt=login`) | none | none |
| GET | `/login/oauth2/code/{registration id}` | Keycloak via the browser | Stores the LnP login, resumes | Keycloak redirect error if the address is not on the `citizen` client | none |
| GET | `/apply/documents/{link}` | Citizen, same login as the one who prepared | Review page | 404 if not the person's link | none |
| POST | `/apply/documents/{link}` | Same | Upload one document (`documentType`, `file`) | page message: wrong type, empty, over 5 MB, not PDF/JPG/PNG, expired, replaced | upload 5 MB a file, 6 MB a request |
| POST | `/apply/documents/{link}/submit` | Same | Files the application; OTP page if asked | page message with LnP's reason | none |
| GET, POST | `/apply/confirm/{link}` | Same | OTP page; POST `code` (4 to 8 digits) | page message | none |
| POST | `/apply/confirm/{link}/resend` | Same | New code from LnP | page message | LnP's own |
| GET | `/` | Anyone | "You're logged in" page | none | none |
| GET | `/actuator/health`, `/actuator/health/liveness`, `/actuator/health/readiness` | Anyone (probes) | Status | 503 when down | none |
