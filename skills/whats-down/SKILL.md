---
name: whats-down
description: Explain what is down in NoMore404, why, and how uptime has been. Use when somebody asks whether a site is up, what happened during an outage, or for an uptime report.
---

# What is down, and why

**Right now:** call `list_incidents` with `state: open`, then `get_incident` for
each. Say what failed, since when, and whether another continent confirmed it. An
unconfirmed incident may be a problem on one route only, so say that.

**One site:** find it with `list_monitors`, then call `monitor_status`.

**A report:** call `monitor_status` for each monitor over the period asked for,
and `list_incidents` for the same number of days. Lead with the monitors that
were down longest, and give time down as well as the percentage.

A quiet period may be planned: check `list_maintenance`. Checks inside a window
do not count against the uptime.

Report only what the tools return. The cause in an incident is what the check
saw, such as a timeout or an HTTP 503, and not why the server did it. When the
project's code or logs are at hand, look there for the reason and say which part
is a guess.
