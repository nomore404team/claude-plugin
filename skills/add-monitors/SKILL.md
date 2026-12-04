---
name: add-monitors
description: Work out what should be monitored for a site, API or project and add it to NoMore404. Use when somebody asks to monitor something, set up uptime checks, or be told when a site or cron job stops working.
---

# Add monitors

1. Call `list_monitors` so nothing is added twice.
2. List what would hurt if it stopped. For a project, read it from the code and
   configuration: public addresses, APIs, mail servers, scheduled jobs.
3. Pick the type for each:

   | Type | For |
   |---|---|
   | `https` | a website, page or API endpoint |
   | `ssl_cert` | a certificate that must not expire |
   | `dns` | a record that has to resolve |
   | `smtp` | a mail server |
   | `email_blocklist` | the address that sends mail |
   | `domain_blocklist` | a domain blocked by consumer DNS lists |
   | `tcp`, `ping`, `websocket` | a port, a host, a socket |
   | `heartbeat` | a cron job or backup, which calls a URL itself |

4. Show the list, with a name for each, and ask before adding more than one.
5. Call `create_monitor` for each. For a `heartbeat`, give the person the URL in
   the answer and where to put the call: at the end of the job, so that it is
   only made when the job succeeded.
6. If the plan refuses one, say which and why, and keep the rest.

Only add addresses that are reachable from the internet. Never put a password or
token in a target.
