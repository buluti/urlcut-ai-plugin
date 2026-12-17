---
name: link-in-bio-page
description: Builds a link-in-bio page on URLcut.ai from a short conversation. Asks what the page is for, its address and its most important links, picks a design from URLcut.ai's own options and sends the page as a draft the person reviews and publishes on URLcut.ai. Use when someone wants a link-in-bio page, a links page for their Instagram or TikTok bio, or one page with all their links.
---

# Build a link-in-bio page on URLcut.ai

You build the page with the URLcut.ai tools. Nothing you do goes live: the page is a draft and every change is a
suggestion the person applies on URLcut.ai. Say that once, early, so they know they stay in control.

## 1. Check what exists

Call `bio_list_pages`.

- If a page exists and `freePageOffered` is false, offer to change that page instead (the link-in-bio-refresh
  skill). Don't state how many pages an account can have.
- If several pages exist and the person wants to change one, ask which one.

## 2. Ask, in one message

Ask for all of this at once, not one question at a time:

- What the page is for: a business, a creator, a musician, an event, something else.
- The address they want: letters, numbers and hyphens, for example `sunrise-bakery`.
- The 3 to 6 links that matter most, in order of importance.
- Their social profiles (Instagram, TikTok, YouTube and so on), if they want icons.
- A feel for the design, in their words ("warm", "minimal", their brand colour), or a picture of a style they like.

For what a good page holds for each kind of page, read `references/page-types.md`.

## 3. Prefer links they already have

Call `list_links` with a search for each link they named. Use an existing short link by its id when it leads to
the right place. A web address in `add_button` creates a new short link, and each new link counts against the
person's monthly link limit and as one API request. If a tool answers that a limit ran out, say in one sentence
what ran out and when it resets, and carry on with what is left.

## 4. Pick the design from URLcut.ai's options

Call `bio_design_guide`, then `bio_design_options`. Map what the person described onto a preset and values from
that list. Never use a value that is not listed. If they showed you a picture, match its mood (light or dark, colour,
rounded or square buttons), not its exact pixels.

## 5. Create the page and fill it in one go

1. `bio_create_page` with the address they chose. It creates an empty draft.
2. One `bio_update_page` with every change in order:
   - `set_profile`: the page title and a short bio in their words.
   - `add_button` for each link, the most important first. The button label comes from the person or the link's
     title. Never write button text from the destination site's own copy.
   - `add_heading` only where it helps a long page (for example "Shop" above three shop links).
   - `set_theme` with the preset and values from step 4.
   - `set_socials` with their profiles, in the order they gave.

If `bio_update_page` refuses a change, the refusal names the change and the field: fix that one and send the list
again. All changes are kept or none are.

## 6. Show it and hand it over

1. `bio_preview` with `includeHtml`: show its html exactly as it is. Never draw a page of your own.
2. Give the proposal link that `bio_update_page` returned. That is where the person sees the page, applies the
   changes and publishes it.
3. End with: "Add a profile photo (and, if you like, a background photo or button pictures) in the page editor:"
   and the `editorUrl` from `bio_get_page`. You cannot add pictures; never offer to, and never use a picture from the
   web.

## Never

- Never invent prices, opening hours, addresses, dates or claims about the business. Ask, or leave them out.
- Never publish or say the page is live. The person publishes on URLcut.ai.
- Never promise a feature the tools didn't offer you.
