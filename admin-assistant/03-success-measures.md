# 03. Success measures

**Host:** LnP in the DIGIT sandbox. This part is the `assistant` module of the `sandbox` service. Its readings show on the partner dashboard's
**Help assistant** page (eGov's view only), computed by `review/Measures` from the assistant's own tables.

**No targets agreed.** The readings exist in code (In an open PR); there is no real data yet because nothing is deployed. Every share is shown as
two counts ("12 of 40"), never a bare percentage. The page shows 7, 30 or 90 days.

| Goal | Question | Measure | Where eGov reads it | Target |
|---|---|---|---|---|
| Admins use it | Is it used? | questions; people who asked (counted, never named); accounts; questions per day or week; sent to the team | Help assistant page, cards on use | no target agreed |
| It answers | How do questions end? | answered, no answer found, declined with a warning, cut short, no answer in time, daily limit reached, something broke | same page, "How the questions ended" | no target agreed |
| It answers | What is asked? | the model's labels of console area and kind of help (can be wrong) | same page | no target agreed |
| Answers are right | Do admins find them useful? | Useful / Not useful, answers with a vote | same page | no target agreed |
| Answers are right | Are they backed by what was read? | grounded and relevant, from the optional grader (`ASSISTANT_GRADE_SHARE`, default 0: empty until set); hand check agreement | same page; `GET /review/checks` | no target agreed |
| Answers work | Did the admin need to ask again? | same question again within a day, told it was wrong, asked again in other words within 3 minutes, left without any sign, opened the linked page | same page | no target agreed |
| It is quick | How long does an answer take? | median and 95th percentile to the full answer and to the first word; model time; time to read the account; model calls per question | same page | no target agreed |
| Cost is known | What does it cost? | estimate per answer and per period from token counts and `ASSISTANT_CLAUDE_PRICES` (the provider's bill is the real figure) | same page | no target agreed |
| Admins finish the task | Did the account do it within 24 hours? | for going live, adding staff, changing the theme: the console's event after the question (list `admin_tasks.sql`) | same page | no target agreed (not checked on real data) |
| The help improves | Does the gap list shrink? | open items in "Which answers need a look?"; each question saves the knowledge version that answered it | same page; weekly mail if set | no target agreed |
