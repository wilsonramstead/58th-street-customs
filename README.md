# 58th Street Customs — demo site

Single-page demo built for **58th Street Customs**, a custom motorcycle build, overhaul and paint
shop at 2127 Princeton St, Sarasota, FL 34237.

- **Wave:** 84 (south file), lead index 6
- **Built:** 2026-08-28
- **Live:** https://wilsoninnovations.net/58th-street-customs/
- **Tier:** 2 — showpiece / dark glow
- **Palette:** matte **gunmetal** canvas (`#12151B`) + **custom-paint violet** (`#7C4DFF` / `#B79BFF`)
  + brushed-steel type (`#D9E0E8`).
- **Fonts:** Lacquer (display) + Jost (body), both from Google Fonts.

## Why this palette and this layout

The dark motorcycle lane in the south file is crowded, so this build was deliberately pushed away
from all of its neighbors:

- **No tan** (dans-mobile-v-twin, w81), **no candy red** (jrs-speed-shop, w82), **no gulf teal**
  (gulf-coast-chopperz, w83). Also avoids the rust of twisted-piston, the acid green of
  alley-cat-customs and the amber of psi-customs.
- The violet is **not** ministry-of-ink's violet (w83 tattoo). Theirs is a deep ecclesiastic
  `#6C33C9` sitting on warm near-black with **parchment** type. This one is a brighter, bluer
  candy/automotive violet on a **cool gunmetal** canvas with **steel** type — a paint-booth note,
  not a chapel one. The canvas is also deliberately lighter and cooler than every sibling's
  near-black.
- **Structure** differs from all six neighbors. No marquee ticker, no giant ghost outline display
  type, no numbered process steps, no overlapping stat band, no SVG rating gauge, no avatar-initial
  review cards, no full-bleed photo CTA band, no 3-column tower anywhere.
  - the hero is an **asymmetric photo-left / copy-right editorial split** (DOM order stays
    copy-first so the mobile headline and CTAs land in the first viewport),
  - the aurora blob field is replaced by a **static paint-booth backdrop**: two violet spray
    washes, a masked blueprint hairline grid, and grain — nothing drifts,
  - services run as a **hairline-gap "spec sheet" grid** where the 1px gaps *are* the rules,
  - photo plates use a **cut-corner notch** that carries through to the image itself,
  - and **reviews sit mid-page**, before the build story, instead of the usual
    reviews-then-visit-then-footer tail every sibling shares.

## Lacquer handling

Lacquer is a rough spray/marker display face and is effectively unicase — lowercase renders as
small caps. It is constrained everywhere it appears:

- **Hard floor of ~1.8rem.** Below that its capital **S** grows a vertical stroke and reads as a
  dollar sign. It rendered the brand lockup as "58TH $TREET", so the wordmark was moved to tracked
  Jost and every sub-head (`.sub`) is Jost too. Only h1, h2 and the 4.8 numeral are Lacquer.
- For the same reason, no all-caps proper noun runs in Lacquer. The Visit heading was changed from
  "Princeton Street, Sarasota." (which rendered "$TREET, $ARA$OTA") to "Where to bring it."
- Short strings only, max ~4 words per line; mild **positive** tracking (`.012em`) because a rough
  face needs air, not the negative tracking a clean grotesque wants; line-height 1.02–1.06.
- The H1 uses explicit `<span>` lines so it holds at exactly 2 lines at 390px.
- Only sub-floor exception: the "58" badge in the header — digits carry no ambiguity in this face.

## Facts and sourcing

Everything on the page comes from the Google Business Profile record, re-pulled live from the
Places API on 2026-08-28 and matched on phone + address. No invented facts, no pricing claims,
no fabricated hours.

- Phone **(941) 363-0058** — GBP number, and it matches the phone painted on the shop's own banner
  visible in their photo (`...Customs / ...ustom Builds / ...-363-00...`). Used in all display
  text, `tel:`/`sms:` links and JSON-LD.
- Rating **4.8 from 130 Google reviews** — rendered as a plain stat, never styled as a quote.
- Reviews are **verbatim**, attributed first name + last initial, no dates. Typos and run-on
  punctuation are preserved exactly as posted.
- The four short reviews sit in the 2-column reviews grid; **Sinder B.'s** long account is used
  once only, as the featured quote in the build section, so nothing is duplicated.
- **Diesel Originals** is named *only* inside Sinder B.'s verbatim quote. Our own copy says "a
  design drawn up" and never names or claims the designer.
- The price comparison in that review is left **inside the quote only** — we make no price claim.
- Services listed are each traceable to a review: bagger builds, full overhauls, paint, fitment
  (tail lights relocated / saddlebags added), tires + safety go-through, and finding faults other
  shops missed.
