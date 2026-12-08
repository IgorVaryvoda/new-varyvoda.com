---
title: "Our React grid dropped from 155ms to 1.6ms. Then it edited the wrong row."
date: 2026-12-08
draft: false
content_type: "Build record"
page_css: ["qa-loop"]
description: "How we got a virtualized React data grid under 8ms (120fps) across 12,360 products, and the five cache, recycled-slot, Activity, and Safari bugs it caused."
keywords: ["react", "performance", "virtualization", "120fps", "data grid", "indexeddb", "css", "tanstack oracles", "sirv studio"]
featuredImage: "/images/posts/120fps-virtualized-data-grid-in-react.webp"
image_alt: "A straight stone pier with a wet timber boardwalk and evenly spaced iron mooring posts receding into slate-grey sea mist, a single warm amber lantern reflecting down the dark water."
ogImage: "https://www.varyvoda.com/images/posts/120fps-virtualized-data-grid-in-react.jpg"
---

Adding virtualization to a React table is supposed to make it fast. Ours was already virtualized in [Sirv Studio](/projects/sirv-studio/), and scrolling through 12,360 products still hit **155ms frames** on wheel scroll and **116ms** on scrollbar drag. That is 6 frames per second on a fast desktop.

Over 48 hours we pushed both our Assets library and Products catalog (in Table and Grid views) under the **8.33ms budget (120fps)** with **zero skeleton flashes** when scrolling back up. Products Table thumb drag dropped from **116.57ms to 1.62ms**: a 70x speedup without switching frameworks.

And the moment the grid got that fast, it started breaking in ways slow code hides. A recycled DOM row tried to save an inline SKU edit onto a *different* product. Our new IndexedDB cache almost leaked across users sharing a browser. React `<Activity>` left ghost grids behind. Safari painted thumbnails right on top of selection borders.

Here are the exact numbers, the browser bottlenecks that actually mattered, and the five correctness bugs you should check for the second you chase 120fps.

<figure class="qa-visual" aria-labelledby="dg-bench-title">
  <div class="qa-visual-head">
    <span id="dg-bench-title">frame time before vs. after</span>
    <strong>Real prod build · 1,158 assets &amp; 12,360 products · target ≤ 8.33ms (120fps)</strong>
  </div>
  <div class="qa-compare">
    <div class="qa-compare-row">
      <div class="qa-compare-title">
        <b>Products Table (wheel scroll)</b>
        <span class="qa-compare-delta">-95% · 22x faster</span>
      </div>
      <div class="qa-compare-pair">
        <div class="qa-compare-line">
          <span class="qa-compare-tag">Before</span>
          <span class="qa-bar-track"><span class="qa-bar-fill is-red" style="width:100%"></span></span>
          <span class="qa-compare-num">155.06 ms</span>
        </div>
        <div class="qa-compare-line">
          <span class="qa-compare-tag">After</span>
          <span class="qa-bar-track"><span class="qa-bar-fill is-green" style="width:5%"></span></span>
          <span class="qa-compare-num">6.91 ms</span>
        </div>
      </div>
    </div>
    <div class="qa-compare-row">
      <div class="qa-compare-title">
        <b>Products Table (thumb drag)</b>
        <span class="qa-compare-delta">-99% · 72x faster</span>
      </div>
      <div class="qa-compare-pair">
        <div class="qa-compare-line">
          <span class="qa-compare-tag">Before</span>
          <span class="qa-bar-track"><span class="qa-bar-fill is-red" style="width:75%"></span></span>
          <span class="qa-compare-num">116.57 ms</span>
        </div>
        <div class="qa-compare-line">
          <span class="qa-compare-tag">After</span>
          <span class="qa-bar-track"><span class="qa-bar-fill is-green" style="width:2%"></span></span>
          <span class="qa-compare-num">1.62 ms</span>
        </div>
      </div>
    </div>
    <div class="qa-compare-row">
      <div class="qa-compare-title">
        <b>Products Grid (wheel scroll)</b>
        <span class="qa-compare-delta">-85% · 6.7x faster</span>
      </div>
      <div class="qa-compare-pair">
        <div class="qa-compare-line">
          <span class="qa-compare-tag">Before</span>
          <span class="qa-bar-track"><span class="qa-bar-fill is-amber" style="width:32%"></span></span>
          <span class="qa-compare-num">50.10 ms</span>
        </div>
        <div class="qa-compare-line">
          <span class="qa-compare-tag">After</span>
          <span class="qa-bar-track"><span class="qa-bar-fill is-green" style="width:5%"></span></span>
          <span class="qa-compare-num">7.50 ms</span>
        </div>
      </div>
    </div>
    <div class="qa-compare-row">
      <div class="qa-compare-title">
        <b>Assets Table (wheel scroll)</b>
        <span class="qa-compare-delta">-62% · 2.6x faster</span>
      </div>
      <div class="qa-compare-pair">
        <div class="qa-compare-line">
          <span class="qa-compare-tag">Before</span>
          <span class="qa-bar-track"><span class="qa-bar-fill is-amber" style="width:11%"></span></span>
          <span class="qa-compare-num">17.28 ms</span>
        </div>
        <div class="qa-compare-line">
          <span class="qa-compare-tag">After</span>
          <span class="qa-bar-track"><span class="qa-bar-fill is-green" style="width:4%"></span></span>
          <span class="qa-compare-num">6.53 ms</span>
        </div>
      </div>
    </div>
  </div>
  <figcaption>Measured across two consecutive uncontended production runs. All 8 gestures (Assets &amp; Products, Table &amp; Grid, wheel &amp; thumb drag) finished under 8.33ms with 0/24 scroll-up skeletons.</figcaption>
