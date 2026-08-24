# Delivery Note — BIONETIC Landing Pages (Spanish market)

**Client:** ACURELLA LIMITED (Reg. no. CY10378872I)
**Project:** Three Spanish landing pages for the BIONETIC hair spray, under the existing agreement
**This document covers:** the overall delivery, focused on **Landing Page 1 (Natural / Premium)** in this folder. Landing Pages 2 and 3 are delivered in `../2/` and `../3/` with their own notes.

## Scope (as agreed)

Three static landing pages for the Spanish-speaking market, promoting the same product with a clearly different design, layout and sales structure — not just different colours or images:

- **Page 1 — Clean / natural / premium** (this folder): fashion-editorial aesthetic, empathetic narrative (problem → formula → ritual), refined product presentation.
- **Page 2 — Sales-focused** (`../2/`): soft organic e-commerce design with stronger offers and call-to-action sections — launch-offer banner, promo marquee and three-tier pack pricing.
- **Page 3 — Conversion-focused** (`../3/`): botanical framed-canvas design with a different product presentation (arch pack cards, ingredient index rows) and a conversion-first structure — packs after the hero, "order in 3 steps", cash-on-delivery flow and repeated CTAs.

Each page includes product information, benefits, ingredients, instructions for use, target audience, precautions, customer reviews, FAQ and an order section, with working forms placed in conversion sections.

## Timeline

| Milestone | Date |
|---|---|
| Order agreed / work started | 17 August 2026 |
| Development — Landing Page 1 | 17 – 24 August 2026 |
| Delivery — Landing Page 1 | 24 August 2026 |

## Technical requirements — status

| Requirement | Status |
|---|---|
| Static site (HTML5, CSS, JavaScript) | ✅ |
| Responsive for desktop, tablet and mobile | ✅ |
| Working navigation, buttons, FAQ and cookie notice | ✅ |
| Order/request form with "Name" and "Phone number" | ✅ Order form in `#pedido`, plus contact and newsletter forms |
| Form validation | ✅ |
| Connection to the lead-submission method | ✅ Integration point ready (`LEAD_ENDPOINT` in `js/main.js`); set the client's URL to activate |
| Each landing page in a separate folder with all files, images and scripts | ✅ (`/1`, `/2`, `/3`) |

## Delivered components (this folder)

- `index.html` — main document (Spanish, es-ES)
- `css/` — `base.css`, `components.css`, `sections.css`
- `js/` — `cart.js`, `ui.js`, `main.js`
- `images/` — all page imagery
- `README.md`, `CHANGELOG.md`, `DELIVERY.md`

## Handover package (all three pages)

| Deliverable | Notes |
|---|---|
| Full source code | Included in `/1`, `/2` and `/3` |
| GitHub repository access | Granted to the client on request |
| Downloadable archive (all three pages) | Provided with the final delivery |
| Upload instructions | See "Deployment / upload instructions" in each `README.md` |
| Desktop & mobile screenshots | Provided with the delivery for each page |

## Connecting the lead form

The order form posts `{ name, phone, product, source }` as JSON to the URL configured in `LEAD_ENDPOINT` (`js/main.js`). The `source` value for this page is `"landing-es-natural"`, so leads from each of the three pages can be told apart. Provide the endpoint of your lead-submission method and set this value; until then the form validates and confirms without sending, which is safe for review.

## Notes for go-live

Company data, contact details, VAT/registration and legal texts are placeholders and should be finalised by ACURELLA LIMITED. Marketing copy is written to align with EU cosmetics advertising rules (Regulation (EC) No 1223/2009 and Regulation (EU) No 655/2013); final responsibility for compliance rests with the client.

## Acceptance

Within the agreed scope, Landing Page 1 is **delivered and ready for review**. Landing Pages 2 and 3 follow in their own folders. Further changes are handled as a separate engagement.

---

Prepared for ACURELLA LIMITED · Developer: Oleh · 24 August 2026
