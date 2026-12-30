# 14. How to add a rule

**Host:** DIGIT Studio on DIGIT 3.0. The rules belong to the eligibility block: written in its rules screen, saved in MDMS as versions, and
chosen in the Studio service's step. No coding. This page is for whoever sets up a service.

## The example: the demo rule

A small trade licence is only for a business with **at most 10 employees**. Studio's form asks for the number in the section `BusinessDetails`,
field `NumberofEmployees`.

```json
{
  "code": "TL_DEMO_ELIGIBILITY",
  "version": 1,
  "name": { "text": { "en": "Small trade licence: who can apply" } },
  "appliesTo": { "product": "STUDIO", "serviceCode": "<the Studio service code>" },
  "rules": [
    {
      "id": "R1",
      "kind": "ANSWER",
      "label": { "text": { "en": "The business has at most 10 employees." } },
      "source": { "text": { "en": "Made-up rule for this demo" } },
      "check": { "field": "BusinessDetails.NumberofEmployees", "op": "lessThanOrEqual", "value": 10 },
      "failReason": { "text": { "en": "A small trade licence is only for businesses with at most 10 employees." } },
      "nextStep": { "text": { "en": "Apply for a standard trade licence instead." } }
    }
  ]
}
```

1. **Write it** in the rules screen (or paste the JSON under "The rules as JSON").
2. **Check**: the screen lists mistakes, such as a field the form does not have.
3. **Try** with sample answers (4, then 25). Nothing is saved.
4. **Publish**: version 1 is saved in MDMS.
5. **Point the step at it**: `"ruleSetCode": "TL_DEMO_ELIGIBILITY", "ruleSetVersion": 1` in the service's `events` entry.

To change it later, publish again (version 2) and point the step at version 2. Version 1 stays as it was, so old results can still be explained.

## What is in a rule

| Part | What to write |
|---|---|
| `id` | a short name, different for every rule |
| `kind` | who can decide it (below) |
| `label` | the condition in one plain sentence; applicants and officers read it |
| `source` | the law or notice it comes from; every number and date comes from there |
| `when` | optional: check the rule only in this case |
| `check` or `record` | the condition |
| `failReason` | what is not met |
| `nextStep` | what the applicant can do |
| `onFail` | optional: `NEEDS_CHECK` sends a failed rule to the officer instead of counting as "not met" |
| `key` (in any text) | optional: a localisation key, used when the host translates |

Write one condition per rule, so every result has one clear reason. Texts can have several languages: `{ "text": { "en": "...", "pt": "..." } }`.

## Which kind?

| The condition… | Kind |
|---|---|
| can be decided from the form | `ANSWER` |
| depends on a record another office keeps | `RECORD` |
| needs a person to look | `PERSON` |

Not sure? Use `PERSON`. An officer then checks it.

## `ANSWER`: check the form

| `op` | Meaning |
|---|---|
| `equals`, `notEquals` | is, is not |
| `greaterThan`, `greaterThanOrEqual`, `lessThan`, `lessThanOrEqual` | more than, at least, less than, at most |
| `between` | from and to, both included: `"value": [1, 5]` |
| `in`, `notIn` | is one of, is not one of |
| `contains` | a list or text includes the value |
| `isEmpty`, `isNotEmpty`, `isTrue`, `isFalse` | not given, given, yes, no |

- A `value` can be another answer (`"$.otherField"`) or today (`"$today"`). Dates are written `2026-12-31`.
- **In Studio, a field is `<Section>.<Field>`**, and a choice is compared with its code, usually in capitals (`YES`). The area is
  `address.boundaryCode`; the map point (`address.latitude`, `address.longitude`) is a location and needs `sensitiveFields` and an approver.
- Join conditions with `all` or `any`, or turn one around with `not`.
- Work something out first with `fn`: `ageYears`, `daysSince`, `daysUntil`, `count` (with `where`), `sum` (with `of`).
- Look at every item of a list with `everyItem` or `anyItem` ("nobody in the household can work").

## `RECORD`: ask a register

```json
"record": { "schema": "transporter-registration",
            "match": { "registrationNo": "$.transporterRegNo" },
            "activeOn": "$.movementDate",
            "require": "EXISTS" }
```

| Part | Meaning |
|---|---|
| `schema` | the register's code in the DIGIT Registry, or `lnp:` and a licence type for a licence LnP issued |
| `match` | the register's field, and the form answer it must equal |
| `activeOn` | the day the record must be valid: an answer or `$today` |
| `require` | `EXISTS`: met when there is such a record. `NOT_EXISTS`: met when there is none ("not on the restricted list") |

The register is asked only yes or no, with the caller's own access. If it is down, slow or refuses, the rule goes to the officer.

## What never happens
- A missing answer or a register that is down never passes or fails anyone. An officer checks it.
- A rule can't read the applicant's name, phone or email; such a rule set is refused.
- A rule that reads an identity number, a home address or location, or a health fact must say why:

  ```json
  "sensitiveFields": [ { "field": "disabilityPercent", "reason": "The benefit is only for people with a disability." } ]
  ```

  Without it the rule set is refused. With it, only someone with an approver role can publish it.

## After the service is published again
A republish can remove or rename a form field. Validate the rule set against the new form (the rules screen does it, or
`POST /eligibility/v1/rulesets/_validate` with `"formMustMatch": true`) to find rules that read a field the form no longer has.
