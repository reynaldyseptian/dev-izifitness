# Product

<!-- impeccable:product-schema 1 -->

What IZI Fitness Tiel is, who the website is for, and what it has to do. This file holds no visual decisions. Those live in `DESIGN.md` (system) and `docs/moodboard/MOODBOARD-AUDIT.md` (direction). Images are listed in `docs/IMAGE-BRIEF.md`.

Sources: client briefing (2026-12), the current site https://www.izifitness.nl/ (crawled 2026-12-18), and local competitors body-dynamics.nl and sportschoolbushido.nl.

## Platform

web

## Users

1. **Price-conscious locals in Tiel (primary).** Adults who want a good gym without paying for classes, saunas or a "club" they won't use. They compare monthly prices on their phone and decide fast. Many have tried or left another gym in town.
2. **Eastern European residents (large share of members).** Many are Polish-speaking and work shifts in logistics, agriculture or production around Tiel. They need the price, the contract terms and the 24/7 access to be clear in Polish or English, and they often train at off-hours.
3. **Shift workers and early or late trainers.** People whose schedule doesn't fit staffed hours and pick a gym because it is open 24/7.
4. **People who want guidance (secondary).** Beginners and people losing weight who look for a personal coach, a personal trainer, small group training, or physio. These visitors land on the service pages, often from search.

What they all want to know in the first screen: **how much per month, when it's open, where it is, and how to join.**

## Product Purpose

The website must turn visitors into members. In order of priority:

1. **Online sign-up** (`/inschrijven`): choose a membership and sign up with SEPA direct debit.
2. **Free trial** (`/gratis-proefles`): book a date and time slot.
3. **Contact or info request** (form, phone).

It also has to support the gym's renovation: when the interior becomes cooler and more modern, the site is the first place people see the new IZI.

Success = more sign-ups and trial bookings per visit, fewer phone and desk questions about prices and hours, and visible use of the EN and PL versions.

## Positioning

**Affordable without compromise.** Cheap and good are not opposites at IZI.

The site must lead with three points, everywhere:

1. **The most affordable gym in Tiel.** See the claim warning below.
2. **Open 24/7**, every day of the year.
3. **High-quality equipment** on the level of the more expensive gyms in the area.

Compared with local competitors:

| | IZI Fitness | Body-Dynamics | Sportschool Bushido |
|---|---|---|---|
| Pitch | Affordable, 24/7, good equipment | Family gym since 1999, personal guidance, classes | Martial arts + fitness since 1972, community |
| 24/7 | Yes | Only at one location (Gijsbert Stoutweg 7a) | No (06:00–23:00 weekdays, until 17:00 weekends) |
| Languages | NL only (today) | NL only | NL + EN |
| Price display | Per month | Amounts with no "per month", no terms shown | Per 4 weeks |

Gaps IZI can own: the **clearest pricing in town** (per month, all terms and fees visible), the **only gym with a Polish version**, and 24/7 as a core promise rather than a footnote.

> **Claim check before launch.** Body-Dynamics' Basic Club lists "2 jaar €18,95", below IZI's cheapest plan (€22,95 per month on a 2-year contract). If that is a monthly price, "the most affordable gym in Tiel" is not true as written, and an unprovable claim can break Dutch advertising rules (Reclamecode). The client must confirm one of these before launch:
> - the claim holds (for example, IZI is cheapest for 24/7 unlimited access), or
> - the wording becomes "one of the most affordable", or
> - IZI changes its prices.
>
> The homepage of the current site also says "vanaf € 19,95 per maand", but no membership costs € 19,95. Confirm the real starting price.

## Operating Context

- **Mobile first.** Most visitors arrive on a phone, from Google ("sportschool Tiel", "fitness Tiel 24 uur") or Facebook.
- **Three languages:** Dutch (default), English, Polish. Every page, the price table, the sign-up flow and the forms. A visitor should never land on a Polish page and then hit a Dutch-only form.
- **The decision happens on the price page.** Visitors compare IZI with Body-Dynamics and Bushido in other tabs. Prices, contract length, sign-up fee and cancellation terms must be readable in one glance.
- **The gym is often unstaffed.** Staffed hours are Mon–Fri 09:00–12:00 and 16:00–21:00, Sat and Sun 09:00–13:00. The site has to answer questions the desk would normally answer (how access works, house rules, what to bring).

## Capabilities and Constraints

**Facts the site must show (from the current site):**

- Address: Gijsbert Stoutweg 6, 4005 LE Tiel
- Phone: 0344 - 62 51 69 · Email: tiel@izifitness.nl (the cookie policy uses info@izifitness.nl, so confirm which one to show)
- Open 24 hours a day, 7 days a week. Staffed hours as listed above.
- Facebook: https://www.facebook.com/IZIFitness

