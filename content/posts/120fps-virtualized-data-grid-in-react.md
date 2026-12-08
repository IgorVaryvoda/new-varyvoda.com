---
title: "Getting a React virtualized data grid to 120fps (and the bugs it caused)"
date: 2026-12-08
draft: false
content_type: "Build record"
description: "How we cut a React data grid from 155ms frames to under 8ms (120fps) across 12,360 products, and the cache, recycled-slot, and Safari bugs that showed up next."
keywords: ["react", "performance", "virtualization", "120fps", "data grid", "indexeddb", "css", "sirv studio"]
featuredImage: "/images/posts/120fps-virtualized-data-grid-in-react.webp"
image_alt: "A straight stone pier with a wet timber boardwalk and evenly spaced iron mooring posts receding into slate-grey sea mist, a single warm amber lantern reflecting down the dark water."
ogImage: "https://www.varyvoda.com/images/posts/120fps-virtualized-data-grid-in-react.jpg"
---

A virtualized React data grid can still feel sluggish. Ours already used virtualization in [Sirv Studio](/projects/sirv-studio/), and scrolling a table of 12,360 products was still hitting **155ms frames** on wheel scroll and **116ms** on scrollbar drag. That is under 10fps on a desktop machine.

Over three days we pushed both the Assets library and the Products catalog (in Table and Grid views) under the **8.33ms frame budget (120fps)**, with zero skeleton flashes when scrolling back up. Just as useful as the speedups were the five bugs that only showed up once we started recycling DOM slots aggressively and caching pages in IndexedDB.

## The numbers before and after

Every number below comes from the production build against a real workspace with **1,158 assets** and **12,360 products**, measured across two consecutive uncontended runs on wheel scroll and scrollbar thumb drag:

| Surface & gesture | Before | After (run 1 / run 2) | Scroll-up skeletons |
|---|---:|---:|---:|
| Assets Table (wheel) | 17.28 ms | 7.13 / 6.53 ms | 0 / 24 |
| Assets Table (thumb drag) | 11.21 ms | 4.05 / 3.90 ms | 0 / 24 |
| Assets Grid (wheel) | 15.07 ms | 4.83 / 4.62 ms | 0 / 24 |
| Assets Grid (thumb drag) | 9.04 ms | 2.21 / 2.23 ms | 0 / 24 |
| Products Table (wheel) | 155.06 ms | 6.91 / 7.82 ms | 0 / 24 |
| Products Table (thumb drag) | 116.57 ms | 1.62 / 1.65 ms | 0 / 24 |
| Products Grid (wheel) | 50.10 ms | 7.57 / 7.50 ms | 0 / 24 |
| Products Grid (thumb drag) | 15.79 ms | 4.64 / 4.58 ms | 0 / 24 |

All eight gestures sit under 8.33ms. On Products Table thumb drag, frame time dropped by roughly 70x.

## Why a virtualized React grid still drops frames

Virtualization only prevents you from mounting 12,000 rows at once. When you scroll fast through the rows that *are* mounted, six other things eat the frame budget:

1. **Global `:has()` selectors invalidating the whole page.** We had `:root:has(...)` and `body:has(...)` rules in CSS. Every time a virtualized row updated an attribute during scroll, Blink had to re-evaluate styles far outside the grid. Replacing them with explicit DOM attribute flags (plus a `no-has-selectors` lint check so they don't creep back in) removed a huge chunk of style work.
2. **DOM reordering triggering O(N) sibling style recalcs.** When pooled rows or gallery cards were re-inserted out of order as items scrolled by, Blink ran `ChildrenChanged` invalidation across sibling nodes. Keeping pooled DOM slots in **stable ascending slot-ID order** (with tail-mounted placeholders in the table and one always-mounted range-load slot in the gallery) stopped that churn.
3. **Synchronous layout reads inside custom scrollbars.** Our custom `ScrollArea` (built on Base UI) called `computeThumbPosition()` on every scroll event, reading geometry and writing styles in the same frame. Caching `maxScroll` and viewport geometry on `pointerdown`, moving the thumb with GPU `translate3d` inside `requestAnimationFrame`, and pausing `MutationObserver` and mask reflows while scrolling or dragging cut Layout time by **69%** and RecalcStyle by **73%** in Chromium CDP traces.
4. **React re-rendering unchanged slot windows.** We added `useSmartVirtualizer` and a `hysteresisMargin` in our directional range extractor so unchanged visible windows skip re-renders completely, and covered-range commits defer via `React.startTransition`.
5. **Heavy primitives inside every card and cell.** Replacing Base UI card checkboxes with zero-hook native `<button>` checkboxes, switching non-scrolling cell and card clipping from `overflow: hidden` to `overflow: clip`, adding `content-visibility: auto` and `contain-intrinsic-block-size` to lean rows, deferring horizontal `position: sticky` on unscrolled pinned cells, pausing placeholder `animate-pulse` while scrolling, and hiding idle overlays and backdrops shaved the rest of the milliseconds off.
6. **Per-row observers and forced reflows.** We removed per-link scroll observer effects, batched `MeasuredTextTruncate` commits in a single `rAF` keyed by element, deferred `ResizeObserver` attachment while scrolling, and cached gallery viewport height instead of reading `clientWidth` on live skeletons.

## Making it feel like a local folder

120fps scrolling still feels broken if you drag the thumb halfway down 12,000 items and stare at grey boxes while the network catches up. To make the grid behave like a local file browser, we changed how data and thumbnails load:

- **Sparse random-access paging and burst fetches.** Dragging the scrollbar to row 8,000 fetches that offset slice directly instead of walking sequential pages, and coalesces bursts into larger requests (100 assets or 200 products per call). For grouped views, we check `singleTypeGroup` on the count endpoint so single-type folders can jump sparsely while mixed-type and date-grouped folders stay on sequential paging and never jump mid-scroll. Virtualized placeholder rows also stopped blank voids past Firefox's ~32,767px SVG rasterization limit.
- **Exact-URL thumbnail predecoding.** Our earlier predecoder fetched raw full-res asset URLs instead of the exact rendered thumbnail URL the card actually mounts, so the browser still had to decode the thumbnail on paint. Resolving the exact rendered thumbnail URL, publishing decoded URLs into a shared `thumbnail-loaded-cache` (so cards skip fade and stagger delays), and predecoding ahead during scroll (bounded concurrency, low `fetchPriority`, Save-Data safe) brought scroll-up skeletons down to **0 out of 24** across every view.
- **Multi-page IndexedDB sparse cache.** Visited sparse pages and page 0 persist in IndexedDB (up to 96 snapshots) with stale-while-revalidate hydration (`updatedAt = 0`), so revisiting a folder or jumping back paints immediately while the server confirms freshness.
- **Sub-millisecond local sort projection.** When the current scope is already fully loaded in memory (`total > 0 && loaded >= total`), clicking a column header sorts and filters the rows locally in under 1ms as `placeholderData` before the authoritative server response arrives.

## Five bugs that showed up the moment we got fast

Pushing a browser UI this close to the metal breaks assumptions that sluggish code hides. Every one of these showed up during the same 48-hour push:

### 1. The IndexedDB cache needed `userId`, not just `orgId`

When we first shipped the multi-page IndexedDB snapshot cache, snapshots were keyed by `(orgId, surface, queryHash)`. That worked for one person in one browser. It was wrong the moment two accounts shared a browser or someone signed out: cached rows from the previous user's session could linger in IndexedDB.

The fix keyed every snapshot by `(userId, orgId, surface, queryHash)`, dropped legacy v1 org-only snapshots on IndexedDB upgrade, refused reads or writes whenever `userId` is missing, and cleared the snapshot store on `signOut` via dynamic import so `idb` never bundles onto public pages.

### 2. Recycled DOM slots could edit the wrong product

Once table rows recycle in place instead of unmounting and remounting, local component state inside a cell survives onto the *next* product that lands in that DOM slot. If you started editing a SKU, status, or attribute inline and scrolled before blurring, the recycled slot could carry the draft across rows and write it to the wrong product on blur or Enter.

The same class of bug hit truncated labels: `MeasuredTextTruncate` kept stale captions when a slot recycled in place. Both needed explicit identity binding: scoping inline edit and saving state directly to `productId`, and resetting recycled text slots cleanly.

### 3. React `<Activity>` left ghost grids in the DOM

To make Grid ↔ Table switching feel instant, our first attempt kept both views mounted using React's `<Activity>` boundary. It was fast on paper and messy in practice: it left duplicate `[role="grid"]` nodes in the DOM, hidden `.dg-lean-body` remnants, stale `scrollContainerRef` focus targets for keyboard navigation, and stuck scrolling/HUD state when `<Activity>` hid a tree mid-scroll.

We ripped `<Activity>` out and went back to single-mounted conditional rendering, keeping warm TanStack Table column models and pre-paint scroll-anchor restoration (`useViewModeScrollSync`). View switches stayed instant, and the ghost DOM bugs vanished.

### 4. Hiding idle selection overlays broke Safari card stacking

One of our 120fps CSS wins was setting `display: none` on idle `.dg-selection-overlay.opacity-0` elements so the compositor had fewer layers to track. On Assets Grid, a nested `[data-dg-gallery-card]` shell matched the rule and hid the blue selection border on selected cards. Worse, on Safari/WebKit, GPU-composited thumbnails and folder previews painted *above* the selection border.

Scoping the idle hide rule strictly to `[data-dg-selection-owner][data-dg-gallery-card]` and adding `isolate` on card surfaces with explicit `z-10` (selection border) and `z-20` (checkbox and menu controls) fixed both Chromium and Safari.

### 5. Rewriting signed thumbnail URLs into 404s

While tightening thumbnail URLs across Table and Grid, our `isSirvDynamicImagingUrl()` helper matched `*.sirv.studio` too broadly. In Table view, `buildResponsiveSirvImageSource()` saw `thumbs.sirv.studio`, stripped the signed `?v=...&t=thumb:...` tokens, and rewrote them into `?w=96&h=96&scale.option=fit` query strings that Caddy on `thumbs.sirv.studio` rejected with HTTP 404.

Excluding `thumbs.sirv.studio`, the configured thumbnail CDN origin, and `/api/*` routes fixed Table thumbnails, and we wired `onImageError` fallback to the stored R2 object and managed proxy with a visible Retry state instead of an invisible `opacity-0` blank box.

## The lesson

Getting a React grid from 155ms to under 8ms had almost nothing to do with rewriting the app in a different framework. It came from measuring real production builds, removing accidental full-page style invalidation and synchronous scrollbar reflows, keeping DOM slot order stable, and decoding the exact image URL the browser actually paints.

And every optimization that reuses state across time or across DOM nodes (IndexedDB caches, recycled row slots, hidden `<Activity>` trees, compositor layer tricks) needs a matching correctness test right beside the benchmark. We backed the virtualizer itself with a `@tanstack/oracles` property suite (`datagrid-virtualization.oracle.test.ts`), which caught stale virtual column bounds, range-extractor corner cases, and sparse marquee bugs that hand-written examples missed. Speed without isolation is just a faster way to show the wrong row.

[Sirv Studio](/projects/sirv-studio/) · [Quality gates, bug retros, and a Quality Ontology for AI coding agents](/posts/quality-gates-and-retros-for-ai-coding-agents/)
