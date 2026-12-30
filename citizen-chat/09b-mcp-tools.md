# 09b. MCP tools

> **Host:** LnP (licences and certificates on DIGIT). **This part:** the 9 tools the citizen chat offers on `POST /mcp`.
> Every tool runs as the logged-in citizen, with their own LnP token; LnP checks every call.

MCP server `lpms-agent`, version `0.1.3`, stateless, tools only. Every tool first loads the person's LnP login
(`NOT_CONNECTED` if none) and, where an entry exists, asks Keycloak for permissions (`lpms-agent.permissions.required.<tool>`;
`{service}` = service code; `a|b` = either name). LnP calls go to `LPMS_AGENT_LPMS_BASE_URL` with headers
`Authorization: Bearer <LnP token>`, `X-Tenant-ID: <account>`, `X-User-ID: <Keycloak subject>`. Errors are the kinds in
[05](05-low-level-design.md#error-handling).

## Summary

| Tool | Changes anything | Annotations | Keycloak permissions |
|---|---|---|---|
| `list_services` | no | read-only, idempotent | `certificate-types#get` |
| `list_my_applications` | no | read-only, idempotent | `individuals-v3-individuals#get`; per service `{service}-certificates-citizen#get` or `{service}-certificates#get` or `certificates-by-type#get` |
| `get_application_status` | no | read-only, idempotent | `{service}-certificate-detail#get` or `certificate-detail#get` |
| `get_application_form` | no | read-only, idempotent | `certificate-type-detail#get` |
| `check_application_answers` | no | read-only, idempotent | none set |
| `prepare_application` | saves a prepared application in the chat's database only | not read-only, not destructive | `certificate-type-detail#get`, `individuals-v3-individuals#get` |
| `create_my_profile` | **creates an LnP profile** | not read-only, not destructive | none set |
| `prepare_resubmission` | saves a prepared reply in the chat's database only | not read-only, not destructive | none set (runs the `get_application_status` check) |
| `resubmit_application` | **sends a reply to the officer in LnP** | destructive, not idempotent | none set |

Filing a new application is not a tool: it happens only on the review page (permission `{service}-certificates#post`
or `certificates-by-type#post`).

## `list_services`
- **Inputs:** none.
- **Answer:** `account`, `services[]`: `code`, `name`, `description`, `active`, `eligibility[]`, `whoCanApply`
  (INDIVIDUAL, INSTITUTION, BOTH), `documentsNeeded[]` (`name`, `mandatory`; renewal-only documents left out),
  `validityDays`, `applicantChoosesDates`, `renewable`, `renewalOpensDaysBeforeExpiry`, `renewalGraceDays`, `otpOnSubmit`.
- **LnP:** `GET /license/certificate-types?citizen=true&page=<n>&size=50`, all pages.

## `list_my_applications`
- **Inputs:** `serviceCode` (optional).
- **Answer:** `account`, `applications[]`: `serviceCode`, `serviceName`, `applicationId`, `applicationNumber`, `status`,
  `isRenewal`, `renewal` (`canRenewNow`, `renewalInProgress`, `whyNot`, `windowOpens`, `windowCloses`), `needsYou`,
  `submitted`, `lastUpdated` (UTC), `websiteLink`; `note` when none.
- **LnP:** `GET /individuals/v3/individuals?mobileNumber=...`; service list; per service
  `GET /license/certificate-types/{code}/certificates?applicantId=...&size=50` (first 50 per service).

## `get_application_status`
- **Inputs:** `serviceCode`, `applicationId`.
- **Answer:** `account`, `serviceCode`, `applicationId`, `applicationNumber`, `certificateNumber`, `status`,
  `isRenewal`, `renewal`, `currentStep`, `needsYou`, `feeDue` (at `PENDING_PAYMENT`: `total`, `breakup[]` of `name`,
  `amount`, `howWorkedOut[]`; `notCharged[]`), `submitted`, `lastUpdated`, `history[]` (`step`, `action`, `state`,
  `officerComment`, `at`), `websiteLink`, `note`.
- **LnP:** profile; ownership over up to 20 pages of 50; `GET /license/certificate-types/{code}/certificates/{id}`;
  `GET /workflow/v3/transition?processCode=...&entityId=...&history=true` (renewals `{code}_RENEWAL`);
  `GET /localization/v3/messages?module=workflow.<process>&locale=en_IN`; when a fee is due
  `POST /calculator/calculation/v3/{process}/estimate`, `GET /calculator/calculation/v3/{process}/rules`,
  `GET /localization/v3/messages?module=billing.<process>`.
- **Errors:** `NOT_FOUND` if not among the person's own.

## `get_application_form`
- **Inputs:** `serviceCode`.
- **Answer:** `account`, `serviceCode`, `serviceName`, `canApplyInChat`, `notPossibleInChatYet[]`, `addressQuestions[]`,
  `formQuestions[]` (`key`, `label`, `type`, `required`, `options`, `minimum`, `maximum`, `minLength`, `maxLength`,
  `pattern`, `format`, `help`, `itemFields`), `categories[]` (`path`, `level`, `name`), `categoryLevelsRequired`,
  `areas[]` (`code`, `name`, `fullName`), `owner` (`whoCanApply`, `organisationTypes[]` with subtypes), `validity`
  (`applicantChoosesDates`, `validityDays`, `maxDays`), `howToAnswer`.
- **LnP:** `GET /license/certificate-types/{code}?citizen=true`; `GET /schema/{code}/FORM/config?channel=web`;
  `GET /license/certificate-types/{code}/categories?isActive=true`; `GET /boundary/v3/relationship`,
  `GET /boundary/v3/boundaries?codes=...`; `POST /registry/v3/institution-type/data/_search`,
  `POST /registry/v3/institution-subtype/data/_search`.
- **Not possible in chat when:** the service is inactive, has no form, or a list it needs is not given.

## `check_application_answers`
- **Inputs:** `serviceCode`, `answers` (keyed by question key), `categoryPath` (optional).
- **Answer:** `allGood`, `problems[]` (`field`, `message`), at most 20.
- **LnP:** the form only; the check runs in the chat (JSON Schema 2020-12, formats checked).

## `prepare_application`
- **Inputs:** required `serviceCode`, `addressLines[]` (1 to 5), `city`, `answers`; optional `stateOrProvince`,
  `postalCode`, `categoryPath`, `areaCode`, `organisationName`, `organisationType`, `organisationSubtype`, `validFrom`,
  `validUntil` (yyyy-MM-dd), `language` (for example `en_IN`).
- **Checks:** service open with a form; address; category if needed; area from the list; organisation rules; dates (not
  in the past, end after start, at most the maximum); answers against the schema; a profile exists.
- **Answer:** `preparedId`, `serviceName`, `applicant`, `mobileNumber`, `address`, `category`, `answers[]`,
  `declaration`, `consent`, `wordingSource`, `expiresAt`, `note` (what to tell the person, minutes left, current UTC time,
  replaced and duplicate warnings), `area`, `owner`, `validity`, `documentsToUpload[]`, `reviewLink`, `openApplications[]`.
- **LnP:** type, form, lists as needed; profile; `GET /localization/v3/messages?module=<account>.citizen.portal`; the
  person's applications for this service (first 50). **Nothing is sent to LnP.**
- **On the review page afterwards:** organisation `POST /registry/v3/institution/data/_search`, else
  `POST /registry/v3/institution/data`; documents `POST /filestore/v3/files/upload`; filing
  `POST /license/certificate-types/{code}/certificates` with `declaration: {declarationAccepted, consentToDataSharing}`;
  OTP `POST /license/certificates/{id}/_verify`; new code by filing again with `pendingCertificateId`.

## `create_my_profile`
- **Inputs:** `fullName` (up to 100 characters, as the person confirmed), `email` (optional).
- **Answer:** `individualId`, `name`, `mobileNumber`, `note`. An existing profile for the mobile number is returned and nothing is created.
- **LnP:** `GET /individuals/v3/individuals?mobileNumber=...`, then `POST /individuals/v3/individuals`.

## `prepare_resubmission`
- **Inputs:** `serviceCode`, `applicationId`.
- **Checks:** among the person's own (first 50 for the service); workflow state `PENDING_RESUBMISSION`.
- **Answer:** `preparedId`, `serviceName`, `applicationNumber`, `officerComment`, `documentsThatCanBeReplaced[]`,
  `uploadLink`, `expiresAt`, `note`.
- **LnP:** profile, own list, application, workflow, service type. **Nothing is sent.**

## `resubmit_application`
- **Inputs:** `preparedId`, `comment` (optional), `personAgreed` (must be `true`).
- **Checks:** agreed; the reply exists for this person, not expired, not sent; it is a reply, not a new application; a
  comment or at least one uploaded document.
- **Answer:** `applicationNumber`, `note`, `websiteLink`.
- **LnP:** `POST /license/certificate-types/{code}/certificates/{id}` with `processCode`, `action: RESUBMIT`,
  `comment`, `documents[]` (`documentType`, `fileStoreId`).