**Memberships (all unlimited, 24/7):**

| Membership | Price | Terms |
|---|---|---|
| 2 jaar onbeperkt | € 22,95 per month | After 2 years, cancel monthly |
| 1 jaar onbeperkt | € 29,95 per month | After 1 year, cancel monthly |
| 1 jaar onbeperkt (paid yearly) | € 329,95 per year | After 1 year, cancel monthly |
| Flex onbeperkt | € 36,00 per month | Minimum 3 months, then cancel monthly |

One-time sign-up fee: € 25,00. Payment: SEPA direct debit.

**Services:** personal coach, personal trainer, small group personal training (4–6 people), virtual spinning (any time, on a big screen), physiotherapy (an independent practice in the gym, no GP referral needed, free 15-minute walk-in consult), weight-loss guidance. Some branches have sunbeds; confirm whether Tiel does. No prices are published for these services.

**Second location:** IZI Fitness Duiven ('t Holland 33, 6921 GX Duiven, 0316 - 84 03 15) has its own site, izifitnessduiven.nl. This project covers **Tiel only**. Duiven gets a link, not pages.

**Technical (this repository):**

- Astro static site, content in Keystatic (Git-backed JSON), no database. See `AGENTS.md`.
- Multilingual NL/EN/PL is **not built into the starter yet**. It needs i18n routing (`/`, `/en/`, `/pl/`), translated content and `hreflang` tags.
- **Sign-up collects IBANs and personal data.** It must not be built as a plain form endpoint in this repo without a decision on where the data goes: the gym's member software, a payment provider, or the current izifitness.nl back end. This is open (see below).
- The trial booking needs live time slots. It has to connect to whatever system serves the current `/gratis-proefles`.

**Terminology:** use *lidmaatschap* / *membership* / *karnet* consistently, and *inschrijfkosten* / *sign-up fee* / *opłata wpisowa*. Write prices as "€ 22,95 per maand" in NL, "€22.95 per month" in EN and "22,95 € miesięcznie" in PL.

## Brand Commitments

- Name: **IZI Fitness** (the logo and wordmark from the current site stay unless the client says otherwise).
- 24/7 is part of the brand line on every page today: "Sportschool IZI Fitness Tiel - 24/7 geopend". Keep it prominent.
- The direction is **modern, bold, energetic, trendy**, matching the planned interior renovation. The site must stand out from the local competitors, not copy them.
- Tone: direct, confident and friendly. Short sentences. No fitness clichés ("unleash your potential"), no shaming. Plain words that read well when translated to Polish.

## Evidence on Hand

What we can prove today:

- The exact membership prices and terms (above).
- 24/7 opening hours.
- An in-house physiotherapy practice with a free walk-in consult.
- 9 photos of the current gym (`/rondleiding`). These show the pre-renovation interior. See `docs/IMAGE-BRIEF.md`.

What we do **not** have yet (ask the client; don't invent):

- Number of members, floor area (m²), number of machines, equipment brands
- Google rating and real reviews
- Names and photos of coaches and trainers
- Year founded
- Photos of the renovated interior

The competitors show numbers like these (Body-Dynamics: 1000+ members, 75+ machines; Bushido: 700 m², Hammer Strength). Without them, IZI's "equipment on the level of the expensive gyms" claim has no proof.

## Product Principles

1. **Price first, always visible.** The monthly price and "24/7" should be reachable from every page within one tap. No "call for prices".
2. **Every term on the table.** Contract length, sign-up fee and cancellation rules sit next to the price, never hidden in a PDF. Clear terms are how IZI wins against the competitors.
3. **Prove "no compromise".** Show the equipment, the space and the numbers. Don't just say "high quality".
4. **Three languages, one experience.** Polish and English visitors get the full path, including sign-up, not just a translated homepage.
5. **Fast and light on a phone.** A visitor on mobile data must see the price and the join button quickly.

## Accessibility & Inclusion

- WCAG 2.1 AA: contrast, keyboard use, visible focus, labelled form fields. The sign-up and trial forms matter most.
- `lang` attribute set per language, and `hreflang` links between the NL, EN and PL versions.
- Translations done or checked by a native speaker, especially Polish legal text (terms, SEPA consent, privacy).
- No gender or body-shaming language. Photos should show a realistic mix of ages, body types and backgrounds that matches the members.

## Open Questions

1. Is "the most affordable gym in Tiel" provable? (See the claim check above.)
2. What is the real starting price: € 19,95 or € 22,95?
3. Where should sign-up and trial-booking data go: member software, the existing back end, or a new provider?
4. Do the memberships apply to Tiel only, or to Duiven too?
5. Which numbers, reviews, equipment brands and trainer profiles can we publish?
6. When will the renovation be done, and can we photograph the new interior before launch?
7. Who writes or checks the EN and PL translations?
