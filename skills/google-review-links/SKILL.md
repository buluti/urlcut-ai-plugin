---
name: google-review-links
description: Sets up short links that ask customers for a Google review on URLcut.ai. One link per location and per place it is used (a QR card on the desk, an NFC plate on the wall, a link in an SMS after the visit), on the business's own domain where the tools offer it, with QR codes for print and a way to see which place brings the most visits to the review page. Use when someone wants more Google reviews, a review QR code or card, a review NFC tag, or a review link to send to customers.
---

# Google review links on URLcut.ai

The person should be able to say one sentence ("We want Google reviews for our two clinics, cards on the desk and a
plate in the hallway") and get every link, QR code and note they need. Plan first, show the plan, create only after a
yes.

URLcut.ai counts the visits to the review page through each link. It does not see or count the reviews themselves:
never say it does.

## 1. Get the review address for each location

The review address comes from Google, not from URLcut.ai. Ask for it, one per location:

- Best: the review link from the business's Google Business Profile. Signed in with the account that manages the
  business, they search the business's name on Google and use "Ask for reviews" (sometimes "Get more reviews") on their
  profile. It is the address Google itself gives the owner.
- If they can't find it: they look up the location in Google's Place ID Finder and paste the place ID. The address is
  then `https://search.google.com/local/writereview?placeid=` followed by that ID.

Never guess or search for a place ID yourself, and never take one from another site: a wrong ID sends customers to
review someone else. If a location has no address yet, plan the others and leave that one out.

## 2. Gather the rest, in one message

From what they said, fill in what you can and ask only for the rest:

- The places each location uses: a printed card or sticker, an NFC plate, an SMS or email after the visit, a receipt.
- The domain: if the `list_domains` tool is available, call it and offer an active domain of their own (for example
  `go.clinic.com/vracar`): customers trust the business's own name more. A workspace's domain only takes links in that
  workspace's campaigns, so offer it only with one of them. Otherwise the links go on urlcut.ai.
- The campaign: call `list_campaigns` and offer one that matches (for example "Google reviews"). If none fits, the
  person can create one on URLcut.ai; the links work without one.

## 3. Show the plan as a table and wait for a yes

One row per location and place: the slug, where it is used, and the review address it leads to.

- One link per place, so the clicks show which place works: `vracar-card`, `vracar-plate`, `vracar-sms`.
- On urlcut.ai the slug is shared with every other account, so add the business's name: `ceres-vracar-card`. On their
  own domain the short form is enough.
- Short, readable slugs: people type the SMS one, and a printed one should be easy to check by eye.

Create nothing until they say yes or change the table.

## 4. Create the links

One `create_links` call with every row: `destinationUrl` (the review address), `shortCode`, `domain` when they chose
their own domain, `expiresInDays` -1 (never: the cards and plates stay printed, and without it the account's default
expiry would apply), and with a campaign `campaignId` and `channel`: `qr` for cards, stickers and plates, `other` for
SMS and email. Results come back per link: report the ones that failed and why, and offer a fix (another slug, for
example).

Then ask the person to open one link per location and check that it shows THEIR business's review form. A wrong place
ID looks fine until a customer reviews someone else, and they are the only one who can tell.

## 5. QR codes for print

For every printed link, if the `get_qr_code` tool is available, call it with `forPrint` true when the tool offers it
(high error correction, so a scratched card still scans) and `format` svg for a printer, which the answer turns into
a png on plans without svg; otherwise with `size` 600 or more. Give each code with the place it is for, so the right
code goes on the right card. Scans are counted separately from clicks. If
the tool is not available, say the QR code of each link is on the Links page in URLcut.ai.

## 6. NFC plates

Tell them to write the SHORT link onto the NFC tag, not the Google address. Then every tap is counted, and if the
review address ever changes, they change the link's destination on URLcut.ai instead of rewriting the tag. The same
goes for a QR code already printed.

In a campaign, plate taps are counted under the `qr` channel together with the cards (there is no NFC channel); the
separate slug per place is what tells them apart.

## 7. Wrap up

A short list: each location and place with its short link, the QR codes, the NFC note. Then one line on how to check
later, for example: "Ask me next month which place brings the most visits to your review page." For that, use
`get_performance_report` with `groupBy` link, `days` 30 (and the campaign, if there is one), or `get_link_analytics`
for one link.
