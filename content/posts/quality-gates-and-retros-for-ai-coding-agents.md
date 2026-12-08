---
title: "I deleted 163,900 lines of AI tests. Here is the QA loop that replaced them."
date: 2026-12-08
draft: false
content_type: "Build record"
page_css: ["qa-loop"]
description: "468 bug retros, Veniamin Krachun's Quality Ontology, TanStack Oracles, and 40+ oxlint rules: the QA loop we built to stop AI coding agents from repeating bugs."
keywords: ["ai agents", "coding agents", "quality gates", "tanstack oracles", "property-based testing", "sirv studio", "vibeq", "sirvant", "oxlint", "retrospectives", "software quality", "quality ontology"]
featuredImage: "/images/posts/quality-gates-and-retros-for-ai-coding-agents.webp"
image_alt: "An old stone sea-wall and sluice gates across a misty night bay, warm amber lantern light along the masonry joints and a distant watchtower beam crossing dark water."
ogImage: "https://www.varyvoda.com/images/posts/quality-gates-and-retros-for-ai-coding-agents.jpg"
---

Your coding agent opens a PR. The diff looks clean. Four hundred unit tests pass. You hit merge.

Two days later, someone sends `"Max"` instead of `"max"` to your image generator. Your pricer bills 3 credits. Your worker runs the 14-credit model. Or a Stripe 429 rate limit hits a catch-all error handler and silently switches off a paying customer's auto top-up. Or you check why an automated review rule hasn't caught anything in a month and discover nine of the ten function names in its trigger don't exist in your codebase anymore.

All three of those happened to us on [Sirv Studio](/projects/sirv-studio/), *after* we already had automated reviews, E2E suites, and thousands of agent-written tests.

When coding agents ship dozens of PRs a week, fixing a bug stops being the hard part. [Sentry files a task and Sirvant opens a fix PR sixteen minutes later](/posts/production-bugs-that-fix-themselves/). The hard part is what happens next Tuesday: a brand-new agent session with zero memory of last week ships the exact same bug class in another file. Worse, agents love writing mountains of mock-heavy tests that turn green on day one and catch almost nothing on day thirty.

Earlier I tried [writing every incident down as a rule in `CLAUDE.md`](/posts/scar-tissue-as-documentation/). That helps until the session gets long and the model skips paragraph 14.

