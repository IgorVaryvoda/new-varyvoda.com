---
title: "Sirv AI Studio for Shopify"
date: 2026-10-30
lastmod: 2026-12-08
draft: false
atmosphere: true
page_css: ["studio"]
project_url: "https://apps.shopify.com/sirv-ai-studio"
image: "/images/shopify/shopify-tools.webp"
image_alt: "Sirv AI Studio embedded inside Shopify Admin showing Fix photos tools including Autofix, Remove background, Upscale, Fix lighting, Remove object, Expand, Smart crop and Ghost mannequin"
ogImage: "https://www.varyvoda.com/images/shopify/sirv-studio-shopify-og.jpg"
description: "The embedded Shopify Admin app for Sirv AI Studio: scan your catalog for missing alt text and low-res photos, batch-fix with AI, approve drafts before publish and restore originals anytime."
hero_kicker: "Live on the Shopify App Store"
hero_intro: "Check your Shopify catalog for missing alt text, low-res photos and incomplete listings. Fix them in batches with AI right inside Shopify Admin, compare every draft before it goes live and restore originals anytime."
hero_mark: "Shopify app"
hero_scope: "Admin · Flow · Sidekick · Theme blocks"
hero_primary_label: "Add to Shopify"
hero_secondary_url: "https://www.sirv.studio/tools/shopify-photo-audit"
hero_secondary_label: "Run free photo audit"
hero_frame_label: "Shopify Admin / Fix photos"
hero_frame_status: "Free to install"
hero_flow:
  - "Check catalog"
  - "Fix with AI"
  - "Approve drafts"
  - "Publish safely"
project_chapters:
  - label: "What it does"
    href: "#what-it-does-inside-shopify-admin"
  - label: "Tools"
    href: "#nineteen-tools-in-four-groups"
  - label: "Safe publishing"
    href: "#review-before-anything-touches-your-storefront"
  - label: "Extensions"
    href: "#built-into-shopify-not-bolted-on"
  - label: "Pricing"
    href: "#pricing"
  - label: "Try it"
    href: "#try-it"
tech_stack: ["Shopify Admin App", "React Router", "Shopify Polaris", "Shopify Flow", "Shopify Sidekick", "Theme App Extensions", "PostgreSQL", "Inngest"]
role: "Creator, product lead and principal engineer"
stewardship:
  state: "evolving"
  note: "Live on the Shopify App Store and actively iterated alongside Sirv Studio."
last_tended: "2026-12-08"
feedback_url: "/contact/?project=sirv-studio-shopify&type=bug"
proof:
  - value: "App Store"
    label: "Public on apps.shopify.com/sirv-ai-studio, free to install"
  - value: "8 extensions"
    label: "Admin blocks, bulk actions, Flow, Sidekick and theme media blocks"
product_summary:
  problem: "Fixing hundreds of weak product photos, missing alt text and inconsistent supplier shots across a Shopify catalog usually turns into spreadsheets, manual downloads and risky live overwrites"
  shipped: "Embedded Shopify Admin app, channel readiness checks, 19 AI photo/video/3D/text tools, free-to-preview Autofix, Review queue with original backups and rollback, Shopify Billing, Flow actions/triggers, Sidekick tools and Theme app blocks"
  real_use: "Merchants auditing and cleaning live Shopify catalogs, backed by the same engine as Sirv Studio"
  team: "Igor Varyvoda, Mariia Osadcha and Veniamin Krachun"
  current_state: "Live on the Shopify App Store (free to install with 25 starter credits), paired with a free no-install Shopify Photo Audit tool at www.sirv.studio/tools/shopify-photo-audit."
imperfect: "The Shopify App Store listing is still new (0 public reviews so far) and does not yet carry the Built for Shopify badge. Shopify does not grant read_users to this app, so automatic staff sync stays out of scope. Local testing of the Sidekick extension still requires a deployed extension build."
highlights:
  - "Embedded directly inside Shopify Admin with Shopify Billing"
  - "Free-to-preview Autofix and free Smart Crop"
  - "Every AI result waits in Review; originals stay restorable"
  - "Native Shopify Flow, Sidekick, bulk actions and theme blocks"
weight: 3
---

## What it does inside Shopify Admin

Most Shopify stores above 50 SKUs accumulate the same catalog drag: supplier shots on grey carpets, main images under 2,000 px that blur on Retina screens, missing alt text, and thin descriptions.

