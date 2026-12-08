---
title: "Quality gates, bug retros, and a Quality Ontology for AI coding agents"
date: 2026-12-08
draft: false
content_type: "Build record"
description: "A retro ledger, retro sweeps, Veniamin Krachun's Quality Ontology, TanStack Oracles, 40+ oxlint anti-slop rules, and fast quality gates for AI coding agents."
keywords: ["ai agents", "coding agents", "quality gates", "tanstack oracles", "property-based testing", "sirv studio", "vibeq", "sirvant", "oxlint", "retrospectives", "software quality", "quality ontology"]
featuredImage: "/images/posts/quality-gates-and-retros-for-ai-coding-agents.webp"
image_alt: "An old stone sea-wall and sluice gates across a misty night bay, warm amber lantern light along the masonry joints and a distant watchtower beam crossing dark water."
ogImage: "https://www.varyvoda.com/images/posts/quality-gates-and-retros-for-ai-coding-agents.jpg"
---

When coding agents open dozens of pull requests a week, fixing a bug stops being the hard part. [Sentry files a task and Sirvant opens a fix PR sixteen minutes later](/posts/production-bugs-that-fix-themselves/). The hard part is what happens the week after: another agent, in a fresh session with no memory of last Tuesday, ships the exact same class of bug in a different file.

Earlier I wrote about [turning every incident into a rule in a markdown file](/posts/scar-tissue-as-documentation/). That worked up to a point. A markdown rule in `CLAUDE.md` helps when an agent reads it carefully and hurts when the session is long, rushed, or focused on a different part of the codebase.

