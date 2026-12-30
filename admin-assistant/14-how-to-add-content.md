# 14. How to add and change content

**Host:** LnP's admin console in the DIGIT sandbox, where admins ask the help assistant. This page is for eGov's team, who keep its answers right on the page **Assistant content**, beside the partner dashboard. It describes the code in PRs 209 and 226 (**In an open PR**).

The help assistant answers admins in LnP's admin console from a list of questions and answers.
This page shows how to read that list, add to it and change it yourself, on the page **Assistant content**. No developer and no release
are needed.

## Before you start

- **The page:** `https://your-host/assistant-content/`, on the same host as the partner dashboard. The dashboard's page "Help assistant" links to it
  ("Change what it answers from").
- **The login:** the dashboard's login. To change things, it needs the role `assistant-editor` beside `egov-viewer`. Whoever manages the
  dashboard's Keycloak gives it ([assistant.md, step 6](https://github.com/digitnxt/license-certificate/blob/feat/sandbox-assistant-content/docs/services/sandbox/assistant.md#switch-it-on)). With `egov-viewer` alone you can read everything but not change it.
- **Where a change goes:** a saved change is used from the next question, in every account. There is no approval step, and every earlier text is kept.

## Find what it says now

1. Open the page. It lists every question and answer the assistant uses, by topic: Admin portal, General questions, Staff portal, Citizen portal,
   The sandbox itself, Videos.
2. Type a word in **Search the content**, or pick a topic.
3. **Show** has three choices: "In use", "Changed or added by us" (only what the team wrote), and "Removed".

## Add an entry

1. Press **Add new**.
2. **Question:** write it the way an admin would ask it. Two ways of asking can go in one line: "How do I add a user? How do I invite staff?"
3. **Answer:** plain text. Start steps with 1. 2. 3., and use the exact names of menus and buttons as they are on the screen. No passwords or
   personal details.
4. **Topic:** where it belongs.
5. **Used in:** "All assistants", or "Sandbox only" if it isn't true for the product itself. (The topic "The sandbox itself" is always sandbox only.)
6. Press **Save**. The assistant first looks for other entries that say something different (a few seconds). If it finds one, it shows both side by
   side: press **Keep writing** to change yours, or **Save anyway** if yours is right. If the check doesn't work, you can **Save without the check**.
7. "Saved. The assistant uses it from the next question." Done.

### Example: add an answer, then see it used

The help doesn't say whether admins can ask as many questions as they like. There is a daily limit for each account.

1. In the admin console, press **Help**, then **Ask the assistant**, and ask "Is there a limit on how many questions I can ask?" It doesn't know.
2. On Assistant content, press **Add new** and fill in:
   - Question: `Is there a limit on how many questions I can ask the assistant?`
   - Answer: `Yes. Each account can ask a set number of questions a day, so the assistant stays quick for everyone. When the account reaches it, the assistant says so, and it starts again the next day.`
   - Topic: **The sandbox itself**
3. Press **Save**.
4. Back in the admin console, start a new chat and ask the same question. The answer now says there is a daily limit that starts again the next day.

To take it out again: **Remove**, then **Remove** once more to confirm. It moves to "Removed", and **Bring back** there, then **Save**, undoes it.

## Change or remove an entry

- **Edit** beside an entry opens it. Change it and **Save**, as above.
- **Earlier texts**, under the form, lists every text it had, by whom and when. **Put this text in the form** takes one back.
- **Remove** stops the assistant using the entry. It stays under "Removed"; **Bring back** opens it, and **Save** returns it to use.
- If two people change the same entry at once, the second is told before anything is lost.

## Answer what it couldn't

1. Open the dashboard's page **Help assistant**. Its list shows the questions admins asked that didn't get a good answer.
2. **Write an answer** beside one opens the form with the admin's question and what the assistant said.
3. Reword the question so that it fits every account, write the answer, **Save**. The question then leaves the dashboard's list.

Once a week is enough to keep the list short.

## Check for contradictions

**Find conflicts** reads the whole content and lists pairs of entries that say different things. Open each pair and fix the wrong one. Do this after
each new release of the product. The check can miss one or be wrong: you decide.

## Good to know

- **Write it as you'd say it to an admin.** Short, the screen's own words, the steps in order.
- **A figure in an answer** (a fee, a number of days) is only safe if it is true for every account. If it differs by account, say where the admin
  finds it on the screen instead.
- **What the page can't change:** how the assistant behaves (tone, what it refuses, when it offers "Send to the team"). That is in the files `rules.md`,
  `rules-team.md` and `labels.md`, changed by a developer.
- **A new product release** brings its own help text. Yours stays in use; if the release has another text for an entry you changed, the entry shows
  "Newer text in the product", and the release's text is under "Earlier texts".
- **Room:** about twice today's content. Claude reads all of it for every question, so remove what is out of date rather than adding a second version.

## If something doesn't work

| You see | Why, and what to do |
|---|---|
| "Your login can't open this page" | your login has no `egov-viewer` role. Ask for it, then sign out and in again |
| No **Add new** or **Edit** | your login has no `assistant-editor` role. Ask for it, then sign out and in again |
| "The assistant isn't switched on here" | the assistant is off on this host ([switch it on](https://github.com/digitnxt/license-certificate/blob/feat/sandbox-assistant-content/docs/services/sandbox/assistant.md#switch-it-on)) |
| The sign-in says "Invalid parameter: redirect_uri" | the page's address isn't in the Keycloak client yet ([step 6](https://github.com/digitnxt/license-certificate/blob/feat/sandbox-assistant-content/docs/services/sandbox/assistant.md#switch-it-on)) |
| The assistant still gives the old answer | start a new chat: an open chat keeps what it already said |
