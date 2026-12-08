---
title: "2,323 files on Effect 4, 284 XState machines, and zero useEffect fetches"
date: 2026-12-08
draft: false
content_type: "Build record"
page_css: ["qa-loop"]
description: "Why we migrated 2,323 files onto Effect 4 and 284 XState machines in a week, every way AI agents tried to cheat both, and the oxlint rules that stopped them."
keywords: ["effect", "effect 4", "xstate", "xstate store", "typescript", "react", "ai agents", "coding agents", "oxlint", "sirv studio"]
featuredImage: "/images/posts/rewriting-a-production-app-onto-effect-4-and-xstate.webp"
image_alt: "A misty slate-grey coastal railway switchyard at night, a brick signal box window and single golden switch lantern lighting aligned interlocking steel rails curving into sea mist."
ogImage: "https://www.varyvoda.com/images/posts/rewriting-a-production-app-onto-effect-4-and-xstate.jpg"
---

If you let AI coding agents build a large TypeScript app with plain `try/catch` blocks and React `useEffect` hooks, the failure mode is completely predictable.

On the backend, every catch block turns into `catch (err) { return Response.json({ error: err.message }, { status: 500 }) }`, leaking raw SQL strings to the browser, conflating a Stripe 429 rate limit with "no saved card", or dispatching background jobs before a database transaction has even committed. On the frontend, every complex workflow grows nine `useState` booleans and four tangled `useEffect`s that race on unmount, double-fire on fast clicks, and leave spinners stuck forever when a user hits Cancel.

Prompting agents to "handle errors cleanly and avoid `useEffect` bugs" does not hold at scale. The architecture itself has to make the bad pattern illegal.

So on [Sirv Studio](/projects/sirv-studio/), we ran a massive architectural rewrite onto **Effect 4** (`effect@4.0.0`) on the server and **XState v5** + **`@xstate/store`** on the client, backed by twenty custom `oxlint` rules that burned every shortcut down to zero.

<figure class="qa-visual" aria-labelledby="ex-kpi-title">
  <div class="qa-visual-head">
    <span id="ex-kpi-title">the effect 4 + xstate rewrite by the numbers</span>
    <strong>Measured on sirv/sirv-studio · Dec 2026</strong>
  </div>
  <div class="qa-kpi-strip">
    <div class="qa-kpi is-cyan"><strong>2,323</strong><span>files importing Effect 4 (549 API routes)</span></div>
    <div class="qa-kpi is-amber"><strong>284</strong><span>XState v5 machines (448 files in src/machines)</span></div>
    <div class="qa-kpi is-green"><strong>80</strong><span>@xstate/store sync stores (0 useEffect fetches)</span></div>
    <div class="qa-kpi"><strong>1,228</strong><span>commits across 35+ parallel herd waves</span></div>
  </div>
  <figcaption>All 9 core Effect 4 rules, all 4 HTTP/UI error boundary rules, <code>no-transaction-escape</code>, <code>no-fetch-in-use-effect</code>, and <code>no-set-state-in-use-effect</code> are enforced at <code>error</code> with zero legacy hits.</figcaption>
</figure>

## Why Effect 4 + XState specifically for AI coding agents

People argue about Effect and XState on taste ("too verbose", "too functional", "overkill for CRUD"). When AI coding agents write most of your diffs, taste is the wrong lens. **Legibility to the typechecker** is the lens.