So [Veniamin Krachun](https://www.linkedin.com/in/veniamin-krachun/) and I stopped writing longer prompts and built a closed quality loop across Sirv Studio and [VibeQ](/projects/vibeq/). We logged **468 bug retros**, deleted **163,900 lines of low-signal AI tests**, replaced them with **TanStack Oracles** (which caught **66 real bugs** on the first wave), mapped the whole product with **Veniamin's Quality Ontology**, rewrote [2,323 files onto Effect 4 and 284 XState v5 machines](/posts/rewriting-a-production-app-onto-effect-4-and-xstate/), turned recurring failures into **40+ `oxlint` rules**, and cut our heaviest gate's RAM from **3,035 MB to 574 MB**.

Here is how the loop works, the real numbers behind it, and the four pieces you can steal for your own repo in an afternoon.

<figure class="qa-visual" aria-labelledby="qa-loop-title">
  <div class="qa-visual-head">
    <span id="qa-loop-title">the closed loop</span>
    <strong>From one production bug to a fast permanent guard</strong>
  </div>
  <ol class="qa-loop-grid">
    <li>
      <span class="qa-loop-num">01</span>
      <b>Bug retro</b>
      <span>Every fix records root cause, missed layer, and bug class in VibeQ.</span>
    </li>
    <li class="is-amber">
      <span class="qa-loop-num">02</span>
      <b>Retro sweep</b>
      <span>Top bug classes trigger an agent sweep across the rest of the repo.</span>
    </li>
    <li>
      <span class="qa-loop-num">03</span>
      <b>Quality Ontology</b>
      <span>Veniamin's 7-lens graph joins live retros, spots systemic clusters, and dispatches scoped Sirvant fleet work straight from the map.</span>
    </li>
    <li class="is-amber">
      <span class="qa-loop-num">04</span>
      <b>Oracles &amp; lint</b>
      <span>Repeated classes move out of prose into TanStack Oracles and oxlint AST rules.</span>
    </li>
    <li class="is-green">
      <span class="qa-loop-num">05</span>
      <b>Fast gates</b>
      <span>Warm caches, tree seeds, and preemptible CI offload keep checks fast enough to run every time.</span>
    </li>
  </ol>
  <div class="qa-loop-return">↻ On every local gate pass, VibeQ prints the historical bug classes left on the exact files you just touched</div>
  <figcaption>Retros without gates become a museum of complaints. Gates without retros become guesswork. Slow gates get bypassed.</figcaption>
</figure>

## 1. Count what actually slipped past (468 bug retros)

Most teams have strong opinions about why bugs reach production and zero data.

We wired our landing script so every `fix` commit gets recorded in VibeQ's retro ledger. If you know something the diff won't show, you write the cause yourself; for everything else, a nightly Sirvant job reads the diff and fills it in (and never overwrites a human's cause). Each row records two blunt facts: **which layer should have caught it**, and **which recurring bug class it belongs to**.

Here is what 90 days of real production and QA fixes look like on `sirv/sirv-studio`:

<figure class="qa-visual" aria-labelledby="qa-missed-title">
  <div class="qa-visual-head">
    <span id="qa-missed-title">where 468 bugs slipped past</span>
    <strong>90-day retro ledger · sirv/sirv-studio</strong>
  </div>
  <ul class="qa-bars">
    <li>
      <span class="qa-bar-label">unit-realdb <small>logic &amp; real database tests</small></span>
      <span class="qa-bar-track"><span class="qa-bar-fill" style="width:100%"></span></span>
      <span class="qa-bar-val">140</span>
    </li>
    <li>
      <span class="qa-bar-label">none <small>first-time / uncategorised</small></span>
      <span class="qa-bar-track"><span class="qa-bar-fill is-muted" style="width:82%"></span></span>
      <span class="qa-bar-val">115</span>
    </li>
    <li>
      <span class="qa-bar-label">fixture-gap <small>test data cleaner than real users</small></span>
      <span class="qa-bar-track"><span class="qa-bar-fill is-amber" style="width:74%"></span></span>
      <span class="qa-bar-val">103</span>
    </li>
    <li>
      <span class="qa-bar-label">spec <small>missing or ambiguous requirement</small></span>
      <span class="qa-bar-track"><span class="qa-bar-fill" style="width:55%"></span></span>
      <span class="qa-bar-val">77</span>
    </li>
    <li>
      <span class="qa-bar-label">e2e <small>full browser user flows</small></span>
      <span class="qa-bar-track"><span class="qa-bar-fill" style="width:35%"></span></span>
      <span class="qa-bar-val">49</span>
    </li>
    <li>
      <span class="qa-bar-label">visual <small>layout, clipping &amp; overflow</small></span>
      <span class="qa-bar-track"><span class="qa-bar-fill" style="width:26%"></span></span>
      <span class="qa-bar-val">36</span>
    </li>
    <li>
      <span class="qa-bar-label">checklist <small>automated PR review rules</small></span>
      <span class="qa-bar-track"><span class="qa-bar-fill" style="width:18%"></span></span>
      <span class="qa-bar-val">25</span>
    </li>
    <li>
      <span class="qa-bar-label">lint <small>static AST &amp; type guards</small></span>
      <span class="qa-bar-track"><span class="qa-bar-fill is-green" style="width:14%"></span></span>
      <span class="qa-bar-val">19</span>
    </li>
  </ul>
  <figcaption>Seeing <code>fixture-gap</code> at 103 was the biggest surprise: tests were passing because our fixtures were tidier than real merchant accounts (like semicolon-delimited Excel sheets). Note: one retro can tag more than one missed layer.</figcaption>
</figure>

Once you group those bugs into named classes, the same five failure patterns show up over and over. Waiting for users to trip on the next instance is dumb, so when a class climbs near the top we run a **retro sweep**: an agent hunts the entire repo for that exact bug class and ships a focused fix PR before it bites someone.

<div class="qa-table-wrap">
  <table>
    <thead>
      <tr>
        <th>Top repeating bug class</th>
        <th class="is-num">Retros</th>
        <th>What a retro sweep caught before users did</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>Stale value overwrites live value</b></td>
        <td class="is-num">15</td>
        <td>Batch jobs and orchestrator flows writing an older cached state over a fresher live row (PR #1153).</td>
      </tr>
      <tr>
        <td><b>One parameter read under two names/spellings</b></td>
        <td class="is-num">11</td>
        <td><code>"Max"</code> billed at 3–4 credits and ran the 11–14 credit model on GPT Image; <code>"HIGH"</code> on Ideogram billed 4 and ran 15; <code>"1k"</code> got 400 while <code>"1K"</code> passed (PR #1243).</td>
      </tr>
      <tr>
        <td><b>Controls overflow real viewport width</b></td>
        <td class="is-num">10</td>
        <td>Toolbars only tested in wide desktop viewports clipping buttons in real side-by-side layouts.</td>
      </tr>
      <tr>
        <td><b>Two actors claim state with no atomic winner</b></td>
        <td class="is-num">10</td>
        <td>Concurrent token/job claims racing without a single atomic database transition.</td>
      </tr>
      <tr>
        <td><b>Catch-all handler assumes one failure cause</b></td>
        <td class="is-num">9</td>
        <td>Four hazards in one pass: Stripe 429 disabling auto top-up, DB lock wait answering 404 and skipping audit rows, failed SEO save still pinging IndexNow, DB fault returning 403 read-only billing (PR #1242).</td>
      </tr>
    </tbody>
  </table>
</div>

Two numbers keep this honest. First, if a bug lands *after* its class already has a check, the ledger automatically flags `recurred = true`. We have **17 recurrences** so far. That single flag stops you from lying to yourself that a solved class stayed solved.

Second, we track fire counts, findings, and dismissals on every one of our **29 automated PR review checks**. When Veniamin audited that checklist, he found two checks that literally could not fire: one listed ten storage-delete function names where **nine did not exist in the codebase**, and another looked for a Sentry helper name we never used. A third check had already been replaced by an `oxlint` error rule, yet was still burning review tokens on 47 PRs in three days with zero findings. If you don't measure your review rules, they rot into expensive theatre.

## 2. Zoom out before playing whack-a-mole (Veniamin's Quality Ontology)

A retro ledger tells you why *one* commit failed. It will not tell you that your entire Supplier Portal is quietly rotting, which single platform fix would clear five modules at once, or that your visual QA harness is burning Opus tokens on 335 trivial nitpicks.

That is why **Veniamin Krachun conceived and built the Quality Ontology**. Both the idea and the implementation are his across both repos: the compact snapshot and R2 forensics publishers in Sirv Studio, a regex-free `owner_map` that assigns every one of our **19,896 tracked files** to a product module inside a 256 KB snapshot cap, and the live API, MCP tools, 3-layer zoom UI (**Modules → Areas → Patterns**), Living Ontology SVG constellation, and deterministic **8-lever What-If simulator** inside VibeQ.

In early December he closed the last gap in that UI: the **live retro ledger now joins directly into the Quality Ontology** (attributing every escaped bug to its owning module via `owner_map`), and `/qa/ontology` stopped being read-only. You can inspect a red cluster and **dispatch hardened, scoped Sirvant fleet work orders straight from the map**.

Instead of seven disconnected dashboards, one graph fuses seven QA lenses (`visual`, `perf`, `a11y`, `org_scoping`, `test_prune`, `qa_manager`, and `bug_hunter`) into one map where clean modules stay quiet and real clusters glow:

<figure class="qa-visual" aria-labelledby="qa-ontology-title">
  <div class="qa-visual-head">
    <span id="qa-ontology-title">veniamin's quality ontology · live snapshot</span>
    <strong>7 QA lenses fused into one product graph</strong>
  </div>
  <div class="qa-kpi-strip">
    <div class="qa-kpi is-cyan"><strong>14</strong><span>product modules &amp; 17 edges</span></div>
    <div class="qa-kpi"><strong>100</strong><span>mapped product areas</span></div>
    <div class="qa-kpi is-amber"><strong>1,016</strong><span>Bug Hunter runs (683 briefs)</span></div>
    <div class="qa-kpi is-green"><strong>1,294</strong><span>known defect patterns tracked</span></div>
  </div>
  <ul class="qa-bars">
    <li>
      <span class="qa-bar-label">WCAG contrast &amp; labels <small>10 modules</small></span>
      <span class="qa-bar-track"><span class="qa-bar-fill is-amber" style="width:100%"></span></span>
      <span class="qa-bar-val">61</span>
    </li>
    <li>
      <span class="qa-bar-label">SEO &amp; metadata drift <small>11 modules</small></span>
      <span class="qa-bar-track"><span class="qa-bar-fill" style="width:90%"></span></span>
      <span class="qa-bar-val">55</span>
    </li>
    <li>
      <span class="qa-bar-label">Auth &amp; callback guards <small>7 modules</small></span>
      <span class="qa-bar-track"><span class="qa-bar-fill" style="width:52%"></span></span>
      <span class="qa-bar-val">32</span>
    </li>
    <li>
      <span class="qa-bar-label">Media preview pipeline <small>3 modules</small></span>
      <span class="qa-bar-track"><span class="qa-bar-fill" style="width:36%"></span></span>
      <span class="qa-bar-val">22</span>
    </li>
    <li>
      <span class="qa-bar-label">SSR / hydration mismatch <small>7 modules · 4 P1s</small></span>
      <span class="qa-bar-track"><span class="qa-bar-fill is-red" style="width:26%"></span></span>
      <span class="qa-bar-val">16</span>
    </li>
    <li>
      <span class="qa-bar-label">Pricing &amp; plan copy drift <small>3 modules</small></span>
      <span class="qa-bar-track"><span class="qa-bar-fill" style="width:25%"></span></span>
      <span class="qa-bar-val">15</span>
    </li>
  </ul>
  <figcaption>Fixing 61 contrast bugs one page at a time is busywork. Seeing them clustered across 10 modules turns a month of patches into one token-level spine fix.</figcaption>
</figure>

The surprise wasn't just what the Ontology found in the app. It was what it caught in **the QA system itself**:

- **Wasted LLM spend:** Visual Scan produced **335 minor P3 issues out of 377 findings (89%)** versus only 2 P1s. That paid for itself the moment we saw it: switch the analyzer from Opus to Sonnet and add a findings diff gate.
- **Silent harness rot:** The `data-quality` harness skipped **5 out of 5 runs in 14 days** because a precondition was starving it, while a high-risk upload area hadn't been hunted in 39 days.
- **Watching the watchers:** Veniamin wired a publisher watch so a broken install or dead environment surfaces on the Ontology and pages if snapshots stop arriving. And on our nightly E2E critical pack, backtesting exposed a pager bug firing **14 pages for 6 real events** (plus false alerts after 3-day gaps). Fixing it brought a 28-morning backtest down to **5 pages in 28 mornings, one per real event**.

Before committing engineering time to a big cleanup, Veniamin's 8-lever What-If simulator runs client-side BFS reach across the live graph (3 spine fixes, 2 module overhauls, 3 ops fixes) and shows the exact projected drop in brief gravity strictly from modules in the snapshot, with zero invented savings.

## 3. Why I deleted 163,900 lines of AI tests (and switched to TanStack Oracles)

Here is the dirty secret of AI-assisted coding: **agents love writing bad tests.** Ask for coverage and they will happily generate 800 lines of mock-echo unit stubs, Tailwind class assertions, and slow database tests that mirror the implementation line for line. They pass when the code is wrong, break when you rename a variable, and turn CI into molasses.

Our fix had two halves: **replace example bloat with executable laws**, and **delete the dead weight**.

We adopted **TanStack Oracles** (`@tanstack/oracles`) across our hardest deterministic surfaces: RBAC, billing and credit math, workflow price-vs-run parity, SSRF/URL validation, routing and public HTML caching, CSV/XML product imports, filter SQL compilers, naming rules, upload retries, and DataGrid virtualization. Instead of checking three hand-picked examples, each `.oracle.test.ts` suite runs property laws against independent reference models, constructed histories, reach checks, and calibrations.

Sirv Studio now runs **14 oracle suites (1,605+ oracle tests)**. In Wave 3 alone (78 `oracleProperty` laws across 7 surfaces), writing the laws first caught **66 confirmed bugs across 43 production files**:

<div class="qa-table-wrap">
  <table>
    <thead>
      <tr>
        <th>Surface</th>
        <th>Real bugs TanStack Oracles caught oracle-first</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>SSRF &amp; IPv6 security</b></td>
        <td>Zero-padded IPv6 loopback, IPv4-compat/NAT64/6to4 bypasses, and an off-by-one RFC 6598 CGNAT upper bound.</td>
      </tr>
      <tr>
        <td><b>RBAC, routing &amp; cache</b></td>
        <td>Prototype-key (<code>Object.hasOwn</code>) and empty-string gaps in role normalization, backslash open-redirect edge cases, and RFC 9111 <code>no-cache</code> / SWR cache fence bugs.</td>
      </tr>
      <tr>
        <td><b>Billing &amp; credit math</b></td>
        <td><code>NaN</code> credit pack amounts, <code>0/0</code> <code>NaN</code> unit costs, and mismatches between quoted workflow prices and what the runner actually executed.</td>
      </tr>
      <tr>
        <td><b>SQL compilers &amp; imports</b></td>
        <td>Unescaped <code>LIKE</code> wildcards across all 3 SQL compilers, synthetic group <code>AND → OR</code> collisions, XML shipping-price overwrites, and CSV delimiter-quote / path-traversal holes.</td>
      </tr>
      <tr>
        <td><b>Planted-fault audits (R3)</b></td>
        <td>Planting real faults on purpose caught <b>10 uncaught billing faults</b> (zero-length proration, refund/clawback math, renewal caps), led us to prove tenant RLS read/write rules on <b>31 more tables</b>, and added <b>6 browser checks</b> for UI bugs page tests missed.</td>
      </tr>
    </tbody>
  </table>
</div>

Planted-fault testing turned out to be the sharpest companion to oracles: if you plant a real bug (like dropping a sign-in query string or miscalculating a partial refund) and the whole suite stays green, you know your test is decoration. Every test we added from that pass was proven to fail with the fault planted and pass on clean code.

Each oracle declares an `owns` list of source files, so our gate runs every oracle that owns a changed file even across multi-hop imports, seeded deterministically from the git tree hash (`ORACLE_SEED`) so the same tree is reproducible and cacheable while every new tree explores a fresh seed.

Once the oracles and real-DB integration tests held the real invariants, we ran a multi-pass purge (with a hard never-touch fence around auth, RLS, tenancy, billing, credits, migrations, oracles, and E2E) and deleted **over 163,900 lines of low-signal tests**: redundant unit stubs, perf scaffolding, and example suites strictly subsumed by the oracles. Then we locked the door with four anti-creep `oxlint` rules (`no-internal-module-mock`, `no-source-text-assertions`, `no-tailwind-class-assertions`, `no-unneeded-real-db-harness`) plus a pre-push review check so agents can't grow the bloat right back.

## 4. Turn taste into compiler errors (40+ `oxlint` rules)

A prompt rule in `CLAUDE.md` is a polite suggestion. An AST rule in `oxlint` is a brick wall.

Every time a bug class repeats, we move it up the ladder from prose into **40 custom `oxlint` anti-slop rules** plus the **`systomic` UI lint plugin** (cleared across 3,489 UI files) and a handful of standalone domain gates (`org-scoping`, `db-boundary`, `scan-tx-global-db`, E2E smell ratchets, and `sentry-release-gate`).

<div class="qa-card-grid">
  <div class="qa-card">
    <span class="qa-card-tag">Honest tests &amp; types</span>
    <h3>Stop agents from faking green</h3>
    <p>Blocks chained casts (<code>as unknown as T</code>), skipped or bypassed tests, weak assertions, presence-only UI tests, and product code branching on <code>NODE_ENV === "test"</code>.</p>
  </div>
  <div class="qa-card">
    <span class="qa-card-tag">Browser runtime</span>
    <h3>Catch async lifetime traps</h3>
    <p>Forbids reading <code>DataTransfer</code>, live <code>FileList</code>, <code>currentTarget</code>, or writing to the clipboard after an <code>await</code>, plus revoking object URLs synchronously on download.</p>
  </div>
  <div class="qa-card">
    <span class="qa-card-tag">UI craft</span>
    <h3>Kill dead ends statically</h3>
    <p>Catches tooltips trapped on disabled buttons, empty states with no action, raw error strings in UI, sub-16px mobile inputs, <code>min-h-screen</code> instead of <code>min-h-dvh</code>, and tiny hit targets.</p>
  </div>
  <div class="qa-card">
    <span class="qa-card-tag">Error &amp; state spine</span>
    <h3>Hold Effect 4 &amp; XState lines</h3>
    <p>Backs our massive <b>2,323-file Effect 4</b> and <b>284-machine XState v5</b> (+ 80 <code>@xstate/store</code>) rewrite across 1,228 commits: zero floating Effects, zero blanket swallows, zero transaction escapes, and zero <code>fetch</code> or <code>setState</code> inside <code>useEffect</code>. <a href="/posts/rewriting-a-production-app-onto-effect-4-and-xstate/">Read the full rewrite story →</a></p>
  </div>
</div>

## 5. Fast gates or dead gates

Here is the trap every team hits six weeks after adding quality gates: **the gates themselves become the bottleneck.**

By early December, our pre-push hook was spinning up fresh git worktrees and reinstalling dependencies on already-verified commits, local runs were interrupting flow, and Sirvant's 4 GB / 1-CPU review containers were OOMing mid-check. A gate that OOMs or burns five minutes gets skipped.

So we engineered the gates like production code, without weakening a single check:

<figure class="qa-visual" aria-labelledby="qa-gates-title">
  <div class="qa-visual-head">
    <span id="qa-gates-title">fixing the gates themselves</span>
    <strong>Measured before vs. after · zero checks weakened</strong>
  </div>
  <div class="qa-compare">
    <div class="qa-compare-row">
      <div class="qa-compare-title">
        <b>Global-DB transaction scan (peak RSS)</b>
        <span class="qa-compare-delta">-81% RAM · 2,505 → 197 files parsed</span>
      </div>
      <div class="qa-compare-pair">
        <div class="qa-compare-line">
          <span class="qa-compare-tag">Before</span>
          <span class="qa-bar-track"><span class="qa-bar-fill is-red" style="width:100%"></span></span>
          <span class="qa-compare-num">3,035 MB</span>
        </div>
        <div class="qa-compare-line">
          <span class="qa-compare-tag">After</span>
          <span class="qa-bar-track"><span class="qa-bar-fill is-green" style="width:19%"></span></span>
          <span class="qa-compare-num">574 MB</span>
        </div>
      </div>
    </div>
    <div class="qa-compare-row">
      <div class="qa-compare-title">
        <b>DB boundary lint (4 GB review container)</b>
        <span class="qa-compare-delta">-93% time · -57% RAM (single-rule config)</span>
      </div>
      <div class="qa-compare-pair">
        <div class="qa-compare-line">
          <span class="qa-compare-tag">Before</span>
          <span class="qa-bar-track"><span class="qa-bar-fill is-red" style="width:100%"></span></span>
          <span class="qa-compare-num">4.84s · 145 MB</span>
        </div>
        <div class="qa-compare-line">
          <span class="qa-compare-tag">After</span>
          <span class="qa-bar-track"><span class="qa-bar-fill is-green" style="width:7%"></span></span>
          <span class="qa-compare-num">0.34s · 62 MB</span>
        </div>
      </div>
    </div>
    <div class="qa-compare-row">
      <div class="qa-compare-title">
        <b>Bug Hunter pattern clustering</b>
        <span class="qa-compare-delta">3x coverage · 257 → 780 / 1,251 patterns</span>
      </div>
      <div class="qa-compare-pair">
        <div class="qa-compare-line">
          <span class="qa-compare-tag">Before</span>
          <span class="qa-bar-track"><span class="qa-bar-fill is-amber" style="width:21%"></span></span>
          <span class="qa-compare-num">20.5%</span>
        </div>
        <div class="qa-compare-line">
          <span class="qa-compare-tag">After</span>
          <span class="qa-bar-track"><span class="qa-bar-fill is-green" style="width:62%"></span></span>
          <span class="qa-compare-num">62.4%</span>
        </div>
      </div>
    </div>
    <div class="qa-compare-row">
      <div class="qa-compare-title">
        <b>Nightly E2E critical-pack pager noise</b>
        <span class="qa-compare-delta">14 pages for 6 events → 5 pages in 28 mornings</span>
      </div>
      <div class="qa-compare-pair">
        <div class="qa-compare-line">
          <span class="qa-compare-tag">Before</span>
          <span class="qa-bar-track"><span class="qa-bar-fill is-amber" style="width:100%"></span></span>
          <span class="qa-compare-num">14 pages</span>
        </div>
        <div class="qa-compare-line">
          <span class="qa-compare-tag">After</span>
          <span class="qa-bar-track"><span class="qa-bar-fill is-green" style="width:36%"></span></span>
          <span class="qa-compare-num">5 pages</span>
        </div>
      </div>
    </div>
  </div>
  <figcaption>On top of the memory cuts: <code>--threads=1</code> in low-RAM containers shaved another 150 MB off test typechecking, a persistent warm worktree slot plus exact <code>HEAD^{tree}</code> step caching stopped redundant pre-push worktrees, ~290 pure-Node tests moved out of <code>happy-dom</code>, scoped Hetzner CI build keys killed ~50s cold rebuilds on unrelated script edits, AST URL filtering stopped interpolated paths like <code>/api/share/${token}/assets</code> from falsely triggering unrelated E2E specs, and heavy Storybook/test runs can offload over SSH to our CI box (polling every 1.5s and instantly preempting itself if real CI starts).</figcaption>
</figure>

## What you can steal this afternoon

You do not need VibeQ, a 7-lens ontology, or a spare CI server to get 80% of this value on your own repo. Start with four things that take an afternoon:

<div class="qa-playbook">
  <p class="qa-playbook-label">The 4-step starter playbook</p>
  <ol>
    <li><strong>Start a dumb retro log.</strong> A markdown file or two GitHub labels is enough: <em>bug class</em> and <em>which layer missed it</em>. After 20 real bugs, your top three repeating failures will jump off the page.</li>
    <li><strong>Turn your top 3 agent cheats into lint rules.</strong> Ban <code>as unknown as</code>, skipped tests, and catch-all error swallows in your linter, then delete the matching paragraphs from <code>CLAUDE.md</code>.</li>
    <li><strong>Put one property/oracle test on your scariest pure logic.</strong> Start with pricing, permissions, or parsers. Let it break your assumptions, fix the bugs, and delete the brittle mock tests underneath it.</li>
    <li><strong>Audit your review rules once a month.</strong> Track what each rule actually catches. If a check fired 50 times and caught nothing, either its trigger is broken or it belongs in the trash.</li>
  </ol>
</div>

## What broke the moment I wrote those numbers down (and what still leaks)

Writing the honest numbers for this post immediately embarrassed me into fixing four of them the same morning:

- **Bug Hunter clustering jumped 3x (`20.5% → 62.4%`).** Expanding our root-cause signatures to 19 specific families and fixing a Jaccard seed bottleneck lifted clustered patterns from 257 to 780 out of 1,251 without adding catch-all buckets.
- **Five dead review checks got deleted (`26 → 21`).** They had fired 189 times combined with zero findings because `oxlint` or Playwright already caught them. Worse, our atomic-claim check had a 55-file hardcoded allowlist that fired 93 times with zero findings and missed 4 recurrences in unlisted files; replacing it with content triggers for unfenced state writes caught all 6 historical incidents.
- **Unclassified retros dropped (`396 → 310`), and active bug classes grew (`11 → 20`).** We separated test/tooling noise (`missed_by: none`) from real product retros, re-tagged 13 mislabelled sweep commits that had inflated false recurrences (8 → 0 on that class), and unblocked the dual-ended retro harvester.
- **Our own linter caught us on landing.** Even that cleanup PR failed `oxlint` on `landmines-testing(no-fixed-sleep)` inside the gate's own test file, forcing us to replace four old `setTimeout` sleeps with `fs.watch` and PID liveness checks before it could merge.

Plenty still leaks. Only **32.4%** of bug-fix commits have a retro row so far, **310** retros are still waiting to be grouped into classes, and **29** recurrences across the expanded 20 classes keep proving that a check is only as good as the next commit that tests it.

Still, the shift in day-to-day work is night and day. Before this loop, shipping fast with coding agents felt like mopping the floor while the tap stayed wide open.

AI coding agents do not need smarter prompts to stop breaking production. They need memory that lives in the compiler, a map that shows where the rot clusters, and gates fast enough that nobody turns them off.

[Sirv Studio](/projects/sirv-studio/) · [VibeQ](/projects/vibeq/) · [Sirv Lens](/projects/sirv-lens/) · [120fps React virtualized data grid](/posts/120fps-virtualized-data-grid-in-react/)
