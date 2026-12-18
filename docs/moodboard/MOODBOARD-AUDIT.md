# Moodboard Audit: izifitness redesign

This audit covers the 5 references in `docs/moodboard/`. For each one it records what to take and what to leave, then sets a single design direction for the new fitness site and maps it to this starter's tokens and components (see `DESIGN.md`).

> These are reference shots, not assets. The brand names in them (Mr L Production / ZenFit, AceTennis, GYROZ, Northstar Active, Padel Social Club) and all their photos and copy belong to someone else. Don't ship any of them.

---

## 1. Reference by reference

### A. `20086d94…jpg`: "Stronger Healthier Happier You" (wellness / yoga)

| | |
|---|---|
| **Mood** | Calm, airy, premium wellness. Soft light grey, frosted glass, one lime-green accent. |
| **Palette** | Off-white/light grey surfaces · near-black text and buttons · lime/olive green (~`#8DB33A`) only on the last word of each headline and on small icons. |
| **Type** | Geometric sans, bold, tight leading, set in 3 stacked lines. The accent color goes on one keyword ("You.", "Plan", "Changes.", "Says", "Today."). |
| **Layout** | Hero: copy on the left, cut-out model on the right inside an arch shape · stats bar in a glass card (500K+ / 98% / 4.9) · program cards in a 4-up row · "Why choose" block with 4 round icon benefits · testimonial carousel · dark full-width CTA banner with a landscape photo · minimal footer. |
| **Details** | Glassmorphism cards, floating "data" chips on the photo (Wellness score 98/100, Flexibility +42%), eyebrow labels with a green dot, pill buttons with an arrow-in-circle, a vertical "Fitness for all" side tab. |
| **Take** | Headline pattern with one accent word. Stats bar. Program cards. Benefit icons. Dark CTA banner. Floating data chips as proof. |
| **Leave** | Heavy blur/glass everywhere (hard on contrast and performance), decorative sparkles, the leaf overlay, the side tab. |

### B. `3d15ecb2…jpg`: "PLAY STRONG." (tennis academy)

| | |
|---|---|
| **Mood** | Editorial and sporty. Bright sky, big condensed type, plenty of white space. |
| **Palette** | Sky blue · white · black · lime (`~#B5E04B`) for numbers and small CTA squares · red shoes as a natural accent in the photo. |
| **Type** | Very tall condensed display face in all caps for the hero and H2 ("BUILDING CHAMPIONS ON AND OFF THE COURT"), small neutral sans for body. |
| **Layout** | Full-bleed hero where the athlete overlaps the headline · section markers in circles (A, B) with a hairline rule · asymmetric photo grid · oversized stat "15 Years of Excellence" in lime · program carousel with blurred side cards. |
| **Take** | Athlete-over-type hero (depth). Lettered section markers with a hairline rule. One giant number as a stat. Asymmetric image grid. |
| **Leave** | Tiny body copy (~11px in the shot), dense two-column paragraphs next to the H2. |

### C. `5f977daf…jpg`: "Performance in Constant Motion" (GYROZ sportswear)

| | |
|---|---|
| **Mood** | Energetic, moody, fashion. Motion blur, grain, orange-to-black gradient. |
| **Palette** | Burnt orange → deep red-orange → near-black (`#05060A`) · white text. |
| **Type** | Rounded geometric sans, medium weight, sentence case. Big but not condensed. |
| **Layout** | Gradient hero with a blurred running silhouette · fanned, rotated portrait cards on black · one-line tagline · large rounded "store" card with Store/New pill tags. |
| **Take** | Motion blur as the visual language for "movement". A fanned photo stack for the community/athletes strip. Big outlined pill CTA. |
| **Leave** | Low-contrast gradient text areas, an all-dark page (hard to read long copy), a shop-first structure (izifitness is not a store). |

### D. `c3595c1a…jpg`: "Move better. Live brighter." (Northstar Active)