[Sirv AI Studio for Shopify](https://apps.shopify.com/sirv-ai-studio) runs directly inside Shopify Admin so you do not have to export CSVs, download folders of images, or juggle four separate AI tabs.

<img src="/images/shopify/shopify-home.webp" alt="Sirv AI Studio home screen inside Shopify Admin showing Needs you cards for missing alt text, low-resolution main photos, products with no photo and a Ready to sell channel score" width="1600" height="900" loading="lazy" decoding="async"/>

*The home screen shows exactly which checks are failing across your store and what a batch fix will cost before you run anything.*

You set your own readiness rules per sales channel: minimum main image size, photo count, alt text on every image, descriptions, and SKUs. The Products cockpit filters straight to `Not ready`, `No alt text`, or `One photo`, so you fix the products that actually need work instead of scrolling through the whole catalog.

<img src="/images/shopify/shopify-products.webp" alt="Sirv AI Studio Products cockpit inside Shopify Admin filtering products by readiness with orange badges showing how many checks fail on each product" width="1600" height="900" loading="lazy" decoding="async"/>

*Filter straight to failing products, then fix one item or run a batch across a whole selection.*

## Nineteen tools in four groups

Every tool shows its exact credit cost before you press Run, and every output lands as a draft:

| Group | Tools included | What Approve does |
|---|---|---|
| **Fix photos** | Autofix *(free to preview)*, Remove background, Upscale (2x/4x), Fix lighting, Remove object, Expand (1:1 / 4:5 / 16:9), Smart crop *(free)*, Ghost mannequin | Replaces the product photo while Studio keeps the original so you can restore anytime |
| **Make new photos** | Photoshoot (saved scenes), AI model (virtual try-on), Change background, Colour variants, Combine photos (bundles/sets), Translate image text | Adds the new approved photo to the product |
| **Video and 3D** | Product video clips, 360 spins (from 8+ photos, free), 3D models (GLB for Shopify 3D & AR) | Adds the video, spin or 3D file to the product |
| **Text** | Alt text in your brand voice, Product descriptions from photos and details | Updates the product's alt text or description |

<img src="/images/shopify/shopify-product-detail.webp" alt="A single product view inside Sirv AI Studio flagging an Under 2,000 px snowboard photo with one-click Upscale 2x and Descriptions fix buttons beside it" width="1600" height="900" loading="lazy" decoding="async"/>

*Product-level checks sit right next to the photos so a merchant can upscale a low-res hero or generate a missing description in one click.*

## Review before anything touches your storefront

Nothing goes straight to your live store behind your back. Every AI run creates a draft in the **Review** queue where you compare before and after side by side, approve the winners, or discard the misses.

- **Pay on approve for Autofix:** Autofix previews fixes for photos that fail your image checks for free; credits are only spent when you approve a draft.
- **Originals kept safe:** Replacing a photo keeps the original backed up in Studio so you can roll back if a change does not look right on your theme.
- **Safe writes to Shopify:** Publishing checks permissions right before writing, handles lost responses idempotently so retries do not duplicate media, and reconciles against Shopify Admin GraphQL. I wrote more about the engineering behind that in [Before an AI image reaches a live store](/posts/before-an-ai-image-reaches-a-store/).

## Built into Shopify, not bolted on

Rather than living in an isolated iframe, the app ships **eight native Shopify extensions** so it shows up where merchants already work:

- **Product page block & action:** See content readiness signals and launch Studio fixes right from any Shopify product page.
- **Product index bulk action:** Select products in Shopify's own product list and send them straight into a Studio batch.
- **Shopify Flow (`run-workflow` & `workflow-completed`):** Trigger Studio workflows automatically when new products arrive or change, and chain downstream Flow actions when a workflow finishes.
- **Shopify Sidekick (read-only data tools & workflow opener):** Ask Sidekick which products are missing alt text, have weak hero images, or are ready to publish, and check whether Studio is synced. Sidekick tools are strictly read-only: they never spend credits, run jobs, or publish media without your in-app approval.
- **Theme app blocks (`sirv-theme-media`):** Render localized product media per market alongside 360 spins and 3D assets directly on your storefront.

## Pricing

Everything bills cleanly through **Shopify Billing** alongside your store invoice:

| Plan | Price | Credits & features |
|---|---|---|
| **Free** | Free to install | 25 starter credits (once), every AI tool at its credit price, every change waits in Review |
| **Core** | $149 / month | 1,500 credits/month, Bulk Autofix for every photo, brand voice and readiness checks |
| **Growth** | $499 / month | 5,000 credits/month, Bulk Autofix for every photo, brand voice and readiness checks |
| **Credit packs** | $9 · $42 · $79 · $189 | 100, 500, 1,000 or 2,500 optional credits; packs never expire |

Want to check your store before installing anything? Run the free, no-install [Shopify Photo Audit](https://www.sirv.studio/tools/shopify-photo-audit) first.

## Try it

- [Install Sirv AI Studio on the Shopify App Store](https://apps.shopify.com/sirv-ai-studio)
- [Run the free Shopify Photo Audit](https://www.sirv.studio/tools/shopify-photo-audit) (no install required)
- [Sirv Studio overview](/projects/sirv-studio/) · [Promo post](/posts/sirv-ai-studio-for-shopify/) · [www.sirv.studio/shopify](https://www.sirv.studio/shopify)