- **Robbie / Rob is not named in our copy.** He is the evidenced builder, but `owner_name` was null
  and ownership is unconfirmed, so only the verbatim reviews name him. No owner-personality section.
- No brand marks appear in our design. Brand names that appear inside verbatim quotes are the
  customers' words. Manufacturer logos visible on customers' bikes in the client's own photos are
  theirs, in their photos.
- An early draft described the shop as "off Fruitville Road"; that could not be verified and was
  **removed** before ship.

## Images

**All shipped photos are the business's own GBP photos** (author attribution "58th Street
Customs"), pulled via the Places API, re-encoded with PIL to ≤350KB, and self-hosted in `img/`.
**No stock photography is used on this site — zero Unsplash images, so cross-site image overlap
is zero.**

| File | Source | Use |
|---|---|---|
| `hero-chopper.jpg` | own GBP photo | hero plate, cropped 4:5 from a near-square original |
| `shop-bagger.jpg` | own GBP photo | build section, 4:5 — the shop's own banner is visible in frame |
| `og.jpg` | own GBP photo | 1200×630 crop of the chopper for the DM link preview |

The mandatory dedup grep was run across `websites/*/index.html`, `websites/*/README.md` and
`templates/*/index.html` before selection and again before commit; no Unsplash ID is used here.

Every photo in the GBP set was inspected individually. Screened and **rejected**:

- one own photo carrying a **third-party motorcycle company's banner** on the shop wall
  (foreign-brand rule) — it also showed an identifiable face and was only 604×453
- one own photo of two wheels: shot off-axis, blurry and only 717×960 — below the showpiece bar
- all six **customer-attributed** photos, including one showing an identifiable face

No GPS, location or timestamp overlays were found on any shipped photo. No license plates are
readable in either shipped image.

## Call items for Wilson

1. **The 0058 nugget.** Their phone ends in **0058** — 58, the same number as the shop name. Easy
   rapport opener on the call.
2. **Hours conflict — confirm.** The manifest free-text note says "Tue–Sat 10:30–5:30", but the
   structured hours field *and* a live Places API pull on 2026-08-28 both return **Mon closed,
   Tue–Sunday 10:30–5:30**. The site ships the structured/API version, including **Sunday open**.
   Worth one question — a shop open seven-minus-one days is unusual.
3. **Confirm the owner.** Reviews call him **Robbie / Rob** and he is clearly the builder, but the
   record carries no owner name, so the site never asserts it. Ask, then we can put his name on it.
4. **The bagger photo we could not use.** A customer posted a photo of what is almost certainly the
   Diesel Originals–designed bagger this shop built — black with flame and skull graphics, big
   front wheel, stretched bags. It is the single strongest image in the whole set and it is
   customer-attributed, so it was left off. **Ask Rob for the original**, plus anything else he has
   of finished builds. Two photos is thin for a shop doing work this good.
5. **No existing website** — confirmed again at build time (the Places record returned no
   `websiteUri` on 2026-08-28). Re-check at call.
6. **Paint.** Reviewers name the paint work repeatedly but the record says nothing about whether
   it is sprayed in-house. Our copy stays vague on purpose — worth asking, because an in-house
   booth is a real selling point and the font on this site is literally named for the trade.
7. **Brand-agnostic angle.** One reviewer thanks them for working on his Victory motorcycles —
   rare, and worth confirming as a differentiator we can say out loud.
8. Sub-5 rating (4.8 × 130): per prep, the API only surfaces top reviews. Eyeball the GBP lows
   before pitching.

## Build notes

- `noindex` + DEMO comment in place; remove both when the site goes live.
- No contact form anywhere — phone, text and directions CTAs only.
- No fixed bottom mobile call bar; the header call button is the persistent affordance
  (icon-only ≤600px, flush right at every width).
- Reviews grid is 2-column on desktop, 1-column on mobile. Never a 3-column tower.
- Scroll reveals are JS-gated (`.js` class on `<html>`) so the page is fully readable with JS off,
  and all motion is disabled under `prefers-reduced-motion`. Both were screenshot-verified.
- Base `img` rule includes `height:auto` so the HTML width/height attributes cannot override the
  CSS box and stretch the photos.
- Longhand padding on every section shell.
- JSON-LD: `MotorcycleRepair` with address, geo, telephone, aggregateRating and opening hours.
- Verified with Edge/puppeteer at 390px, 1366×768 and 1440×900: zero horizontal overflow at every
  width, full hero stack above the fold at both desktop sizes, H1 at exactly 2 lines on mobile.
