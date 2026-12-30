# 03. Success measures

**Host:** LnP on DIGIT; on the sandbox, the `dashboard` module of the `sandbox` service. These measures are about that part only.

Goal / Question / Measure. Every measure here can be read today. The day limits are eGov's own settings, shown on the pages and in
`GET /sandbox/dashboard/v1/settings`; no other target was agreed.

| Goal | Question | Measure | Where eGov reads it | Target |
|---|---|---|---|---|
| The data is true | Is the events part reading? | cleaner state, Kafka state | `GET /sandbox/health`, `modules.dashboard` | `RUNNING`; Kafka `UP` |
| | Is each installation sending? | A08, sign of life every 5 min | Data health | silent after `DASHBOARD_FRESHNESS_WINDOW_MINUTES` (15 on the sandbox) |
| | Is each kind of data fresh? | T01, H06 | Data health | `DASHBOARD_FRESHNESS_TARGET_MINUTES` (60 on the sandbox) |
| | Is anything lost or held back? | `events_dead_lettered`, `events_rejected_by_allow_list`, `events_delivered` against `events_written` | `GET /sandbox/dashboard/stats` (eGov users) | no target agreed; expected 0, 0, equal |
| | Is data without an account or twice? | T03, T04 | Data health | no target agreed |
| eGov can act on it | How many accounts are live? | A06, A07 | Overview | live = an application in the last `DASHBOARD_DORMANT_DAYS` (30) |
| | Who is stuck, and for how long? | S01, S02, S03, S08 | Overview, Going live | stuck after `DASHBOARD_STALL_DAYS` (10) |
| | How fast do accounts go live? | O06, O14 (median and "9 in 10") | Going live | no target agreed |
| | How many go live within the target? | O15 | Going live | `DASHBOARD_TARGET_BUSINESS_DAYS` (5) |
| | Are live accounts used? | U01 to U03, U05, U13, U16, U17 | Use after going live | no target agreed |
| | Where do citizens drop off? | U06, U07 | Citizen journey | no target agreed |
| | Does the help assistant help admins? | questions answered, did the task within 24 h | Help assistant page (In an open PR) | no target agreed |
| No harm to the host | Do the other modules go on when the dashboard has trouble? | `/sandbox/health` stays `UP` while the events part is down | `/sandbox/health` | always |
| | Are PostHog's shared limits kept? | background requests an hour, read budget left | `GET /sandbox/dashboard/v1/status` | at most `DASHBOARD_POSTHOG_REQUESTS_PER_HOUR`; above `DASHBOARD_BUDGET_FLOOR_MB` |

**Not measured today:** how many people open the dashboard and which pages (the audit log records each number asked for, but nothing counts
it); whether an account went live faster because someone acted on the dashboard.