</figure>

<div class="qa-table-wrap">
  <table>
    <thead>
      <tr>
        <th>Surface &amp; gesture</th>
        <th class="is-num">Before</th>
        <th class="is-num">After (run 1 / 2)</th>
        <th class="is-num">Scroll-up skeletons</th>
      </tr>
    </thead>
    <tbody>
      <tr><td><b>Assets Table (wheel)</b></td><td class="is-num">17.28 ms</td><td class="is-num">7.13 / 6.53 ms</td><td class="is-num">0 / 24</td></tr>
      <tr><td><b>Assets Table (drag)</b></td><td class="is-num">11.21 ms</td><td class="is-num">4.05 / 3.90 ms</td><td class="is-num">0 / 24</td></tr>
      <tr><td><b>Assets Grid (wheel)</b></td><td class="is-num">15.07 ms</td><td class="is-num">4.83 / 4.62 ms</td><td class="is-num">0 / 24</td></tr>
      <tr><td><b>Assets Grid (drag)</b></td><td class="is-num">9.04 ms</td><td class="is-num">2.21 / 2.23 ms</td><td class="is-num">0 / 24</td></tr>
      <tr><td><b>Products Table (wheel)</b></td><td class="is-num">155.06 ms</td><td class="is-num">6.91 / 7.82 ms</td><td class="is-num">0 / 24</td></tr>
      <tr><td><b>Products Table (drag)</b></td><td class="is-num">116.57 ms</td><td class="is-num">1.62 / 1.65 ms</td><td class="is-num">0 / 24</td></tr>
      <tr><td><b>Products Grid (wheel)</b></td><td class="is-num">50.10 ms</td><td class="is-num">7.57 / 7.50 ms</td><td class="is-num">0 / 24</td></tr>
      <tr><td><b>Products Grid (drag)</b></td><td class="is-num">15.79 ms</td><td class="is-num">4.64 / 4.58 ms</td><td class="is-num">0 / 24</td></tr>
    </tbody>
  </table>
</div>

## The four things that were actually making our virtualized grid slow

Virtualization only stops you from mounting 12,000 rows at once. When you scroll fast through the rows that *are* mounted, React isn't even the main culprit. Blink's style engine and forced layout reads are:

<div class="qa-card-grid">
  <div class="qa-card">
    <span class="qa-card-tag">Style invalidation</span>
    <h3>Global <code>:has()</code> poisoned every scroll</h3>
    <p><code>:root:has(...)</code> and <code>body:has(...)</code> rules forced full-document style checks whenever a row changed an attribute. Replacing them with explicit DOM attribute flags (plus a lint guard) cut the bleed immediately.</p>
  </div>
  <div class="qa-card">
    <span class="qa-card-tag">Blink DOM churn</span>
    <h3>Out-of-order recycled slots</h3>
    <p>Re-inserting pooled rows out of order triggered O(N) <code>ChildrenChanged</code> sibling style recalcs. Keeping pooled slots in stable ascending slot-ID order eliminated that spike completely.</p>
  </div>
  <div class="qa-card">
    <span class="qa-card-tag">Forced reflows</span>
    <h3>Custom scrollbars reading layout every tick</h3>
    <p>Base UI's <code>ScrollArea</code> ran <code>computeThumbPosition()</code> synchronously mid-frame. Caching geometry on <code>pointerdown</code>, driving the thumb with GPU <code>translate3d</code> in <code>rAF</code>, and pausing observers cut Layout by <b>69%</b> and RecalcStyle by <b>73%</b>.</p>
  </div>
  <div class="qa-card">
    <span class="qa-card-tag">Row weight &amp; renders</span>
    <h3>Heavy primitives and no-op renders</h3>
    <p>Hysteresis in the range extractor skipped unchanged windows via <code>React.startTransition</code>. Zero-hook native button checkboxes, <code>overflow: clip</code>, <code>content-visibility: auto</code>, deferred <code>position: sticky</code>, and batched text truncation took the rest.</p>
  </div>
</div>

## Making deep jumps feel like a local folder

120fps scrolling still feels terrible if you drag the thumb to row 8,000 and stare at grey placeholders waiting for sequential pages or lazy thumbnails to decode. Four data tricks closed that gap:

<figure class="qa-visual" aria-labelledby="dg-localfs-title">
  <div class="qa-visual-head">
    <span id="dg-localfs-title">the local-folder layer</span>
    <strong>Zero blank voids · 0 / 24 scroll-up skeletons</strong>
  </div>
  <ol class="qa-loop-grid">
    <li>
      <span class="qa-loop-num">01</span>
      <b>Sparse bursts</b>
      <span>Dragging to row 8,000 fetches that offset slice directly in 100/200-item bursts instead of walking sequential pages (and avoids voids past Firefox's ~32,767px SVG limit).</span>
    </li>
    <li class="is-amber">
      <span class="qa-loop-num">02</span>
      <b>Exact-URL predecode</b>
      <span>Our old predecoder fetched full-res originals instead of the exact thumbnail URL the card renders. Decoding the exact rendered URL into a shared cache killed scroll-up skeletons completely.</span>
    </li>
    <li>
      <span class="qa-loop-num">03</span>
      <b>IndexedDB SWR</b>
      <span>Up to 96 visited sparse pages hydrate from IndexedDB immediately on revisit (<code>updatedAt = 0</code>) while the server validates in the background.</span>
    </li>
    <li class="is-green">
      <span class="qa-loop-num">04</span>
      <b>&lt;1ms local sort</b>
      <span>When every item in the current scope is already in memory (<code>loaded &gt;= total</code>), sorting a column reorders rows locally in under 1ms before the authoritative server response lands.</span>
    </li>
  </ol>
  <figcaption>Mixed-type and date-grouped folders stay on sequential pagination so group headers never jump mid-scroll; single-type folders opt into sparse random access via <code>singleTypeGroup</code>.</figcaption>
</figure>

## Five bugs that showed up the second we got fast

Every optimization that reuses DOM nodes, caches state locally, or hides compositor layers breaks assumptions that sluggish code masks. All five of these bit us during the exact same 48-hour push:

<div class="qa-table-wrap">
  <table>
    <thead>
      <tr>
        <th>What broke</th>
        <th>Why speed caused it</th>
        <th>The fix</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>IndexedDB cross-user leak risk</b></td>
        <td>Sparse snapshots were keyed by <code>(orgId, surface, queryHash)</code> without <code>userId</code>, so cached rows could linger across accounts in a shared browser.</td>
        <td>Keyed by <code>(userId, orgId, surface, queryHash)</code>, dropped v1 org-only rows on upgrade, refused reads without <code>userId</code>, and wiped on <code>signOut</code> (<code>f7ef658111</code>).</td>
      </tr>
      <tr>
        <td><b>Inline edit saved to the wrong product</b></td>
        <td>Recycled table row slots stay mounted as you scroll, so an unblurred SKU or status draft rode along onto whichever product landed in that slot next.</td>
        <td>Bound all inline draft and saving state explicitly to <code>productId</code>, and reset stale recycled captions in <code>MeasuredTextTruncate</code> (<code>9ec1949481</code>, <code>8cae8a2fdf</code>).</td>
      </tr>
      <tr>
        <td><b>React <code>&lt;Activity&gt;</code> ghost grids</b></td>
        <td>Dual-mounting Grid and Table inside <code>&lt;Activity&gt;</code> left duplicate <code>[role="grid"]</code> nodes, stale focus refs, and stuck scroll HUDs when hidden mid-scroll.</td>
        <td>Ripped out <code>&lt;Activity&gt;</code> for single-mounted rendering with warm TanStack column models and pre-paint scroll-anchor sync (<code>148852696b</code>).</td>
      </tr>
      <tr>
        <td><b>Missing blue borders &amp; Safari stacking</b></td>
        <td>Hiding idle <code>.dg-selection-overlay.opacity-0</code> matched nested card wrappers, and Safari GPU thumbnails painted above selection borders.</td>
        <td>Scoped the hide rule to <code>[data-dg-selection-owner][data-dg-gallery-card]</code> and added <code>isolate</code> + explicit <code>z-10</code>/<code>z-20</code> layers (<code>a6601e7886</code>).</td>
      </tr>
      <tr>
        <td><b>Signed thumbnails turning into 404s</b></td>
        <td>Over-broad <code>*.sirv.studio</code> matching stripped signed <code>?v=...&amp;t=thumb:...</code> tokens on <code>thumbs.sirv.studio</code> and rewrote them into invalid resize params.</td>
        <td>Excluded thumbnail CDN origins and <code>/api/*</code> routes, plus wired R2 fallback and visible Retry UI on image errors (<code>9a7110e911</code>).</td>
      </tr>
    </tbody>
  </table>
</div>

We also backed the virtualizer itself with a `@tanstack/oracles` property suite (`datagrid-virtualization.oracle.test.ts`), which caught stale virtual column bounds, range-extractor corner cases, and sparse marquee bugs that hand-written example tests missed.

## Five checks before chasing 120fps on your own React grid

<div class="qa-playbook">
  <p class="qa-playbook-label">Steal this checklist first</p>
  <ol>
    <li><strong>Grep your CSS for <code>:root:has(</code> and <code>body:has(</code>.</strong> Replace them with explicit attributes on the root element before touching React memoization.</li>
    <li><strong>Profile your custom scrollbar during a drag.</strong> If it reads <code>scrollHeight</code> or <code>clientHeight</code> on every scroll tick, cache geometry on <code>pointerdown</code> and drive the thumb with <code>translate3d</code>.</li>
    <li><strong>Keep pooled row slots in stable DOM order.</strong> Re-ordering DOM children mid-scroll triggers O(N) sibling style recalculations in Blink.</li>
    <li><strong>Bind every inline draft to <code>rowId</code>, never to component mount lifetime.</strong> The day you recycle DOM slots in place, mount-scoped React state becomes a silent data-corruption bug.</li>
    <li><strong>Key every IndexedDB list cache by <code>userId</code> and clear it on sign-out.</strong> Org-only keys are a ticking security bug on shared machines.</li>
  </ol>
</div>

You do not need a new frontend framework to get a React data grid to 120fps. You need to stop fighting Blink's style engine, decode the exact image URL the browser actually paints, and put a correctness test right beside every optimization that reuses state. Speed without isolation is just a faster way to show the wrong row.

[Sirv Studio](/projects/sirv-studio/) · [I deleted 163,900 lines of AI tests. Here is the QA loop that replaced them.](/posts/quality-gates-and-retros-for-ai-coding-agents/)