| | |
|---|---|
| **Mood** | Friendly, bright, community and lifestyle. The most practical reference for a gym/club site. |
| **Palette** | Royal blue (court photo) · warm orange CTA (`~#FF6A1A`) · white/very light lavender-grey surfaces · black card · a small lime dot as the eyebrow marker. |
| **Type** | Bold sans, sentence case, a period at the end of each headline ("Move better.", "Find your next challenge."). Giant italic "MOVE" set behind the athlete. |
| **Layout** | Bento grid: hero → benefits with category chips (Strength / Court / Recovery) + "Next up: Tuesday 6:30 PM" class card → 2 image cards with an arrow button → dark events list card + activity chart card → testimonial with a photo → footer that repeats the nav and CTA. |
| **Take** | **The overall information architecture.** The "Next up" class card (real schedule data). Category chips. An events list with arrows. Bento cards with rounded corners and a consistent radius. |
| **Leave** | The fake activity chart unless real data backs it. |

### E. `dda4bac4…jpg`: "Motion. Discipline. Result." (Padel Social Club)

| | |
|---|---|
| **Mood** | Dark, premium, high-energy club. Neon lime on night blue/black. |
| **Palette** | Near-black / deep navy · neon lime (`~#D4F53C`) · white. |
| **Type** | Large sans with tight tracking. Three words spread across the hero. Small caps-style labels ("RESERVE A COURT ↗"). |
| **Layout** | Hero with three spread words · marquee strip ("PADEL SOCIAL CLUB" repeating) · full-bleed macro photo with a centered message · coach cards with big stats (9.000h, 700+ students) and "Book a session" · facility section with large lime words on the photo. |
| **Take** | Coach cards with hard numbers. Underlined text CTAs with ↗. A marquee strip as a section break. Facility showcase. |
| **Leave** | Lime text on light photo areas (fails contrast), all-dark long pages, tiny meta text. |

---

## 2. What the 5 have in common

1. **One accent color, used sparingly.** 4 of 5 use a lime/acid green, always on a neutral (white or near-black) base. Orange is the alternative energetic accent (C, D).
2. **Big, short headlines.** 2–4 words per line, a period at the end, one keyword highlighted. Copy is about outcomes ("Stronger", "Move better", "Result"), not features.
3. **The athlete is the hero.** Real people in motion, cut out or overlapping the type. No stock "smiling at a laptop".
4. **Proof as numbers.** Members, rating, years, coach hours, calories. Shown big, with a small label.
5. **Rounded cards / bento grid.** Large radius (~20–28px), soft shadow or glass, an arrow-in-circle affordance.
6. **Pill buttons with an arrow.** Primary filled (black, orange or lime), secondary outlined or a text link.
7. **Eyebrow labels.** Small caps text with a dot or letter marker above each H2.
8. **Same page skeleton:** Hero → proof/stats → programs → why us / benefits → coaches or community → testimonials → CTA banner → footer.

## 3. Where they disagree (decide these)

| Decision | Option 1 | Option 2 | Recommendation |
|---|---|---|---|
| Base theme | Light (A, B, D) | Dark (C, E) | **Light base with one dark band** (the CTA and/or coaches section). Long pages stay readable, and the dark band gives the energy of E. |
| Accent | Lime green (A, B, E) | Orange (C, D) | **Lime** as the brand accent, used on dark or as fills behind black text. Lime text on white fails contrast. See §4. |
| Display type | Condensed all caps (B) | Bold geometric sentence case (A, D) | **Bold geometric sentence case** for headings, with **one** optional condensed display word in the hero only. |
| Effects | Glass + blur (A) | Motion blur + grain (C) | Use **neither as a system**. At most one motion-blur photo in the hero. Glass only on the floating stat chips. |

---

## 4. Proposed direction: "Bright, kinetic, honest"

A light, confident club site: lots of white, real athletes in motion, one sharp lime accent, near-black for weight. Friendly like D, with the type confidence of A and the club energy of E in one dark section.

### Color → starter tokens (`src/styles/global.css`)

| Role | Value (starting point) | Token |
|---|---|---|
| Brand accent | Lime `#C6F432` (≈ `oklch(91% 0.21 125)`) | `--color-brand-400/500`. Generate the full 50–950 scale from it. |
| Accent for text on white | Dark olive `#4D6B0F` (≈ brand-700/800) | `brand-700`. Passes AA on white. Use this for the highlighted keyword in headings. |
| Ink / primary buttons | `#0B0D10` | `neutral-950` |
| Surfaces | `#FFFFFF`, `#F4F5F2` | `white`, `neutral-50` (a slightly warm/green-grey neutral fits better than slate) |
| Dark band | `#0B0D10` with lime highlights | `neutral-950` + `brand-400` |
| Optional secondary | Orange `#FF6A1A` for "live"/schedule states only | Not a token yet. Add it only if the client approves; otherwise use `warning-*`. |

