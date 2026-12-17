# Checkout.com — Website Design Reference

A design reference for the **Checkout.com** marketing site, capturing its brand
foundation, visual language, layout system, and content architecture.

> **Source & method:** Extracted from the live homepage at `https://www.checkout.com/`
> on 2026-12-17. Colors, fonts, copy, and structure were pulled directly from the
> page's HTML, inline SVG (logo), and asset references. The site is built on
> **Webflow**; its canonical design tokens live in an external stylesheet
> (`checkout-x-flow-ninja-rebrand…min.css`). Class-name prefixes such as `rb-` and
> `rb-25-` indicate a **2025 rebrand** ("rb" = rebrand). Where a value lives only in
> the external CSS and could not be read, it is flagged as *(not captured — in CSS)*.

---

## 1. Brand foundation

| Attribute | Value |
|---|---|
| Company | Checkout.com — global digital payments / payment processing platform |
| Page title | *Payment services to power your performance \| Checkout.com* |
| Meta description | *Boost your acceptance rate, cut processing costs, fight fraud, and create extraordinary customer experiences with Checkout.com's payment solutions.* |
| Hero tagline | **"where the world checks out"** |
| Positioning line | **"Built for performance. Modular by design."** |
| Core promise | Performance — higher acceptance, lower cost, fraud protection, better customer experience |

