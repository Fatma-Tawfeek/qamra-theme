# Qamra — Arabic-first Shopify Theme

A concept perfume store for Saudi Arabia, built Arabic-first (RTL) with a full English version. I created the brand, logo, page designs and the custom Shopify theme, built on top of Shopify's **Horizon** theme.

![Qamra home page hero with perfume bottles under a full moon](https://fatmatawfeek.com/images/projects/qamra-cover.jpg)

**Live store:** https://qamra-tcx2oadb.myshopify.com (password: `qamra`)
**English version:** https://qamra-tcx2oadb.myshopify.com/en
**Case study:** https://fatmatawfeek.com/projects/qamra

> This is a portfolio concept store. The brand and products are fictional; all theme work is real.

## Features

- **RTL-first theme with an English version**: layouts use logical CSS properties, and content is translated with the Shopify Translations API.
- **Language switch in the header**: keeps the visitor on the same page when switching between Arabic and English.
- **Gift box builder**: pick three 50 ml perfumes, add a card message, see a live preview, and add the box to the cart as one product.
- **Cart drawer**: updates through the Section Rendering API, with a moon-style free shipping progress bar and a gift wrap option.
- **Scent family collections**: filled from a product metafield, with fragrance notes shown as moon phases.
- **Content pages**: samples box, brand story, shipping, returns and contact.
- **Accessibility**: landmarks, `aria-pressed` on toggles, visible focus states and `prefers-reduced-motion` support.
- **Saudi Riyal symbol** rendered with a custom font.

## Screenshots

**Gift box builder**

![Qamra gift box builder with three chosen perfumes and a live card preview](https://fatmatawfeek.com/images/projects/qamra-gift.jpg)

**Product page**

![Qamra product page with sizes, gift wrap and notes as moon phases](https://fatmatawfeek.com/images/projects/qamra-product.jpg)

**Cart drawer**

![Qamra cart drawer with the moon free shipping progress and suggestions](https://fatmatawfeek.com/images/projects/qamra-cart.jpg)

**English version**

![Qamra home page in English, left-to-right](https://fatmatawfeek.com/images/projects/qamra-english.jpg)

**Mobile**

![Qamra home, product and cart screens on mobile](https://fatmatawfeek.com/images/projects/qamra-mobile.jpg)

## Tech stack

Shopify · Liquid · Horizon · JavaScript (Web Components) · CSS · Translations API · Shopify CLI · GitHub

## Design

- **Colors:** burgundy `#6E1420`, gold `#E3BD86`, cream `#F7F0EA`
- **Fonts:** Kufam (headings), IBM Plex Sans Arabic (body)

## Local development

```bash
git pull
shopify theme dev --store qamra-tcx2oadb.myshopify.com
```

The `main` branch is connected to the store through Shopify's GitHub integration, so changes made in the theme editor are committed back to this repo.

## Author

**Fatma Tawfeek** — Frontend & Shopify Developer
[fatmatawfeek.com](https://fatmatawfeek.com) · [LinkedIn](https://linkedin.com/in/fatmatawfeek)