Contrast rules (from `DESIGN.md`):
- Lime (`brand-400/500`) is **never** text on white. It works as a fill behind `neutral-950` text, or as text/icons on `neutral-900/950`.
- Text over photos sits on a scrim or in a solid card, never directly on a busy image (problem in B, C and E).

### Typography

- Keep **Plus Jakarta Sans** (already loaded). Its extrabold weight is close to refs A and D. No new font is needed for v1.
- Optional hero display word in a condensed face (for example *Anton* or *Oswald*) for the B/D "MOVE" effect. One word, hero only, `aria-hidden` if decorative.
- Headline pattern: 2–3 short lines, end with a period, accent the last keyword in `brand-700` (light) or `brand-400` (dark).
- Body copy at least 16px. Several references use 11–13px body text. Don't copy that.

### Shape & motion

- Card radius ~24px (`rounded-3xl`), buttons fully rounded (`rounded-full`).
- Arrow-in-circle on clickable cards; `↗` on outbound text links.
- Motion: subtle hover lift on cards, marquee strip (respect `prefers-reduced-motion`), no parallax glass.

---

## 5. Page plan → existing sections

| # | Block (from refs) | Starter section | Gap / work needed |
|---|---|---|---|
| 1 | Hero: headline + athlete photo + 2 CTAs + floating stat chip (A, D) | `HeroSection` | Needs an image variant with an athlete overlapping the type, plus an optional stat chip. |
| 2 | Stats bar: members / rating / years (A, B) | `StatsSection` + `StatItem` | Restyle as one rounded card. Data must be real. |
| 3 | Programs: 4 cards with photo, title, one line, arrow (A, D) | `ServicesSection` / `FeaturesSection` | Needs an image-card variant on `Card`. |
| 4 | Class schedule "Next up" + category chips (D) | none | **New section** (`npm run make:section schedule`). This is the most useful idea in the set for a gym. |
| 5 | Why us: 4 benefit icons (A) | `FeaturesSection` | Fits as is. |
| 6 | Coaches with hard numbers + "Book a session" (E) | `CaseStudiesSection` (closest) | Probably a **new `coaches` section**, dark band. |
| 7 | Membership plans | `PricingSection` | Not in the moodboard. Style it with the card rules above. |
| 8 | Testimonials carousel with photo (A, D) | `TestimonialsSection` | Add a photo. Keep the carousel keyboard-accessible, or use a static grid. |
| 9 | Dark CTA banner with a photo (A) | `CtaSection` | Add a background-image variant with a scrim. |
| 10 | Marquee strip between sections (E) | none | Optional, decorative. Low priority. |

Any new variants go on the atoms (`Button`, `Card`, `Heading`) per `DESIGN.md` §1.2, not hand-written in the sections.

---

## 6. Don'ts (seen in the moodboard, don't repeat)

- Lime or white text on light or busy photo areas (B, C, E).
- Body or meta text below 14px (B, E).
- Fake metrics, charts and reviews ("500K+", "Wellness score 98", the "2,640 calories" chart). Use the client's real numbers or leave the block out.
- AI-looking stock: the same model in every shot, perfect studio cut-outs only (A). Shoot or license real members and coaches of the gym.
- Glass and blur stacked on every card (A): poor contrast, poor performance on mid-range phones.
- All-dark long pages (C, E).
- More than 2 accent colors.

## 7. Open questions for the client

1. Who is the primary audience: gym members, class-based studio, personal training, or an app? (This decides between the D-style club layout and the A-style wellness layout.)
2. Do they have an existing logo or brand color we must keep? (It may replace lime.)
3. Which real numbers can we publish (members, coaches, years, rating)?
4. Is there a live class schedule or booking system to link to "Next up" and "Book a session"?
5. Can we get real photography of their space, coaches and members?