**Brand idea.** The brand is built around a double meaning in its own name: *checkout*
as the moment of payment and "where the world checks out" as the place commerce
happens. Messaging is performance-led and enterprise-grade, pairing confidence
("Scale you can trust") with a builder/developer sensibility ("Here to help you
build what comes next", "Modular by design").

---

## 2. Logo & wordmark

- The logo is a **"Checkout.com" wordmark**, delivered as inline **SVG** in both the
  header and the footer (so it stays crisp at any size and in any theme).
- Wordmark lettering: charcoal **`#272932`**.
- Accent mark within the logo: brand blue **`#006CFF`** (a small colored element /
  dot against the charcoal lettering).
- Rendered as vector paths — no raster logo file on the homepage.

**Usage:** charcoal wordmark on light backgrounds; expect an inverted (white)
wordmark on the dark navy sections. Keep clear space around the mark and preserve
the blue accent.

---

## 3. Color palette

Hex values below were read from the homepage markup and the inline logo SVG. The
palette is a **high-contrast, blue-on-ink** system: a single vivid blue for action,
near-black charcoals for text and dark surfaces, a neutral gray ramp, and white.

### Primary

| Swatch role | Hex | Notes |
|---|---|---|
| **Brand / action blue** | `#186AFF` | Primary CTAs, links, interactive accents (most-used UI blue). |
| **Logo accent blue** | `#006CFF` | Blue element inside the logo; a near-identical variant of the brand blue. |
| **Blue (variant)** | `#3368F6` | Secondary blue seen in markup (e.g. gradients / illustration). |

> The three blues are perceptually very close (all ≈ `rgb(0–51, 104–108, 246–255)`).
> Treat **`#186AFF`** as the canonical interactive blue unless the external CSS token
> says otherwise.

### Ink & dark surfaces

| Swatch role | Hex | Notes |
|---|---|---|
| **Charcoal / wordmark ink** | `#272932` | Logo lettering, strong headings. |
| **Body black** | `#181818` | The most frequently used text color. |
| **Deep navy** | `#050B18` | Dark section backgrounds (near-black blue). |
| Dark grays | `#1B1B1B`, `#252525`, `#2C2C2C` | Alternate dark fills. |

### Neutrals

| Swatch role | Hex | Notes |
|---|---|---|
| **Secondary text** | `#5C5B61` | Muted body copy, captions. |
| **Muted** | `#938F95` | Tertiary text / icons. |
| **Light neutral** | `#B4AFB6` | Borders, disabled, faint UI. |
| **Light neutral** | `#C6C1C1` | Dividers, subtle surfaces. |
| **Base** | `#FFFFFF` | Primary page background. |

**Application pattern:** white base → black/charcoal text → blue for anything
clickable or emphasized → occasional full-bleed deep-navy sections for contrast and
product spotlights.

*(Full semantic token names, hover/active states, and gradients are defined in the
external Webflow stylesheet — not captured here.)*

---

## 4. Typography

| Attribute | Value |
|---|---|
| Primary typeface | **Inter** |
| Weights loaded | 400 (Regular), 500 (Medium), 700 (Bold) |
| Delivery | Self-hosted **WOFF2** (Latin subset), preloaded via the Webflow CDN |
| Fallback stack | `-apple-system, BlinkMacSystemFont, …` (system-UI fallback) |

**Hierarchy (observed):**

- **Display / hero** — oversized, tightly set; the hero renders *"where / the world /
  checks out"* as a stacked, large-scale statement.
- **Section headings (H2)** — bold, concise statements (e.g. *"Scale you can trust"*).
- **Eyebrow labels** — short **UPPERCASE** labels above features (e.g. *"INTELLIGENT
  ACCEPTANCE"*).
- **Card titles (H3)** — article/resource titles in medium/bold Inter.
- **Body** — Inter Regular, generous measure, muted secondary color for support text.

Inter gives the brand a clean, neutral, highly legible modern-fintech voice.
*(Exact size/line-height scale lives in the external CSS — not captured here.)*

---

## 5. Page layout & section architecture

The homepage is a long, modular scroll. Sections, in order:

1. **Promo / announcement banner** (top) — rotating links such as *"Visit the hub"*
   (Peak Season) and *"Read the guide"*; supports A/B-tested variants.
2. **Global navigation** — logo, mega-menu, audience toggle, sign-in + contact CTAs.
3. **Hero** — *"where the world checks out"* over a background **video**
   (Pause / Unmute controls present).
4. **"Built for performance. Modular by design."** — product/modularity overview.
5. **"INTELLIGENT ACCEPTANCE"** — flagship product spotlight (eyebrow + *"Learn more"*).
6. **"Explore the Checkout.com Peak Season dashboard"** — seasonal campaign module
   (*"Visit the hub"*).
7. **"Here to help you build what comes next"** — developer/partnership narrative.
8. **"Scale you can trust"** — trust, reliability, scale (stats / customer proof).
9. **"Ready to push your performance?"** — primary conversion / CTA band.
10. **"Latest articles"** — blog carousel (My Path in Payments, Wero, AI in Finance…).
11. **"Popular resources"** — featured content (2025 Annual Letter, Agentic commerce…).
12. **"Developer resources"** — *Get started · Use the dashboard · Payments*.
13. **"Frequently asked questions"** — accordion FAQ.
14. **Footer** — full site information architecture (see §9).

**Layout traits:** full-width modular bands, alternating light/dark backgrounds,
card grids and horizontal carousels for content, and a strong, repeated conversion
CTA. Heavy emphasis on fresh editorial/resource content near the page bottom.

---

## 6. Navigation

- **Audience toggle:** **Business** / **Personal** (`/` vs. `/for-consumers`) — the
  site personalizes by visitor type ("remember-me" behavior).
- **Products mega-menu:** Accept Online · Mobile SDK · Plugins · Acquiring · Issuing ·
  Payouts · Disputes · Vault · Crypto — each with a one-line descriptor
  (e.g. *"Mobile SDK — Build native mobile checkouts"*).
- **Header CTAs:**
  - **Sign in** — ghost/transparent button → `identity.checkout.com`.
  - **Get in touch** — solid primary button → `/contact-us`.
- **Localization:** 9 locales — Global (English), France (Français), Germany
  (Deutsch), Spain (Español), Italy (Italiano), UAE (العربية), Portugal (Português),
  China (中文), Japan (日本語).

---

## 7. Components & UI patterns

| Component | Class / evidence | Notes |
|---|---|---|
| **Primary button** | `rb-button` | Solid brand-blue CTA (e.g. "Get in touch"). |
| **Ghost button** | `rb-button-transparent` | Transparent/outline (e.g. "Sign in"). |
| **Text link + arrow** | `rb-pointer-arrow-right` | "Learn more" style directional links. |
| **Announcement banner** | `new-top-banner-link`, `ab-test-banner-link` | Dismissible top bar; A/B tested. |
| **Audience toggle** | `remember-me-banner-button` | Business / Personal switch. |
| **Mega-menu item** | `nav-dd-link products` | Title + descriptor dropdown rows. |
| **Content cards / carousels** | — | Article & resource grids and sliders. |
| **FAQ accordion** | — | Expandable Q&A. |
| **Language selector** | `rb-language-item` | Locale dropdown. |
| **Footer links** | `rb-footer-link-item`, `rb-mini-footer-link` | Multi-column IA + legal row. |
| **Social icons** | `rb-social-icons-item` | Facebook, etc. |

> The `rb-` / `rb-25-` prefix denotes the **2025 rebrand** design system; component
> styling is governed by the external Webflow stylesheet.

---

## 8. Imagery, motion & voice

**Imagery / motion**
- **Background video** in the hero (autoplay with Pause / Unmute controls).
- Inline **SVG** for logo and icons (theme- and resolution-independent).
- Editorial thumbnails for articles/resources; expect customer logos and product UI
  shots in the trust/product bands.
- Social share image: `…_website-thumbnail.jpg`.

**Voice & tone** — confident, performance-driven, concise, builder-friendly.
Verbatim examples:

- *"where the world checks out"*
- *"Built for performance. Modular by design."*
- *"Scale you can trust"*
- *"Here to help you build what comes next"*
- *"Ready to push your performance?"*
- *"Boost your acceptance rate, cut processing costs, fight fraud, and create
  extraordinary customer experiences."*

Short declarative statements, verbs of momentum ("push", "boost", "scale", "build"),
and outcome language (acceptance rate, cost, fraud, experience).

---

## 9. Footer information architecture

- **Products:** Accept Online · Flow · Payouts · Issuing · Payment Integrations ·
  Integrated Platforms · Payment Methods · Payment Processing · Fraud Detection ·
  Authentication · Intelligent Acceptance · Identity Verification · Vault ·
  Real-Time Account Updater · Network Tokens · Pricing
- **Solutions:** Ecommerce · Fintech · Gaming · Crypto · Marketplace · Payment
  Facilitators · Platforms · Travel · International Coverage · Our Partners
- **Company:** Our mission · Our customers · Leadership · Contact us
- **Careers:** Careers at Checkout.com · Explore opportunities · Early Careers
  #NextGen · Departments · Life at Checkout · Carbon Offsetting
- **Developers:** For developers (docs) · API reference · Test account · Trust center
- **Resources:** Blog · Case studies · Newsroom · Support
- **Legal (mini-footer):** Legal · Privacy notice · Regulatory · Modern slavery
  statement · Supplier code of conduct · Accessibility statement · Vulnerability
  Disclosure Program

---

## 10. Implementation notes

- **Platform:** Webflow (`cdn.prod.website-files.com`), site ID
  `64db80a5e88c6b1723ff760b`.
- **Design system:** `rb-` / `rb-25-` class convention (2025 rebrand).
- **Fonts:** self-hosted Inter WOFF2, preloaded for performance.
- **Experimentation:** A/B testing present on banners (`ab-test-banner-link`).
- **Personalization:** audience ("Business"/"Personal") remembered per visitor.
- **Subdomains in play:** `identity.` (auth), `peakseason.` (campaign),
  `api-reference.`, `support.`, `trust.`.

---

## 11. Quick-reference tokens

```
/* Brand */
--blue-action:    #186AFF;   /* primary CTA / links */
--blue-logo:      #006CFF;   /* logo accent */
--blue-alt:       #3368F6;

/* Ink & dark */
--ink-charcoal:   #272932;   /* wordmark, headings */
--text-black:     #181818;   /* body */
--navy-deep:      #050B18;   /* dark sections */

/* Neutrals */
--text-secondary: #5C5B61;
--neutral-500:    #938F95;
--neutral-300:    #B4AFB6;
--neutral-200:    #C6C1C1;
--white:          #FFFFFF;

/* Type */
--font-sans: "Inter", -apple-system, BlinkMacSystemFont, sans-serif;  /* 400 / 500 / 700 */
```

> Token names above are a suggested convention for reuse; the authoritative values
> and the full scale (spacing, radii, shadows, states) are defined in the live
> Webflow stylesheet.
