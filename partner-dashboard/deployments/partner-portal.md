# Deployment: eGov's partner portal

**State: Planned.** Design only; nothing built.

**Host:** eGov's partner portal, where reseller partners manage their accounts of the LnP product. The portal owns the page and the
sign-in; the dashboard gives a clean API, limited to one partner's accounts, that the portal's server calls.

## How it will work

| Item | Design |
|---|---|
| Partner | a reseller with the portal's own partner id (a UUID) |
| Caller | the portal's server only, never the browser, with its own key; the partner id comes from the portal's signed-in session |
| Accounts of a partner | read from the account service, where each account's partner id is stored; held in memory and refreshed on a timer |
| Answer | the numbers and lists of that partner's accounts only |
| Unknown partner, or the look-up fails | nothing, never everything (today an empty installation list means "all"; the partner filter never inherits that) |
| Screens | drawn by the portal from the API's answers; the partner view's pages can be given to the portal without their own sign-in |
| eGov's view | stays one global view, with a filter by partner |
| Data path | cleaner, forwarder and PostHog copies do not change |
| Base | the product variant (the held package on eGov's test environment), for the product's accounts, with the sandbox's later fixes where they apply |

## What it waits on

The list of which accounts belong to each partner, from the account service, by the same partner id the portal uses. Then: the endpoint,
response fields and a test environment for the portal team.

## Before release

Tests that partner A can never get a row of partner B on any call and period; a call without a partner, or from another caller, is refused;
an unknown partner gets nothing; a failed look-up answers "try again", never numbers; a re-tagged account moves within one refresh; a load
test with made-up partners against a PostHog stand-in.
