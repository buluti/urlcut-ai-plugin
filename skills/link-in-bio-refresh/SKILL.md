---
name: link-in-bio-refresh
description: Updates an existing URLcut.ai link-in-bio page. Adds a new video, product, release or event, moves the most important link to the top, renames, swaps or removes buttons, changes the design, and checks first that every button still works. Use when someone wants to change, update, tidy or fix their link-in-bio page.
---

# Keep a URLcut.ai link-in-bio page current

Every change you make is a suggestion. Nothing on the live page changes until the person applies it on URLcut.ai.

## 1. Find the page

Call `bio_list_pages`. If there are several pages, ask which one. Then call `bio_get_page` for it.

- If `suggestedChanges` are waiting, say so in one sentence and ask whether to build on them or start over. To
  start over, call `bio_discard_changes` (the live page is not touched).
- If the page has a `mode` field and it is `html`, the page shows the person's custom HTML: changes to buttons and
  the design only show when they switch back to the built page. Tell them before you change anything. If there is
  no `mode` field and the person says the page uses custom HTML, tell them the same.

## 2. Check the buttons first

If the `get_link_health` tool is available, call it with `page` set to the page id before changing anything. Tell
the person which buttons have a destination that was not responding, which are paused or on hold, and which expire
soon, and offer to fix them in the same round. If the tool is not available, skip this step without mentioning it.

## 3. Make the changes in one call

Build the whole change list, then send one `bio_update_page`. Use the block refs from `bio_get_page`
(`link:{linkId}` or `heading:{id}`).

| The person wants | Change |
|---|---|
| A new video, product or event | `add_button` (an existing link's id from `list_links` first; a web address creates a new short link) |
| It at the top | `move_block` to position 0 |
| A button renamed | `update_button` with the new label |
| A button gone | `remove_block` |
| A button to point somewhere new | Ask first: `change_link_destination` changes the link everywhere it is used, including printed and shared copies. Or add a new button for the new address and remove the old one. |
| A new section | `add_heading`, then `move_block` the buttons under it |
| A fresh look | `bio_design_options`, then `set_theme` with listed values only |
| New social profiles | `set_socials` with the whole row in order |
| A main link that stands out | `set_emphasis` with `featured`, only when the tools offer `set_emphasis`. One at a time; some designs refuse it and the refusal says why. Without it, move the link to the top. |

Button labels come from the person or the link's title, never from the destination site's own copy. New links
count against the monthly link limit; if a limit runs out, say in one sentence what ran out and when it resets.

If `bio_update_page` refuses a change, the refusal names the change and the field. Fix that one and send again.

## 4. Show it and hand it over

1. `bio_preview` with `includeHtml`: show its html as it is. Never draw a page of your own.
2. Give the proposal link `bio_update_page` returned, where the person applies the changes.
3. Pictures (profile photo, button pictures, background photo) change only in the page editor: give the
   `editorUrl` from `bio_get_page` if they asked for one. You cannot change pictures.

## Never

- Never invent prices, opening hours, dates or claims. Ask, or leave them out.
- Never say a change is live. The person applies it on URLcut.ai.
