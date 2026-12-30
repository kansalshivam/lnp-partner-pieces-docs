# 11. User guide (for citizens)

> **Host:** LnP (licences and certificates on DIGIT): your city's or agency's licence account and its citizen website.
> **This part:** the citizen chat, which lets you use that account from the Claude app. Everything you file is filed in
> the account's own system, by you.

## What you need
- A personal Claude account. On a Team or Enterprise Claude account only its owner can add connectors, so use a personal one.
- The mobile number you use with the licence account. You get a one-time code by SMS.
- The account's link or QR code (for example from its citizen website or counter).

## The link for an account
The link opens Claude's "add custom connector" dialog, filled in:
```
https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=<name>&connectorUrl=<URL-encoded public address>/mcp
```
The QR code holds the same link. By hand: in Claude, Customize, Connectors, Add, Add custom connector, then paste the
`/mcp` address.

## Add the connector and log in (once)
1. Open the link and press **Connect**.
2. The account's usual login page opens. Enter your mobile number, then the code from the SMS.
3. A page asks whether to allow Claude to see your licence applications on this account and apply for you. It shows
   where answers go and the account's notice. Press **Allow**.
4. "You're logged in": close the window and go back to Claude.

If your login ends later, Claude shows Connect again. Repeat these steps.

## An example conversation

This is an example only: the service, questions, answers and amount are made up to show how a chat goes.

> **You:** I want to start selling tea and snacks from a small stall near the market.
>
> **Claude:** For a food stall the account offers a Food Licence. It is for selling prepared food; you apply for
> yourself; it asks for an ID document and a one-time code at the end. Shall we start?
>
> **You:** Yes.
>
> **Claude:** What will you sell, roughly? And is the stall fixed in one place?
>
> **You:** Tea, samosa, biscuits. Same spot every day.
>
> **Claude:** I've noted prepared food and drinks, fixed stall. How big is the stall, and does anyone work with you?
>
> **You:** About 6 by 8 feet, just me.
>
> **Claude:** That is about 4.5 square metres, one person. What is the stall's address?
>
> **You:** Shop 4, Station Road, near the bus stand, Nagpur.
>
> **Claude:** Here is your application in short: food stall, tea and snacks, about 4.5 square metres, one worker, at
> Shop 4, Station Road, Nagpur. The fee is worked out by the office and shown when it is due. Open this review link,
> check it, upload your ID, tick the two statements and press Submit: *(review link)*. It works for about 60 minutes.

On the review page you check, upload, tick, press **Submit application**, and enter the SMS code. The page shows your
application number. Later:

> **You:** What's happening with my food licence?
>
> **Claude:** It is at "Pending payment". The fee is 800, the account's fee for a cooked-food stall. You can pay it here:
> *(website link)*.

(End of the example.)

## Good to know
- Nothing is submitted from the chat. Saying "yes" in the chat files nothing; only the review page does.
- If you change an answer and Claude prepares the application again, only the newest link works.
- **Fee due:** Claude shows the amount and its parts with a link to pay on the citizen website.
- **Sent back by an officer:** Claude tells you the comment, gives an upload link for a corrected document, shows what
  will be sent, and sends it only after you agree. You can also answer on the citizen website.
- **Approved:** download the licence from the citizen website (Claude gives the link).
- **Renewal:** Claude tells you whether renewal is open and until when.

## What it can't do
Pay fees, download certificates, renew, withdraw an application, apply for someone else, tell you the fee before you
apply, or decide whether you are eligible (officers decide).

## Remove access
In Claude, disconnect or remove the connector. Your applications stay with the account. The chat deletes its own record
of your login by itself after it runs out.
