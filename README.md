# Raya Automotive and Upfitting — Demo Site

Single-page demo site for **Raya Automotive and Upfitting**, an honest, fair-priced
auto repair shop in the heart of Monterey, CA (master mechanic Juan Raya + small team).
Built as a demo-first sales pitch by Wilson Innovations.

- **Live URL:** https://wilsoninnovations.net/raya-automotive/
  (also served at https://wilsonramstead.github.io/raya-automotive/)
- **Business:** Raya Automotive and Upfitting · 220 Dela Vina Ave, Monterey, CA 93940
- **Rating:** 4.9★ from 35 Google reviews
- **CTA:** Call/text (831) 208-9607 (demo line) — no contact forms
- **Hours:** Mon–Fri 9:00 AM – 5:00 PM · Sat & Sun closed

## Build notes

- Single self-contained `index.html`, inline CSS + minimal JS. Works from `file://`
  and with JS disabled.
- **Fonts:** Stick No Bills (display) + Kantumruy Pro (body), via Google Fonts.
- **Palette:** espresso/coffee dark + copper-rust accent + warm sand/cream (unique
  across the portfolio).
- `noindex` while it's a demo — remove the robots meta when the site goes live.
- og:image / twitter:image use absolute URLs; og:url points at the branded
  wilsoninnovations.net path for the link preview.
- Mobile header: brand wraps ≤2 lines, call CTA stays flush right, icon-only ≤600px.
- LocalBusiness (AutoRepair) JSON-LD with address, hours and aggregate rating.

## Content sourcing

All copy is drawn strictly from the shop's Google listing and public reviews (owner
name Juan Raya, "master mechanic", honest/fair pricing, common-sense fixes, same-day
service, rear main seal repair). No invented emails, license numbers, founding year or
certifications. "Upfitting" appears only as part of the real business name, with a
generic description — reviews did not detail specific upfitting work.

## Images

Unsplash stock (placeholders, swapped for the shop's own photos after sale):

- Hero / og: `photo-1594502184342-2e12f877aa73`
- Honest-work: `photo-1636761358770-009ce3957519`
- Undercarriage detail: `photo-1760317890283-540a468b86f6`
- Interior / care detail: `photo-1599912027667-755b68b4dd3b`
