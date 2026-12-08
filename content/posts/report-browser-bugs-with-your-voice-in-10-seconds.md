---
title: "Stop typing bug reports. Record one with your voice in 10 seconds."
date: 2026-12-08
draft: false
content_type: "Guide"
page_css: ["qa-loop"]
description: "Turn a 10-second browser recording with your voice into a bug report developers and AI coding agents can reproduce, with Instant replay and encrypted links."
keywords: ["sirv lens", "bug reporting", "bug recorder", "chrome extension", "firefox", "qa", "claude code", "cursor", "codex", "ai agents"]
featuredImage: "/images/posts/report-browser-bugs-with-your-voice-in-10-seconds.webp"
image_alt: "A weathered brass harbor lantern on a dark stone sea wall casting a focused warm amber-gold cone of light onto dark rippling water in a misty coastal night bay."
ogImage: "https://www.varyvoda.com/images/posts/report-browser-bugs-with-your-voice-in-10-seconds.jpg"
---

"The checkout button is broken."

Everyone in software has sent that message, and everyone has hated receiving it. What follows is twenty minutes of Slack ping-pong: *Which URL? What did you type? Were you logged in? Can you open DevTools and screenshot the Network tab? Can you try it one more time?*

And if you are handing the bug to Claude Code, Codex, or Cursor, a screenshot is even worse. A screenshot shows what the broken page looks like. It does not tell the agent which button you clicked, what you typed before clicking it, or what HTTP 500 the server sent back. So the agent burns five turns guessing.