Over the past few months on [Sirv Studio](/projects/sirv-studio/) and [VibeQ](/projects/vibeq/), [Veniamin Krachun](https://www.linkedin.com/in/veniamin-krachun/) and I replaced "write another rule and hope" with a closed loop: a bug retro ledger, repo-wide retro sweeps, Veniamin's 7-lens Quality Ontology, TanStack Oracles property suites, mechanical lint and review gates, self-monitoring watches on the QA pipeline itself, and a steady round of performance work on the gates so agents actually run them.

## The whole loop in one place

Every piece feeds the next:

1. **A bug gets fixed** (from Sentry, [Sirv Lens](/projects/sirv-lens/), QA, or a PR review) and logged in VibeQ's **retro ledger** with its root cause, the layer that missed it, and its bug class.
2. **Retro sweeps** take the highest-frequency bug classes and hunt the rest of the codebase for the same pattern before users hit it.
3. **The Quality Ontology** (Veniamin's idea and implementation) pulls seven separate QA feeds into one graph of the product so systemic patterns stand out from one-off noise.
4. **Recurring bug classes climb the prevention ladder**: from a skill note to an automated review check to a mechanical lint or CI gate, retiring the lower check once the higher one takes over.
5. **Local and pre-push gates** enforce the rules on every change and print back the historical bug classes that touched the exact files you edited.
6. **Gate engineering** keeps those checks fast and within container memory limits, because a slow gate gets bypassed and a fat gate OOMs the review container.

None of these parts works well alone. Retros without gates become a museum of complaints. Gates without retros grow into guesswork. And gates without speed work grind the whole team to a halt.

## The retro ledger: counting what slipped past

Every time a `fix` commit lands through `bun run land:dev`, our landing script records it in VibeQ's retro ledger. If the author knows something the diff won't show, they add the cause with `bun run retro:log --commit <sha>`. For everything else, a nightly Sirvant job reads the diff and fills in the cause. An author's cause is never overwritten by Sirvant, and `retro:log` refuses merge SHAs so the ledger stays anchored to real fix commits.

Each retro row tracks four fields that matter later:

- **`missed_by`**: which layer should have caught the bug (`unit-realdb`, `fixture-gap`, `spec`, `e2e`, `visual`, `checklist`, `lint`, or `none`).
- **`ladder`**: the cheapest durable place to stop the next one (`lint`, `checklist`, `visual`, `fixture`, `skill`, `none`).
- **`class_task_id`**: which recurring **bug class** this fix belongs to.
- **`recurred`**: automatically set to `true` if a check for that bug class had already landed *before* this new bug appeared.

Here is what 90 days of that ledger looks like on `sirv/sirv-studio` right now:

- **468 retros** logged (152 by authors, 292 by Sirvant, 24 still missing a cause), at a **32.5% capture rate** across bug-fix commits. Not complete, and useful anyway.
- **Top missed layers:** `unit-realdb` (140), `fixture-gap` (103), `spec` (77), `e2e` (49), `visual` (36), `checklist` (25), `lint` (19). Seeing `fixture-gap` at 103 was a wake-up call: our tests were passing because test fixtures were cleaner than real merchant accounts (for example, we had to add real semicolon-delimited Excel imports parsed through the importer itself).
- **11 named bug classes** with repeat counts. The top five are painfully familiar in any web app:
  1. *A stale or default value is written after the newer live value and overwrites it* (15 retros).
  2. *One parameter is read under two names or spellings, so the price and the run use different values* (11 retros).
  3. *A row of controls overflows the width it really gets, because it was only rendered in a roomier setup* (10 retros).
  4. *A record or token two actors can claim changes state without one atomic winner* (10 retros).
  5. *A catch handler treats every failure as one known cause, so another failure gets the wrong status or action* (9 retros).
- **17 recurrences** where a bug showed up *after* its class already had a check. That is the single most honest number in the ledger. It tells you a check has a hole in it instead of letting you assume the class is solved.

The ledger also talks back during normal work: right after a local session or ship gate passes, the script calls VibeQ with the list of files you changed and prints any historical bug classes left on those files. If VibeQ is unreachable, it prints nothing and never blocks the gate.

## Retro sweeps: hunting the rest of a bug class

Waiting for the next user to hit a known bug class is slow. Once a class climbs near the top of the retro ledger, we run a **retro sweep**: a Sirvant agent scans the rest of the codebase specifically for that pattern and opens a focused fix PR (logged with `source: "retro-sweep"` so the sweep's own fixes do not falsely count as recurrences).

Two sweeps merged on 7–8 December show why this pays off immediately:

- **Sweep for "one parameter read under two names or spellings" (PR #1243):** The batch image generator schema accepted any string for `quality`. Our credit pricer looked up `"Max"` case-sensitively and fell back to `high` (3 to 4 credits per prompt), while the job runner folded letter case and ran `max` (11 to 14 credits per prompt). On Ideogram, `"HIGH"` billed `medium` (4 credits) and ran `high` (15 credits). The same sweep caught `{resolution: "1k"}` returning 400 on Generate Lite while `"1K"` and `"2k"` passed.
- **Sweep for "a catch handler treats every failure as one known cause" (PR #1242):** Found four quiet production hazards in one pass:
  - `loadSavedCard` treated *any* Stripe error on subscription retrieval as "no saved card", so a Stripe 429 rate limit or transient outage switched a workspace's auto top-up off.
  - `getCollectionById` returned `null` on any query error, turning a database lock wait into HTTP 404 and letting a collection move skip its audit row.
  - `updateSeoPage` returned `null` on write errors, so publish answered 200 and pinged IndexNow for a page it never saved.
  - `chargeApproveCreditsEffect` mapped any database error during a billing check to `WORKSPACE_BILLING_READ_ONLY` (HTTP 403, non-retryable).

An earlier sweep (PR #1153) did the same across batch jobs and orchestrator flows for stale writes overwriting newer live values. Each sweep starts red-first with real-DB regression tests before landing.

## Review checklists rot silently unless you measure them

We track precision on the **29 automated PR review checks** (`scripts/codex/reliability-checklist.json`) that watch for these bug classes. Every check logs how often it fired, how many findings it raised, and how many were dismissed:

- `tooling-code-bar` fired 78 times and caught 12 real issues (3 dismissed, 11.5% precision).
- `ui-blocked-action-says-why` fired 58 times, caught 4 issues, and had 0 dismissals.
- `live-value-written-last` fired 108 times, caught 3 issues, and had 0 dismissals.
- Several checks fired 60 to 90 times and caught nothing.

Measuring precision exposed something worse than noise: **dead triggers**. When Veniamin audited the checklist in early December, he found two checks that could not fire on the very bugs they were written to prevent:

- `destructive-storage-delete-checks-live-refs` listed ten delete function names in its trigger, and **nine of them did not exist in the codebase**. It never fired on its own historical incidents until updated to match `deleteFromR2`, `bulkDeleteFromR2`, `deleteOrphanedStorage`, and `deleteSirvFile`.
- `expected-refusal-not-sentry-exception` matched `captureServerException`, a function name that does not exist (our codebase calls `captureServerError`, `captureSentryError`, `captureRequestError`, and `captureRouteError`).

In the same pass, he deleted `dynamic-import-preserves-cause` from the checklist altogether. Its `oxlint` rule (`preserve-dynamic-import-cause`) had already become an enforced error in `src/**`, yet the old checklist item was still firing on 47 reviews in three days with zero findings. Without fire counts and audits, checklists only ever grow. With them, broken triggers get repaired and superseded items get retired.

## The Quality Ontology: Veniamin's map of what breaks across the product

A retro ledger answers *why this commit failed*. It does not tell you whether your whole Supplier Portal is rotting, which shared platform fix would clear five downstream modules at once, or whether your automated QA fleet is spending tokens on the wrong things.

That gap is why **Veniamin Krachun conceived and built the Quality Ontology**. The idea and implementation are his across both repositories: the compact snapshot and R2 forensics publishers in Sirv Studio, the canonical `owner_map` that assigns every one of the 19,896 tracked files in the repo to a product module without regexes (fitting inside a 256 KB snapshot cap), and the live API, MCP tools, 3-layer Zoom UI, Living Ontology SVG constellation, and deterministic 8-lever simulator inside VibeQ.

Instead of checking seven separate QA dashboards, one publisher merges seven lenses into a single live graph of the product:

| Lens | What it watches |
|---|---|
| `visual` | Layout breaks, visual P1s, minor visual issues, and analyzer spend |
| `perf` | Route and interaction performance regressions |
| `a11y` | Serious and critical WCAG accessibility failures |
| `org_scoping` | Cross-tenant isolation and RBAC boundary warnings |
| `test_prune` | Dead, redundant, or noisy tests |
| `qa_manager` | Health and skip rates of the QA harnesses themselves |
| `bug_hunter` | Exploratory bug-hunting runs, briefs, and known defect patterns |

On Sirv Studio today, that graph maps **14 product modules**, **17 funnel and dependency edges**, and **100 product areas**, backed by **1,016 Bug Hunter runs**, **683 briefs**, and **1,294 known defect patterns**. Clean modules stay visually quiet in the UI; only non-green lenses light up.

Drilling down works in three layers (**Modules → Areas → Patterns**), backed by R2 forensics so an agent or human can jump straight from a red cluster to the exact evidence files. Coding agents read the same snapshot over VibeQ's `get_quality_ontology` and `get_ontology_forensics` MCP tools.

The biggest payoff came from detectors that audit the **product** and the **QA system** at the same time:

- **Systemic pattern clusters.** Across 12 clusters, *Accessibility, WCAG Contrast & Missing Labels* accounted for 61 known patterns across 10 modules. *SEO / Metadata, Canonical & JSON-LD Drops* accounted for 55 patterns across 11 modules. *SSR / Hydration Navigation & State Mismatch* had 16 patterns, four of them P1s. Fixing those one screen at a time is busywork; fixing the shared token or layout spine clears multiple downstream modules at once.
- **Investment verdicts.** The ontology separates modules that need a structural hardening pass (`redesign` verdicts on Supplier Portal, the DAM asset library, and AI tools) from shared causes where one platform fix pays off across downstream modules (`platform_leverage`).
- **Taxonomy blind spots.** One detector caught that 48 of 100 hunt-map areas did not resolve cleanly through `product-modules.json` (since closed down to 1 unmapped area via aliases), and flagged a high-risk area (`vendor-batch-upload`, 24 historical briefs) that had not been hunted in 39 days.
- **Spend and fleet-rot detectors.** `spend_signal` caught that our Visual Scan harness was producing **335 minor P3 issues out of 377 findings (89%)** versus only 2 P1s. That was a clear signal to switch the analyzer from Opus to Sonnet and add a findings diff gate. `fleet_rot` caught that the `data-quality` harness had silently skipped 5 runs in 14 days (0 completed) because a precondition was starving it.

On top of the live snapshot sits Veniamin's deterministic **8-lever What-If simulator** running client-side over the graph's BFS reach. You flip real switches: three shared spine fixes (SSR/hydration, unified RBAC/org-scoping, WCAG contrast tokens), two module overhauls (Supplier Portal, DAM grid), and three ops fixes (restoring the Inngest worker, switching Visual Scan to Sonnet + diff gate, closing taxonomy blind spots). It computes the projected drop in brief gravity and weighted risk strictly from modules present in the snapshot, with zero invented savings.

## Watching the watchers

An automated QA system fails silently if nothing monitors its own pulse. We learned that twice:

- **The Ontology publisher watch:** Veniamin wired the Quality Ontology so a failed install, broken rebuild, or dead Studio environment shows up directly on the Ontology, and a cron watch pages if the publisher stops sending fresh snapshots (stating how long nothing has arrived).
- **The nightly critical-pack pager:** On our nightly Cloudflare E2E pack (`qa:e2e:critical-pack:watch`), an adversarial review caught two pager bugs against real nightly history: a new red kept re-paging on every subsequent run until a fresh complete night arrived (**14 pages for 6 real events**), and a three-day gap caused every standing red to page as "new." Fixing the watch to page only on the day of the newest complete night and require a third complete night for comparison brought a 28-morning backtest down to **5 pages in 28 mornings, one per real event**, while a stopped nightly still pages immediately.

## Climbing the ladder: from prose rules to mechanical gates

Once a bug class repeats in the retro ledger, or lights up five modules in the ontology, adding another sentence to `CLAUDE.md` is not enough. You move it up the ladder into code that fails the build.

In Sirv Studio, that turned into **40 custom `oxlint` anti-slop rules** (`scripts/lint/anti-slop/plugin.mjs`), plus the **`systomic` UI oxlint plugin**, plus standalone domain gates (`org-scoping`, `db-boundary`, `scan-tx-global-db`, `e2e-smell-ratchet`, `e2e-proof-quality-contract`, `data-quality`, `perf/regression-gate`, and `sentry-release-gate`).

These are not formatting nitpicks. Every rule encodes a specific way an AI agent (or a tired human) breaks production or cheats a red test:

- **Stopping fake green tests and type lies:** `no-chained-type-assertions` (`as unknown as T`), `no-widen-then-assert`, `no-test-bypass`, `no-weak-assertions`, `no-ui-presence-tests` (tests that only check an element rendered without testing behavior), `no-copy-assertions`, and `no-test-env-branch` (product code branching on `NODE_ENV === "test"`).
- **Stopping browser async lifetime bugs that already shipped:** `no-datatransfer-after-await`, `no-live-filelist-escape`, `no-clipboard-write-after-await`, `no-current-target-after-await`, `no-sync-revoke-after-download`, and `preserve-dynamic-import-cause`.
- **Stopping UI dead ends and polish regressions:** `no-disabled-tooltip-trigger` (hiding the reason a button is disabled inside a tooltip on the disabled button itself), `empty-state-has-action`, `no-raw-error-message-in-ui`, plus `systomic`'s static UI rules across 3,489 UI files (enforcing `dropdown-scroll-padding`, 16px mobile `input-font-size`, `prefer-dvh`, `max-blur`, `origin-aware-scale`, and warning on small `hit-slop` targets).
- **Enforcing the error and state architecture:** As we migrated server flows onto Effect 4 and complex UI flows onto XState, we backed the migration with zero-tolerance rules (`no-floating-effect`, `no-effect-blanket-swallow`, `no-effect-erased-failure`, `no-transaction-escape`, `no-fetch-in-use-effect`, `no-set-state-in-use-effect`, `no-xstate-whole-snapshot-selector`) and a type-assertion ratchet baseline so old debt can only go down, never up.

An agent cannot rationalize its way past an `oxlint` error the way it can rationalize skipping a paragraph in a prompt. Either the AST passes or the commit does not land.

## TanStack Oracles: replacing bloated example tests with executable laws

AI coding agents are great at writing example-based unit tests, and terrible at noticing when those tests only echo the implementation back at itself. Over months of agent-driven work, a test suite fills up with mock-heavy stubs, source-text assertions, and slow database tests that barely catch edge cases while making CI crawl.

Our answer was adopting **TanStack Oracles** (`@tanstack/oracles`) for deterministic core surfaces: permissions and RBAC, billing and credit math, workflow step price-vs-run parity, SSRF and URL validation, routing and public HTML caching, CSV/XML product imports, filter-query SQL compilers, naming rules, upload retry machines, and DataGrid virtualization.

Instead of checking three hand-picked inputs, each `.oracle.test.ts` suite defines executable laws backed by independent reference models, constructed histories, reach checks, and calibrations. Right now Sirv Studio has **14 oracle suites (1,605+ oracle tests)**.

In Wave 3 alone (78 `oracleProperty` laws across 7 core surfaces), writing the laws first exposed **66 confirmed bugs across 43 production files**:

- **SSRF & IPv6 parsing:** Zero-padded IPv6 loopback, IPv4-compatible/NAT64/6to4 addresses, and an off-by-one RFC 6598 CGNAT upper bound.
- **RBAC & routing:** Prototype-key (`Object.hasOwn`) and empty-string gaps in role normalization, backslash open-redirect edge cases, and RFC 9111 `no-cache` / stale-while-revalidate cache fences.
- **Billing & credit math:** `NaN` credit pack amounts, `0/0` `NaN` unit costs, and mismatches between quoted workflow prices and what the runner actually executed.
- **SQL & imports:** Unescaped `LIKE` wildcards across all three SQL filter compilers, synthetic filter group `AND → OR` collisions, XML shipping-price overwrites, and CSV delimiter-quote / path-traversal edge cases.

Two gate details make the oracles stick:

1. **`owns`-driven selection with a tree seed.** Each oracle file declares an `owns` list of source files. `scripts/codex/oracle-owned-tests.mjs` pulls every oracle that owns a changed file into the session and ship gates (catching multi-hop paths that an import-graph selector misses) and fails closed if the selector crashes. `ORACLE_SEED` is derived from the exact git tree hash, so the same tree gets deterministic reach counts and cacheable passes while every new tree explores a fresh seed.
2. **Pruning low-signal tests and blocking creep.** Once oracles and real-DB integration tests covered the real invariants, we ran a multi-pass test purge (with a hard never-touch fence around auth, RLS, tenancy, billing, credits, migrations, oracles, and E2E) that removed **over 163,900 lines of redundant stubs, perf scaffolding, and oracle-subsumed example tests** across Waves 1 and 2. Then we added four anti-creep `oxlint` rules (`no-internal-module-mock`, `no-source-text-assertions`, `no-tailwind-class-assertions`, `no-unneeded-real-db-harness`) plus a pre-push review check (`no-new-low-signal-tests`) so agents cannot grow the bloat back.

## When the gates themselves become the bottleneck

Here is the part most write-ups on quality gates skip: **if you keep adding gates, the gates become the thing that breaks your workflow.**

By early December we had a real problem. Local `quality-gate.sh` runs were slow enough to interrupt flow, pre-push was creating a fresh git worktree and running `bun install` all over again even when nothing had changed, and inside Sirvant's 4 GB / 1-CPU review containers, `agent:push-check` was hitting memory walls and OOMing.

A gate that OOMs a review container or wastes five minutes on an already-verified commit is a broken gate. So over two days we treated gate speed and memory as first-class engineering work:

1. **Dedicated single-rule lint configs.** Running the `db-boundary` check used to load the full `oxlintrc.json` with all five JS plugins and 250+ rules. Giving it its own config cut that step from **4.84s and 145 MB** to **0.34s and 62 MB**.
2. **Capping thread fan-out in small containers.** Passing `--threads=1` to `oxlint` and `bun check` in agent mode or when container RAM is at or below 9 GiB stopped multi-threaded `oxc_allocator` arenas from multiplying peak memory, and shaved ~150 MB off test typechecking (`2,962 MB → 2,811 MB`).
3. **Pre-filtering AST scans before `ts-morph`.** Our `scan-tx-global-db` gate (which catches accidental global `db` calls inside a transaction) was parsing 2,505 files in `ts-morph`. Pre-filtering to files that actually call `db.<method>` dropped it to **197 files** and cut peak anonymous RSS from **3,035 MB down to 574 MB**.
4. **Warm caches and exact-tree skipping.** `land-dev.mjs` now reuses one persistent detached worktree slot (`.tmp/land-dev-slot`) under a lock so `node_modules`, Vitest module caches, and Vite/Storybook caches stay warm across landings. Read-only static checks run in a bounded parallel pool and stamp passes against the exact git `HEAD^{tree}` hash in `step-cache.mjs`. When `.githooks/pre-push` sees the exact same tree already passed every check, it skips spinning up a second worktree and reinstalling dependencies while still running git, remote, and autoreview checks.
5. **Splitting pure-Node tests out of `happy-dom`.** Moving 18 verified pure-Node unit test directories (~290+ files) out of `happy-dom` startup gave an immediate speedup across every run.
6. **Preemptible remote offload to our CI box.** For heavy `session` and `ship` runs, `scripts/codex/remote-gate.mjs` can send a git delta bundle over SSH to our dedicated `sirv-ci-01` server to run Storybook builds and smokes or large test batches in parallel with local checks. Real CI always has priority: before starting it checks CI locks, active containers, load, and free RAM, and during execution it polls every 1.5 seconds. If a real CI run starts mid-flight, the offloaded container kills itself immediately (exit 75) and the local script finishes the remaining steps seamlessly.

None of those six changes weakened a single check. Every one of them made the checks cheaper to run, which is what keeps them running on every branch.

## What still leaks

I do not want this to read like a solved system. Plenty of rough edges are still right there in the numbers:

- Only **32.5%** of bug-fix commits have a retro row so far, and **396 of 468** retros are still unclassified (`no_class`), meaning most bugs have not been grouped into a formal class yet.
- Only **19.9%** of the 1,294 known Bug Hunter patterns cluster cleanly into the 12 systemic families; the rest is still long-tail product debt.
- **17 recurrences** proved that having a check does not guarantee the bug class is dead.
- Some autoreview checks still have 0% findings across dozens of runs and need to be retired or converted into static rules.

Even with those gaps, the difference in day-to-day work is obvious. Previously, shipping fast with coding agents felt like mopping the floor while the tap stayed open. Now every bug that gets past us leaves a trace in the retro ledger, top classes get swept across the codebase, recurring traces turn into a cluster in Veniamin's ontology, clusters turn into `oxlint` rules or domain gates, watches check that the QA fleet itself stays alive, and the gates stay fast enough that neither we nor an agent are tempted to skip them.

[Sirv Studio](/projects/sirv-studio/) · [VibeQ](/projects/vibeq/) · [Sirv Lens](/projects/sirv-lens/) · [120fps React virtualized data grid](/posts/120fps-virtualized-data-grid-in-react/)
