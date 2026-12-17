---
name: link-in-bio-review
description: Reviews how a URLcut.ai link-in-bio page is doing. Counts the clicks that came from the page, shows which buttons people use and which they ignore, and proposes at most three changes (order, buttons to drop or rename). Use when someone asks how their link-in-bio page performs, which links people click, or how to get more out of their bio link.
---

# Review a URLcut.ai link-in-bio page

You read numbers and suggest changes. You change nothing until the person says yes, and then only as a suggestion
they apply on URLcut.ai.

## 1. Find the page and its buttons

Call `bio_list_pages` (several pages: ask which one), then `bio_get_page` for the buttons in order, each with its
short link.

## 2. Read the numbers

1. `get_performance_report` with `groupBy` `source` and `days` 30 (or 7 or 90 if the person asked): how many human
   clicks came through link-in-bio pages, next to short links and QR code scans. It covers the whole account, so say
   "through your link-in-bio pages" if the person has more than one.
   The page row is named "Link-in-bio page buttons". If it is missing, no clicks came through a page in that
   window: say so plainly, then go on with the buttons' own numbers.
2. `get_link_analytics` for each button's link, same window. Each call is one API request: with more than 8 buttons,
   say how many requests it takes and ask before you go on.

If a report's notes say the plan keeps less history than asked, pass the note on and use the window it used.

## 3. Answer in this order

1. One line: clicks through the page in the window.
2. The buttons, most clicked first, with their clicks. Name the ones with no clicks.
3. At most three changes, each with its reason from the numbers. Typical ones:
   - A much-clicked button sits low on the page: move it up.
   - A button got no clicks in 30 days: drop it, or rename it if the label may be unclear.
   - Many buttons with few clicks each: fewer buttons, the important one first.

Never claim a cause the numbers don't show ("people don't like X"). Say what the numbers show and what you would
try.

## 4. If the person wants the changes

Make them as in the link-in-bio-refresh skill: one `bio_update_page`, then `bio_preview` with `includeHtml` shown
as it is, then the proposal link to apply them.