**[Sirv Lens](https://lens.sirv.studio)** is a free browser extension for Chrome, Edge, Brave, and Firefox that kills that whole back-and-forth. There is no desktop app to install and no account to create. You open the side panel on the site you are testing, press Record, break the page, and talk out loud. Ten seconds later, you have a replay with your voice, every click, every failed network request, and a structured task a developer or coding agent can reproduce immediately.

## What happens in 10 seconds

<figure class="qa-visual" aria-labelledby="lens-user-flow-title">
  <div class="qa-visual-head">
    <span id="lens-user-flow-title">from broken page to ready task</span>
    <strong>No account · No desktop app · Runs in your browser</strong>
  </div>
  <ol class="qa-loop-grid">
    <li>
      <span class="qa-loop-num">01</span>
      <b>Record &amp; talk</b>
      <span>Open the Lens side panel, press Record, use the site normally, and say what went wrong and what you expected.</span>
    </li>
    <li class="is-amber">
      <span class="qa-loop-num">02</span>
      <b>Review the replay</b>
      <span>Press Stop. Your voice is written down right in your browser next to every click, console error, and failed request on the same second.</span>
    </li>
    <li>
      <span class="qa-loop-num">03</span>
      <b>Edit &amp; redact</b>
      <span>Trim dead air, circle what broke, highlight an element, or black out anything private before the report leaves your browser.</span>
    </li>
    <li class="is-green">
      <span class="qa-loop-num">04</span>
      <b>Send anywhere</b>
      <span>File to Linear, GitHub Issues, Jira, Basecamp, or VibeQ, send an encrypted share link, download an evidence ZIP, or hand it to an AI coding agent.</span>
    </li>
  </ol>
  <figcaption>Optional: plug in your own AI API key (or a local model) to draft the title and bullet findings automatically. Without one, you write the title yourself and everything else works.</figcaption>
</figure>

Here is a real 24-second recording on Shopify's public Hydrogen demo store. A tester adds a snowboard to the cart, types `WINTER20`, clicks Apply Discount, and watches the whole page blow up with an HTTP 500. Nothing is staged: the transcript, the steps, and the failed request all come straight from the recording.

<video controls playsinline preload="none" poster="/images/lens/lens-film.jpg" style="max-width:100%;height:auto;">
<source src="https://lens.sirv.studio/assets/film-3.mp4" type="video/mp4">
</video>

While you record, the side panel stays tucked beside the page showing your live voice level, the last step captured, and any failed network requests as they happen:

<img src="/images/lens/lens-record.webp" alt="The Lens side panel beside a store's cart, seven seconds into a recording, showing the voice level, the last step, and the Mark and Stop and open buttons with the discount code WINTER20 typed in" width="1802" height="1280" loading="lazy" decoding="async"/>

Press Stop, and Lens builds the task with your title, findings, failed requests, and an interactive replay you can click straight into:

<img src="/images/lens/lens-task.webp" alt="The task Lens wrote: a title, three tags, four findings and a recording card with a replay thumbnail, 3 steps and 2 failed requests" width="1560" height="960" loading="lazy" decoding="async"/>

## Forgot to hit Record? Press Instant replay.

Real bugs almost never wait politely for you to open a recorder. They happen five minutes into clicking around staging while you are thinking about something else, and half the time you cannot reproduce them a second time.

After your first recording on a site, Lens quietly watches that site's tabs in memory for the last ten minutes. Nothing is saved to disk, and you do not have to stare at Chrome's yellow "started debugging this browser" bar while you browse.

When something breaks out of nowhere, a `!` badge flashes on the Lens toolbar icon. Press **Instant replay** (or hit `Alt+Shift+S`, even with the side panel closed) and Lens saves what just happened, opening the editor two minutes back or 30 seconds before the last failure, with every click and failed request already captured. Want it to stop watching a site? Click **Stop watching** in the side panel or Settings.

## Why it beats screenshots and screen recordings

A quick screen video is better than text, right up until a developer has to pause the video twelve times to read a blurry URL and still ask you for the API response.

<div class="qa-table-wrap">
  <table>
    <thead>
      <tr>
        <th>What the fixer needs</th>
        <th>Screenshot / Slack</th>
        <th>Screen video (Loom)</th>
        <th>Sirv Lens</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>Exact steps &amp; clicks</b></td>
        <td>Typed by hand</td>
        <td>Watch &amp; pause</td>
        <td>Captured automatically with element locators</td>
      </tr>
      <tr>
        <td><b>Failed API requests &amp; console</b></td>
        <td>Missing</td>
        <td>Only if DevTools was open</td>
        <td>Linked directly to the click that caused them</td>
      </tr>
      <tr>
        <td><b>Catches bugs you forgot to record</b></td>
        <td>No</td>
        <td>No</td>
        <td><b>Yes</b> (10-minute Instant replay)</td>
      </tr>
      <tr>
        <td><b>Privacy before sharing</b></td>
        <td>Manual blur</td>
        <td>Re-record</td>
        <td>Mask fields, cut audio, end-to-end encrypted link</td>
      </tr>
      <tr>
        <td><b>Ready for AI coding agents</b></td>
        <td>Agent guesses</td>
        <td>Agent can't watch</td>
        <td>Read-only Remote MCP + Playwright test in ZIP</td>
      </tr>
      <tr>
        <td><b>Account or desktop app</b></td>
        <td>Varies</td>
        <td>Account required</td>
        <td><b>None</b> (free browser extension)</td>
      </tr>
    </tbody>
  </table>
</div>

### Send a link anyone can open

Sometimes the person who needs to see the bug does not have Lens installed, or is not in your issue tracker. One click creates a **share link** that opens the interactive replay, your steps, the failed requests, screenshots, and optionally your voice in any browser.

Lens encrypts the review inside your browser before uploading it, and keeps the decryption key in the URL after `#` (which browsers never send to a server). That means our server only holds encrypted bytes it cannot read, for 30 days or until you press Stop on the link. If you trimmed out a mistake or a private moment in the editor, the cut parts are silenced before your voice leaves the browser.

## Handing a bug straight to Claude Code, Codex, or Cursor

If you fix bugs with coding agents, this is where Lens saves the most time.

Instead of pasting a vague description and waiting for the agent to poke around your repo, you click **Hand off to a coding agent** on a reviewed recording. One command from Lens Settings connects Claude Code, Codex, or Cursor to Lens over read-only MCP (`https://lens.sirv.studio/mcp` with your personal token), giving the agent:

- Every click and typed field with real accessible roles, labels, test IDs, and CSS selectors.
- The exact failed network requests and console errors tied to the step that triggered them.
- Your spoken description on the same millisecond timeline.
- A generated **Playwright test** that reproduces the bug before the agent writes a single line of fix code.

Do not want to connect MCP? Click **Save evidence ZIP** and drop the folder into your repo: it contains the exact same report, Playwright reproduction test, HAR network log, redacted screenshots, and offline replay. And if the bug lives inside a `<canvas>`, WebGL scene, or video player that a DOM replay cannot show, flip on **Record tab video** to capture a WebM alongside the evidence.

## Private by default (and honest about what's missing)

A bug recorder sees whatever is on the page you test, so the defaults have to be strict:

<div class="qa-card-grid">
  <div class="qa-card">
    <span class="qa-card-tag">Opt-in per site</span>
    <h3>Silent everywhere else</h3>
    <p>Lens only reads a site after you allow it, one site at a time. Everywhere else in your browser, it does nothing at all.</p>
  </div>
  <div class="qa-card">
    <span class="qa-card-tag">Secrets left out</span>
    <h3>Masked before storage</h3>
    <p>Passwords, card numbers, and private inputs are masked in the page before anything is saved. Cookies, auth headers, and tokens are never recorded.</p>
  </div>
  <div class="qa-card">
    <span class="qa-card-tag">Local voice</span>
    <h3>No tracking, no account</h3>
    <p>Speech transcription runs inside your browser by default. Zero analytics, zero telemetry. Data leaves only when you file, export, share, or sync.</p>
  </div>
  <div class="qa-card">
    <span class="qa-card-tag">Honest limits</span>
    <h3>What does not work yet</h3>
    <p>Safari is not supported. Firefox shows extensions fewer request bodies and needs an optional all-sites grant for screenshots. The default local speech model is a one-time ~650 MB download (smaller models are in Settings).</p>
  </div>
</div>

## Try it on your next bug

<div class="qa-playbook">
  <p class="qa-playbook-label">60-second setup</p>
  <ol>
    <li><strong>Install the extension</strong> from the <a href="https://chromewebstore.google.com/detail/sirv-lens/lihjnfpbomppjmdlnchkookggmefanbg">Chrome Web Store</a> (Chrome, Edge, Brave) or <a href="https://addons.mozilla.org/firefox/addon/sirv-lens/">Firefox Add-ons</a>. Free, open source under Apache 2.0, no sign-up.</li>
    <li><strong>Open the side panel on your app or staging site</strong> and click <em>Record this site</em>. Talk through one real bug and press <em>Stop and open</em>.</li>
    <li><strong>Send a share link, file a draft, or connect your coding agent</strong> in Settings. From then on, that site also has 10-minute Instant replay (<code>Alt+Shift+S</code>) ready whenever something breaks unexpectedly.</li>
  </ol>
</div>

Life is too short to type *"Step 1: open the cart, Step 2: enter the coupon"* ever again.

[Install Sirv Lens](https://lens.sirv.studio) · [Project page](/projects/sirv-lens/) · [How I built it](/posts/the-demo-store-never-broke-lens/) · [Source on GitHub](https://github.com/sirv/native-browser-lens)
