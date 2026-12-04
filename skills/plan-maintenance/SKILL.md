---
name: plan-maintenance
description: Schedule a NoMore404 maintenance window so planned work alerts nobody. Use before a deploy, migration or reboot, or when somebody asks to silence alerts for a while.
---

# Plan maintenance

1. Find what the work touches with `list_monitors` and `list_groups`. Cover only
   that: a window hides a real outage as well.
2. Call `list_maintenance` to see whether a window already covers it.
3. Confirm the start, the end and the monitors. Times are on the organisation's
   clock, as `YYYY-MM-DDTHH:MM`, with no time zone in them.
4. Call `schedule_maintenance`. For work that repeats, give `rrule`, such as
   `FREQ=WEEKLY;BYDAY=SU`.
5. When the work is done early, offer `cancel_maintenance`, so that alerts work
   again.

Checks keep running during a window. Nobody is alerted, and it does not count
against the uptime.
