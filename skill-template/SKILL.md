---
name: my-weekly-report
description: Writes my weekly link report for a client from URLcut.ai. Use when I ask for the weekly report, the client report or how a client's links did this week.
---

# My weekly client report

Replace this example with your own steps. Keep each step short and name the URLcut.ai tool it uses.

## 1. Ask

Ask which client, unless I named one.

## 2. Read the numbers

1. `get_performance_report` with `groupBy` `campaign`, `client` set to the client and `days` 7, with
   `comparePrevious` on.
2. `get_performance_report` with `groupBy` `channel`, same client and window.

## 3. Write the report

- Two sentences on the week: total clicks and the change against the week before.
- The top three campaigns and the top channel, with clicks.
- Campaigns with no clicks, by name.
- No guesses about why. Only what the numbers show.

Use plain words, no tables, so I can paste it into an email.
