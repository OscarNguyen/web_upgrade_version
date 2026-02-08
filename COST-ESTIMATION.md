# Project Cost Estimation: Links Beauty & Health Center Website

## Project Summary

Static, multi-page informational/brochure website for "Links Beauty & Health Center," an authorized distributor of Hyzen and Olylife wellness products. This is a product showcase and information portal with contact CTAs (phone/WhatsApp) — not an e-commerce site.

## Inventory of Deliverables

| Category | Count | Details |
|---|---|---|
| **HTML Pages** | 17 total | 1 homepage, 1 about page, 8 Hyzen product pages (1 hub + 7 detail), 7 Olylife product pages (1 hub + 6 detail) |
| **CSS** | 1 file | 170 lines of custom CSS (Tailwind CDN handles the rest) |
| **JavaScript** | 2 files | `app.js` (137 lines: navigation, mobile menu, language switching, GSAP animations) and `translations.js` (851 lines: full i18n dictionary) |
| **Internationalization (i18n)** | 3 languages | English, Vietnamese, Korean — every UI string and product description translated across all 17 pages |
| **Image Assets** | ~26 images | Product photos, store interior photos (~5.5 MB total) |
| **Total Lines of Code** | ~4,840 | Across all HTML, CSS, and JS files |

## Feature Complexity Breakdown

| Feature | Complexity | Notes |
|---|---|---|
| Responsive layout (mobile + desktop) | Medium | Tailwind utility classes, mobile hamburger menu, responsive grids |
| Navigation with dropdown | Low-Medium | Desktop dropdown, full-screen mobile overlay menu with GSAP animation |
| 3-language i18n system | **High** | Custom `data-i18n` attribute system with ~285 unique translation keys, each in 3 languages (~855 total translated strings) |
| GSAP scroll animations | Medium | Scroll-triggered reveal animations, hero entrance animations, page transitions |
| 13 individual product detail pages | Medium-High | Each with unique content, product images, feature lists, benefits, CTAs, and full i18n support |
| Consistent branding & design system | Medium | Custom color palette, typography (Playfair Display + Montserrat), gold/navy/cream theme |
| Toast notification system | Low | Simple status message with GSAP animation |

## Pricing Estimate

### Freelance Developer Rates

| Approach | Estimated Hours | Rate Range | **Total** |
|---|---|---|---|
| Junior freelancer | 60–80 hrs | $30–50/hr | **$1,800 – $4,000** |
| Mid-level freelancer | 40–55 hrs | $75–125/hr | **$3,000 – $6,875** |
| Senior freelancer / specialist | 30–40 hrs | $125–200/hr | **$3,750 – $8,000** |

### Fixed-Price Estimate (Recommended)

| Tier | Price | Justification |
|---|---|---|
| Budget / Fair | $2,500 – $3,500 | Covers development but may undervalue the translation/content effort |
| **Mid-range (Recommended)** | **$4,000 – $6,000** | Fair market rate for design, development, i18n, content integration, and revisions |
| Premium / Agency | $7,000 – $10,000 | If you also handled brand strategy, copy/content writing, translation, image sourcing/editing, and PM |

## Factors That Increase Value

1. **Trilingual i18n** — ~855 translated strings is substantial; translation alone could be worth $1,000–$2,000
2. **13 product detail pages** — Each unique with custom content, not CMS-templated
3. **Polished design** — Cohesive premium brand identity, not a generic template
4. **GSAP animations** — Scroll-triggered reveals and transitions add polish
5. **Responsive mobile design** — Full mobile menu, responsive grids, mobile-optimized layouts

## Factors That Limit the Price

1. No backend / database — pure static HTML
2. No e-commerce — no cart, payment, inventory, or user accounts
3. No forms — contact via phone/WhatsApp links only
4. CDN dependencies — Tailwind and GSAP via CDN, no build pipeline
5. Minimal SEO — no structured data, sitemap, or analytics
6. No CMS — client cannot self-update content

## Recommendation

**Charge $4,000 – $5,500** as a flat project fee. This properly values:

- Design and frontend development (~30–40 hours)
- Extensive trilingual content integration (~10–15 hours)
- Basic revisions and client communication (~5–10 hours)
- The premium, polished quality of the deliverable

If you also performed content writing, translation, image editing, or brand design, add $1,500–$3,000 on top (**$5,500 – $8,500** total).

For ongoing maintenance (hosting, updates, adding products), consider a monthly retainer of **$200–$500/month**.
