---
name: campaign-launch
description: Plans and creates the links for a launch on URLcut.ai in one go. One short link per channel (Instagram, TikTok, email, a podcast, a printed flyer) in the right campaign, with UTM parameters for the person's analytics, a QR code for print, and the launch link added to their link-in-bio page. Use when someone launches a product, sale, event, release or campaign across several channels.
---

# Launch a campaign's links on URLcut.ai

The person should be able to say one sentence ("We launch the spring collection on Instagram, TikTok, the
newsletter and a flyer") and get every link they need. Plan first, show the plan, create only after a yes.

## 1. Gather what you need, in one message

From what they said, fill in what you can and ask only for the rest:

- The destination address (one page for all channels, or one per channel).
- The channels. URLcut.ai knows: instagram, tiktok, youtube, email, qr, podcast, website, other.
- The campaign: call `list_campaigns` and offer the ones that match. If none fits, the person creates the campaign
  on URLcut.ai; you can make the links without one.
- Whether it ends on a date (links can expire in 7, 14, 30 or 90 days).

## 2. Show the plan as a table and wait for a yes

One row per channel: the slug you propose (short, readable, campaign-flavoured, for example `spring-ig`,
`spring-mail`), the channel, and, if the create tools take `utm`, the UTM values:

- `source`: where the click comes from (instagram, tiktok, newsletter, flyer).
- `medium`: the kind of traffic (social, email, print, audio).
- `campaign`: one name for all rows (spring-collection).
- `content`, optional: tells apart links in the same place (bio, story).

Keep the person's own naming if they already use UTM values. Values are cleaned by URLcut.ai: lowercase, spaces
become hyphens, at most 100 characters. If the create tools don't take `utm`, leave the column out and don't
mention UTM.

Create nothing until they say yes or change the table.

## 3. Create the links

One `create_links` call with every row: `destinationUrl`, `shortCode`, `utm` when available, `expiresInDays` if
they gave an end, and with a campaign `campaignId` and `channel`. A channel belongs to a campaign: without a
campaign it is not saved, so the UTM `source` is what tells the channels apart. Each link counts as one API request and toward the monthly link
limit. Results come back per link: report the ones that failed and why, and offer a fix (another slug, for
example).

## 4. QR code for print

For a print channel (a flyer, a poster, packaging), if the `get_qr_code` tool is available, call it for that
link (`size` 600 or more for print). Scans are counted separately from clicks. If the tool is not available, say
the QR code is on the Links page in URLcut.ai.

## 5. The link-in-bio page

Offer to add the launch link to their link-in-bio page, at the top. If they say yes, follow the
link-in-bio-refresh skill: `bio_list_pages` (several pages: ask which one), then one `bio_update_page` with
`add_button`: the new link's id, `position` 0 and a label in the person's words (without one the button shows the
link's title, such as "example.com: Winter Sale"). Then `bio_preview` with `includeHtml` shown as it
is, and the proposal link to apply it.

## 6. Wrap up

A short list: each channel with its short link, the QR code, the page suggestion link. Then one line on how to
check results later, for example: "Ask me next week which link brings the most clicks" (or "which channel", when
the links are in a campaign).
