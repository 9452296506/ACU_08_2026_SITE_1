# Changelog — BIONETIC Landing Page 1 (Natural / Premium)

Prepared for **ACURELLA LIMITED** (CY10378872I). Versioning follows [Semantic Versioning](https://semver.org/) (`MAJOR.MINOR.PATCH`).

---

## [1.1.0] — 2026-08-24

Editorial redesign of the page to a fashion-magazine visual language, per client art direction. Content, copy, forms and functionality unchanged.

### Changed
- Hero rebuilt as a full-bleed photograph with a giant lowercase serif wordmark ("bionetic") over it and an editorial intro deck below
- Navigation restyled as a floating translucent pill bar over the hero (solidifies on scroll)
- New muted editorial palette (warm greige + olive) replacing the previous ivory/sage look
- Boxed cards replaced by hairline rules: formula as a numbered 8-item index, mechanism/ritual as numbered editorial lists, audience/precautions as divided columns, FAQ as a hairline accordion
- Product section rebuilt as a magazine-style spread (tilted pack shot, spec sheet with small-caps labels)
- Reviews rebuilt as an oversized featured quote plus an editorial grid with customer photos
- Authenticity section restyled as a dark-olive panel; footer now carries an oversized ghost wordmark
- Letterspaced small-caps micro-labels and numbered section markers (01–10) throughout

---

## [1.0.0] — 2026-08-22

First delivery of the natural/premium landing page for the BIONETIC hair spray (Spanish-speaking market), built to the agreed brief — the first of three pages in this order.

### Added
- Clean, natural, premium single-page design (warm ivory + sage green + gold accent; Fraunces + Manrope), editorial "problem → formula → ritual" sales structure
- Full section set: hero, trust strip, problem ("El punto de partida") with daily-aggressors gallery, formula (8 active-ingredient cards), "Cómo actúa" mechanism, product card, results, 5-step "Modo de empleo", audience + precautions cards, reviews with customer photos (featured + grid), authenticity ("Solo original") section, order section, FAQ, contact and newsletter
- **Order form (Name + Phone)** with client-side validation, privacy consent and a documented lead-submission integration point (`LEAD_ENDPOINT` / `submitLead()` in `js/main.js`, `source: "landing-es-natural"`)
- Cart drawer with `localStorage` persistence and a checkout demo modal
- Working navigation, buttons, FAQ accordion, live search and cookie notice with consent
- Fullscreen legal pages: Privacidad, Términos, Envíos, Devoluciones, Cookies
- Dedicated precautions card and FAQ entry ("Precauciones de uso")
- Fully responsive layout for desktop, tablet and mobile (breakpoints 1200 / 900 / 620 / 400 px)
- SEO meta tags, Open Graph tags, JSON-LD `Product` data and favicon
- Spanish marketing copy aligned with EU cosmetics advertising rules; transparent single price

### Notes
- Company data, contact details and legal texts are placeholders to be finalised by ACURELLA LIMITED before publication.
- `LEAD_ENDPOINT` must be set to the client's lead-submission URL to activate live order submissions.

---

**Engagement timeline**

| Milestone | Date |
|---|---|
| Order agreed / work started | 2026-08-17 |
| Development | 2026-08-17 → 2026-08-24 |
| Delivery of Landing Page 1 | 2026-08-24 |
