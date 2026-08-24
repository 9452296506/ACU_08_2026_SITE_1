# BIONETIC — Landing Page 1 (Natural / Premium)

Marketing landing page for **BIONETIC**, a cosmetic biocomplex spray for hair and scalp care, produced for **ACURELLA LIMITED** (Reg. no. CY10378872I) for the Spanish-speaking market.

This is the **first of three landing pages** delivered under the existing agreement. All three promote the same product with a **deliberately different design, layout and sales structure**. This page is the **clean, natural and premium variant**: a fashion-editorial design (warm greige + muted olive, oversized serif typography over full-bleed photography, floating pill navigation, hairline dividers and numbered sections) with an empathetic "problem → formula → ritual" narrative. Page 2 (`../2/`) and page 3 (`../3/`) use different creative approaches.

| | |
|---|---|
| **Client** | ACURELLA LIMITED — CY10378872I |
| **Product** | BIONETIC — spray biocomplejo para el cabello · 50 ml |
| **Market / language** | Spain / Spanish-speaking market · Spanish (es-ES) |
| **Type** | Static, single-page marketing landing page |
| **Variant** | Clean / natural / premium (editorial, greige + muted olive) |

## Design concept

A high-end fashion-editorial layout inspired by contemporary beauty branding: a full-bleed hero photograph with a giant lowercase serif wordmark over it, a floating pill navigation bar, warm greige surfaces with muted olive accents, hairline rules instead of boxed cards, letterspaced small-caps micro-labels, numbered sections (01–10), arch-shaped image masks, a "ghost" display word behind the ritual section and an expressive serif (Fraunces) paired with a quiet sans (Manrope). The sales structure is empathetic and editorial: it starts from the visitor's problem (excess hair fall, weak hair), introduces the natural formula as a numbered index and how it works, presents the product as a magazine-style spread, the results and the daily ritual, and closes with UGC-style customer reviews, an authenticity ("only original") panel, the order form and FAQ.

## Content coverage

Every content area requested in the brief is included:

| Requested content | Where it lives |
|---|---|
| Product information | Hero, product card ("El producto") |
| Benefits | Hero bullets, "Cómo actúa", "Resultados" |
| Ingredients | "La fórmula" — 8 active-ingredient cards |
| Instructions for use | "Modo de empleo" — 5-step ritual |
| Target audience | "¿Para quién es?" card + hero / product card |
| Precautions | "Precauciones de uso" card + FAQ + footer cosmetic notice |
| Customer reviews | "Opiniones" — featured review + 6 reviews with customer photos |
| FAQ | Accordion FAQ (8 questions) |
| Order section | "Pedido" order form + cart drawer / checkout |

## Order form & lead integration

The **order form** (`#pedido`) captures **Name** and **Phone number** with client-side validation and a privacy-consent checkbox, exactly as specified.

Submissions are routed through a single, documented integration point in `js/main.js`:

```js
var LEAD_ENDPOINT = ''; // ACURELLA lead-submission endpoint
function submitLead(payload) { /* POSTs { name, phone, product, source } as JSON */ }
```

Set `LEAD_ENDPOINT` to the URL of your lead-submission method. While it is empty, the form validates and shows the success state without sending data (safe for review). Once set, each valid submission is `POST`ed as JSON (`name`, `phone`, `product`, `source: "landing-es-natural"`).

## Features

- Sticky header, announcement bar, search, account and cart drawer
- Mobile burger menu (close via X, overlay and ESC)
- Cart drawer with quantity controls and `localStorage` persistence; checkout demo modal
- Order form (Name + Phone) with validation and lead-submission hook
- FAQ accordion, live search, cookie notice with consent, fullscreen policy pages
- Contact and newsletter forms with client-side validation

## Responsive

Fully responsive for **desktop, tablet and mobile**, with breakpoints at 1200 / 900 / 620 / 400 px. Layouts collapse to a single column, navigation becomes a slide-in menu, and there is no horizontal scroll.

## Tech stack

Static site — **HTML5, CSS3, vanilla JavaScript**. No frameworks, no build step, no backend. Modular CSS (`base`, `components`, `sections`) and JavaScript (`cart`, `ui`, `main`). Google Fonts and Font Awesome via CDN.

## Project structure

```
1/
├── index.html
├── css/   (base.css, components.css, sections.css)
├── js/    (cart.js, ui.js, main.js)
├── images/
├── README.md
├── CHANGELOG.md
└── DELIVERY.md
```

## Deployment / upload instructions

The site is fully static.

1. Upload the entire `1/` folder to your web host (document root or a subfolder).
2. Ensure `index.html` is served as the default document.
3. In `js/main.js`, set `LEAD_ENDPOINT` to your lead-submission URL to activate order submissions.
4. Review and finalise the legal/company placeholders (privacy, terms, company data) before going live.

Compatible with any standard hosting (Apache, Nginx) and static hosts (Netlify, Vercel, GitHub Pages, Cloudflare Pages). The page also runs locally by opening `index.html`.

## Compliance & content note

Marketing copy and legal pages are written to align with EU cosmetics advertising rules (Regulation (EC) No 1223/2009 and Regulation (EU) No 655/2013): cosmetic claims are cautious and substantiable ("helps care for", "appearance of"), the price is shown as a single transparent figure, and precautions plus a cosmetic notice are included. Company data, contact details and legal texts are placeholders and should be finalised by ACURELLA LIMITED before publication.

---

Prepared for ACURELLA LIMITED · Developer: Oleh
