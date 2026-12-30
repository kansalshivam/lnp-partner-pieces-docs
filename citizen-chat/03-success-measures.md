# 03. Success measures

> **Host:** LnP (licences and certificates on DIGIT). **This part:** the citizen chat beside one LnP account. What eGov
> can read today about whether the chat works and is used. No targets were agreed.

| Goal | Question | Measure | Where eGov reads it today | Target |
|---|---|---|---|---|
| It is available | Is it up? | Health status | `/<context>/actuator/health` (and `/liveness`, `/readiness`) | no target agreed |
| Citizens use it | How many people are connected? | Rows in `oauth2_authorization` | the chat's own database (rows go a day after the last token ends) | no target agreed |
| Applications get prepared | How many applications were prepared in the chat? | Count of `Prepared application ... for <service> on <account>` | service logs | no target agreed |
| Applications get filed | How many were submitted from the review page? | Count of `Submitted prepared application ... as <number>` and `OTP confirmed for application <number>` | service logs | no target agreed |
| Send-backs get answered | How many replies went to officers? | Count of `Resubmitted <number> ...` | service logs | no target agreed |
| New citizens get started | How many first profiles were made? | Count of `Profile created on <account> ...` | service logs | no target agreed |
| Access is right | How often did a permission refuse a tool? | Count of `Tool <tool> refused for ...` | service logs | no target agreed |
| No abuse | How often was the minute limit hit? | Count of `Tool calls of ... over <n> a minute` | service logs (per pod) | no target agreed |
| LnP accepts what is sent | How often did LnP refuse a submission? | Count of `LPMS refused a submission` | service logs | no target agreed |

**Not readable today.** LnP cannot tell chat applications from website ones (both use channel `web`), and there is no
counter or dashboard: the figures above exist only as log lines and short-lived rows. Completion rate (prepared but not
submitted) and time to apply are not measured. The conversation itself never reaches the service. A usage measure is one
of the next stages in [13](13-status-and-roadmap.md#next-stages).