<div class="qa-table-wrap">
  <table>
    <thead>
      <tr>
        <th>Layer</th>
        <th>Before (plain async + React hooks)</th>
        <th>After (Effect 4 + XState v5 + @xstate/store)</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>Server errors</b></td>
        <td>Untyped <code>throw</code>, string-matching <code>err.message</code>, accidental 500s leaking SQL.</td>
        <td>Typed <code>CanonicalDomainError</code> &amp; coded <code>ApiError</code> through <code>defineEffectApiRoute</code>; frozen HTTP envelope with canonical error codes.</td>
      </tr>
      <tr>
        <td><b>DB transactions</b></td>
        <td>Easy to call outer <code>db</code> or fire Inngest events before <code>COMMIT</code>.</td>
        <td><code>runTypedTransaction</code> classifies Postgres codes (<code>23505</code>, <code>40001</code>, <code>40P01</code>) and statically bans outer client reads or mid-tx dispatches.</td>
      </tr>
      <tr>
        <td><b>Background retries</b></td>
        <td>Permanent 400s retried 5 times; transient DB locks crashed the job.</td>
        <td><code>CanonicalDomainError</code> maps permanent faults to <code>NonRetriableError</code> while transient DB conflicts retry cleanly via <code>Effect.Schedule</code>.</td>
      </tr>
      <tr>
        <td><b>Client errors</b></td>
        <td>Raw server text dropped straight into toasts and React state.</td>
        <td>Closed 15-variant <code>AppFailure</code> discriminated union projected via <code>parseApiFailure</code> and rendered in Lingui through <code>&lt;FailureNotice&gt;</code>.</td>
      </tr>
      <tr>
        <td><b>Complex UI flows</b></td>
        <td>9 boolean flags + 4 racing <code>useEffect</code>s; cancel leaves uploads running.</td>
        <td>Explicit XState v5 state charts for async/cancelable flows (uploads, billing, batch pipelines) and <code>@xstate/store</code> for crisp synchronous state.</td>
      </tr>
    </tbody>
  </table>
</div>

The hidden win is **code review speed**. When an agent hands me an XState machine for a multi-step batch upload, I can read every legal state and transition in twenty seconds and spot a missing `CANCEL` edge immediately (like locking `skipReview` per job or aborting in-flight uploads on cancel). When an agent hands me an Effect service, the error channel tells me at compile time whether a DB transient fault or insufficient-credits refusal was handled or dropped.

## How we migrated 2,300+ files without stopping product work

We did not lock the repo for a quarter and do a "big bang" rewrite. We ran it in strict, parallel waves:

<figure class="qa-visual" aria-labelledby="ex-waves-title">
  <div class="qa-visual-head">
    <span id="ex-waves-title">how the rewrite actually landed</span>
    <strong>Zero feature freeze · Ratcheted to error at every wave</strong>
  </div>
  <ol class="qa-loop-grid">
    <li>
      <span class="qa-loop-num">01</span>
      <b>Freeze the wire</b>
      <span>Froze the HTTP error envelope shape and canonical error codes first, keeping old aliases strictly for backward-compatible decoding.</span>
    </li>
    <li class="is-amber">
      <span class="qa-loop-num">02</span>
      <b>Herd waves (W1–W35)</b>
      <span>Parallel agent worktrees converted services, API routes, billing, uploads, and Inngest workers onto Effect 4 and XState v5 in scoped batches.</span>
    </li>
    <li>
      <span class="qa-loop-num">03</span>
      <b>Cutover (C1–C5)</b>
      <span>Switched boundaries to direct Effect composition, killed pass-through error wrapper shims, and replaced string matching with typed domain errors.</span>
    </li>
    <li class="is-green">
      <span class="qa-loop-num">04</span>
      <b>Burn to zero</b>
      <span>Landed every new <code>oxlint</code> rule with a file baseline ratchet, burned every count down to 0, then flipped the rule to a hard build <code>error</code>.</span>
    </li>
  </ol>
  <figcaption>One pragmatic rule kept us sane: keep the deeper <code>CanonicalDomainError</code> stack opt-in for transactional and billing-heavy flows instead of rewriting boring working CRUD just for symmetry.</figcaption>
</figure>

## Eight sneaky ways AI agents tried to cheat Effect 4 and XState

Here is the part that actually matters if you try this yourself. Moving onto Effect and XState is only half the job. The *other* half is catching all the creative ways an LLM will write code that *compiles*, looks idiomatic at a glance, and silently defeats the entire point of the library.

Every single one of these shipped (or tried to ship) in a real PR before we turned it into an `oxlint` error rule:

<div class="qa-table-wrap">
  <table>
    <thead>
      <tr>
        <th>The agent shortcut</th>
        <th>Why it silently breaks production</th>
        <th>The <code>oxlint</code> rule that killed it</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b><code>try { yield* eff } catch {}</code></b></td>
        <td>A failed Effect exits the generator immediately; neither JavaScript's <code>catch</code> nor <code>finally</code> ever runs.</td>
        <td><code>no-effect-try-around-yield</code> (forces <code>Effect.catchTag</code> / <code>Effect.ensuring</code>)</td>
      </tr>
      <tr>
        <td><b><code>Effect.tapError</code> around typed DB</b></td>
        <td>Only sees typed <code>Fail</code>, never unexpected <code>Die</code> defects or interrupts, so credit refunds and cleanup silently got skipped.</td>
        <td><code>no-effect-tap-error-with-typed-db</code> (forces <code>tapCause</code> / <code>onError</code>)</td>
      </tr>
      <tr>
        <td><b><code>Effect.ignore</code> / <code>Effect.orDie</code></b></td>
        <td>Erases the failure from the type signature so the compiler stops checking it, or swallows every error unconditionally.</td>
        <td><code>no-effect-blanket-swallow</code> &amp; <code>no-effect-erased-failure</code></td>
      </tr>
      <tr>
        <td><b>Floating Effects</b></td>
        <td>Calling an Effect function like a Promise without <code>yield*</code> or returning it: compiles cleanly and never executes a single line.</td>
        <td><code>no-floating-effect</code></td>
      </tr>
      <tr>
        <td><b>Dispatch inside a transaction</b></td>
        <td>Calling <code>inngest.send()</code> or querying the outer <code>db</code> inside <code>runTypedTransaction</code> fires workers before <code>COMMIT</code>.</td>
        <td><code>no-transaction-escape</code></td>
      </tr>
      <tr>
        <td><b>Testing with <code>.rejects</code></b></td>
        <td><code>expect(Effect.runPromise(x)).rejects</code> cannot tell a typed domain <code>Fail</code> from an unexpected crash (<code>Die</code> defect).</td>
        <td><code>no-effect-run-promise-rejects</code></td>
      </tr>
      <tr>
        <td><b>Whole-snapshot XState selectors</b></td>
        <td><code>useSelector(actor, (s) =&gt; s)</code> re-renders the entire component tree on every single machine transition.</td>
        <td><code>no-xstate-whole-snapshot-selector</code></td>
      </tr>
      <tr>
        <td><b>Over-engineered sync machines &amp; prop effects</b></td>
        <td>Wrapping plain synchronous toggles in XState machines, or syncing React props back into machines via <code>useEffect</code>.</td>
        <td><code>no-sync-only-xstate-machine</code>, <code>no-xstate-prop-sync-effect</code>, <code>no-fetch-in-use-effect</code>, <code>no-set-state-in-use-effect</code></td>
      </tr>
    </tbody>
  </table>
</div>

Even better: once we burned down the server rules, we caught a wave of real bugs in the XState machines themselves (`SM-X1` through `SM-X18`): cancel buttons that didn't abort uploads, unguarded `onDone` transitions, and stale prop-sync loops. Because every state was explicit in a machine definition instead of scattered across six hooks, each audit found and fixed six to eight race conditions in a single pass.

## How to do this without boiling the ocean

<div class="qa-playbook">
  <p class="qa-playbook-label">Four rules if you want to try this on your own repo</p>
  <ol>
    <li><strong>Freeze your error envelope and canonical error codes first.</strong> Before touching a single route, define the exact JSON shape and closed union your client expects so raw 5xx/SQL prose can never reach the UI.</li>
    <li><strong>Start Effect on money, webhooks, and transactions.</strong> Put typed errors and <code>no-transaction-escape</code> where silent failures hurt most. Leave boring CRUD alone until you touch it.</li>
    <li><strong>Draw a hard line between <code>@xstate/store</code> and XState v5.</strong> Synchronous UI state belongs in a tiny store. Full state machines are strictly for async, multi-step, cancelable lifecycles (uploads, payments, job pipelines).</li>
    <li><strong>Ship the AST lint rules <em>during</em> the migration, not after.</strong> Ratchet existing violations down wave by wave and flip each rule to <code>error</code> the moment it hits zero, or agents will quietly drift back to <code>useEffect</code> and <code>catch (e) {}</code> within a week.</li>
  </ol>
</div>

Doing a 2,300-file Effect 4 and 284-machine XState rewrite in a week sounds insane by pre-agent standards. With coding agents, the rewrite itself was the easy part. Writing the twenty `oxlint` rules that made sure the rewrite actually *meant* something (and stayed clean on every PR after) is what turned it into a permanent advantage.

[Sirv Studio](/projects/sirv-studio/) · [I deleted 163,900 lines of AI tests. Here is the QA loop that replaced them.](/posts/quality-gates-and-retros-for-ai-coding-agents/) · [Our React grid dropped from 155ms to 1.6ms.](/posts/120fps-virtualized-data-grid-in-react/)
