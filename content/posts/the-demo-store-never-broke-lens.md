---
title: "Sirv Lens: an extension-only bug recorder for developers and AI agents"
date: 2026-12-08
draft: false
content_type: "Build record"
description: "I deleted 35,728 lines of Rust to make Sirv Lens an extension-only bug recorder with Instant replay, encrypted share links, in-browser speech, and Remote MCP."
keywords: ["sirv lens", "bug recorder", "browser extension", "ai agents", "coding agents", "mcp", "rrweb", "chrome extension", "firefox", "shopify"]
featuredImage: "/images/posts/the-demo-store-never-broke-lens.webp"
image_alt: "A small wooden boat leaves a calm cove for a rough night sea, and the first wave shows a glowing amber crack along its hull."
ogImage: "https://www.varyvoda.com/images/posts/the-demo-store-never-broke-lens.jpg"
---

[Sirv Lens](https://lens.sirv.studio) is a free, open-source browser extension that records a bug with your voice and turns it into a reproducible task for a developer or a coding agent. You open the side panel on the site you test, press Record, use the site and say what's wrong. Lens keeps your clicks, keys, DOM changes, network failures, console errors and voice on one timeline.

I originally wrote a short post about testing Lens on a real Shopify store, then retired it when I built the [Sirv Lens project page](/projects/sirv-lens/). Since then the product went from `0.13` to **`0.16.1`** in both the Chrome Web Store and Firefox Add-ons: the Rust desktop app is gone, encrypted share links work in any browser, every screen was redesigned, Instant replay watches sites without Chrome's debugging banner, and Firefox catches page console and CSP errors too. Here is the whole build record.

## Why I deleted 35,728 lines of Rust

When I started rebuilding Lens on 14 November (building on [Veniamin Krachun's](https://www.linkedin.com/in/veniamin-krachun/) original September prototype), it had a Rust desktop daemon, a native messaging shim and a browser side panel. It worked. It also cost more to ship than the product did.

The git log from those first two weeks is full of commits that had nothing to do with bug reports: stapling a macOS DMG when Apple's notary ticket service dropped the connection, signing bundled speech binaries, locking down Windows named pipe permissions to the current user, wiring Firefox native messaging through an Ubuntu Snap sandbox, and rebuilding speech binaries without AVX-512 so older CPUs wouldn't crash.

All of that was just the tax of asking someone to install a second program before they could report a bug.

So in `0.13`, the Manifest V3 extension took over everything:

- **Storage** moved into IndexedDB inside the browser.
- **Speech transcription** moved into the browser using NVIDIA Parakeet TDT by default (or Whisper, or a cloud speech key if you prefer).
- **AI titles and findings** run with your own API key, a local endpoint like Ollama or LM Studio, or a tiny zero-dependency local proxy (`scripts/lens-local-proxy.mjs`) that talks to Claude Code or Codex. Without an AI model, you write the title yourself and everything else still works.
- **Agent access** moved from a local MCP server to a read-only Remote MCP server on Cloudflare Workers.

On 29 November I deleted the Rust desktop app from the repository: **182 files and 35,728 lines gone** in commit `d39b9e0`. The one real trade-off is video export: the desktop app could render any DOM replay to MP4. The extension records the tab as a WebM with tab audio and microphone narration when "Record tab video" is turned on. That is a trade I will make every day to drop a desktop installer.

## My demo store never broke Lens. Shopify's did in 9 seconds.

Until 29 November every screenshot of Lens came from a fake shop I built for demos, with a fake coupon bug whose total said `$NaN`. That day I asked an agent for new Chrome Web Store screenshots "on some real site."

It found a real bug on Shopify's public Hydrogen demo store. Add a snowboard to the cart, type a discount code that doesn't exist (`WINTER20`), press Apply Discount. The cart POST returns HTTP 500, and the whole page turns into "Something's wrong here."

The agent recorded it with a synthetic voice played into a fake microphone: *"I add the Oxygen snowboard to the cart. Now I apply the discount code, Winter20. And the whole page breaks."* Lens caught the 500. The steps were right. The words were right. Then the agent opened the replay, and the replay was still sitting on the cart.

The recording was 19 seconds long, and its last recorded DOM change was at 8.8 seconds. Hydrogen runs on Remix, and when the root error boundary fires, React doesn't patch the page in place: it removes the `<html>` element and inserts a new one. `rrweb` kept observing the old tree, which was no longer on screen.

Once we fixed that, two more faults showed up immediately in the same 20-second recording:

- **Empty boxes sat in the cart.** Lens strips hidden inputs on purpose because they often hold CSRF tokens. `rrweb` left an empty placeholder behind, and the store's CSS put a border on every `<input>`. Hidden stripped inputs now stay hidden.
- **Product pictures were missing.** They fade in with a CSS animation, and a paused replay freezes every animation at frame 0 (invisible). A paused frame now jumps to each animation's end state.

{{< responsive-image src="/images/posts/the-demo-store-never-broke-lens-replay.webp" alt="The Sirv Lens recording editor after the fixes: the replay shows the store's error page, Something's wrong here, circled in red, beside a table of what the tester said and the HTTP 500 the store returned." sizes="(max-width: 760px) 100vw, 720px" fallbackWidth="800" >}}

Three real bugs in nine seconds on a site I didn't own. My demo store's polite `$NaN` bug never could have shown me any of them.

The agent also made a 24-second product film from that same bug. It took three tries: the first was a slideshow with bad generated music, the second had a better funk track but still felt like stills, and the third recorded real screen footage with ElevenLabs voice played into the fake mic. The page breaks right on the beat because the agent measured the track at 120 BPM. Measured is the word. It can't hear.

<video controls playsinline preload="none" poster="/images/lens/lens-film.jpg" style="max-width:100%;height:auto;">
<source src="https://lens.sirv.studio/assets/film-3.mp4" type="video/mp4">
</video>

## Encrypted share links that open in any browser

In `0.14`, Lens gained one-click share links. Anyone who receives a link opens the full replay, your steps, the failed requests, screenshots and optionally the sound of your voice right in their browser, with nothing to install.

Privacy had to hold without requiring accounts or trust in our server:

- Lens encrypts the entire review in your browser with **AES-256-GCM** before upload.
- The decryption key stays in the URL fragment after `#`, which browsers never send to a server. Our Cloudflare Worker only stores encrypted bytes it cannot read, for 30 days or until you press Stop on the link.
- The bundle carries copies of the page's images, fonts and stylesheets so the viewer doesn't have to reach back out to the recorded site.
- If you include voice audio, any segments you trimmed or cut out in the editor are silenced before export.

## Redesigning every screen (and a Chrome Web Store rejection)

Version `0.15` rebuilt the entire UI across the side panel, recording editor, review page and settings, and put the repository under the Apache 2.0 license.

<img src="/images/lens/lens-record.webp" alt="The Lens side panel beside a store's cart, seven seconds into a recording, showing the voice level, the last step, and the Mark and Stop and open buttons with the discount code WINTER20 typed in" width="1802" height="1280" loading="lazy" decoding="async"/>

- **One button to start.** On a new site, the side panel shows one button ("Record this site") that requests permission for that site and starts recording. While recording, the card shows a big timer, a live microphone waveform ("Lens hears you"), the last recorded step, and running step and failed-request counts.
- **One control row in the editor.** Play, speed, a Jump picker (`J` / `Shift+J` across errors, steps, voice lines, notes and markers), Cut, Note, Highlight and Draw sit on one line, with "Trim idle time" and a timeline legend underneath.
- **Guided setup.** Settings now walks through one question per step on first run, then settles into a clean section list where every change saves immediately.

One practical lesson from publishing `0.15`: the Chrome Web Store rejected our updated listing almost instantly under reference **Yellow Argon** ("excessive keywords"). The culprit was a single sentence in the description that listed six AI provider names in a row. Trimming lists of product names out of the store copy cleared review right away.

## Instant replay without Chrome's debugging bar

The best feature we added since the rebuild landed in `0.16`: **Instant replay**.

Most real bugs happen when you are not recording. After your first recording on a site, Lens keeps watching that site's tabs in memory for the last ten minutes (nothing is written to disk until you save). If something breaks while you are just testing normally, a `!` badge flashes on the toolbar icon for a minute, and pressing **Instant replay** (or `Alt+Shift+S`, even with the side panel closed) saves what just happened and opens it in the editor, starting two minutes back or 30 seconds before the last failure.

There was one huge catch with the first implementation: Chrome shows a loud *"Sirv Lens started debugging this browser"* banner on every tab whenever an extension holds the `debugger` permission. Living with that banner on every tab you test all day is miserable.

So in commit `7e741a3`, we split the collector in two:

- **During an active recording**, Lens attaches `debugger` to capture full response bodies, console output and a screenshot after every step.
- **Between recordings on a watched site**, `debugger` stays detached. Lens steps back to `webRequest` (URLs, methods and status codes only, no bodies) plus page error listeners, while keeping the background awake so the 10-minute ring buffer survives idle reading. When you hit Instant replay, it attaches for a split second to grab a screenshot and the buffered console lines, then detaches again.

No yellow debugging bar while you browse, and "Stop watching" in the side panel or Settings ends the watch on any site immediately.

## What coding agents get, and what landed in 0.16.1

A screenshot shows an AI coding agent what a bug looks like. It doesn't tell the agent how to get there or what the server returned. Lens hands agents a single structured JSON record where every click and input carries accessible role, name, test ID and CSS locators, every failed request points back to the step that triggered it, and what you said sits on the same millisecond clock.

One command from Lens Settings connects Claude Code, Codex or Cursor to `https://lens.sirv.studio/mcp` with a personal token. The server exposes **six read-only tools** (`list_reviews`, `search_reviews`, `get_review`, `read_review_file`, `query_review_evidence` and `playwright_test`) plus a `fix` prompt (`/mcp__sirv-lens__fix 12`) and an installable `sirv-lens` skill plugin (`plugin/`). Every bit of recorded page text returned by MCP is explicitly framed as untrusted data, because a recorded page is someone else's HTML and an agent should never take instructions from it.

If you don't use MCP, "Save evidence ZIP" downloads the exact same bundle: report, Playwright reproduction test, HAR network log, redacted screenshots and offline replay. And trackers work directly: drafts for Linear, GitHub Issues, Jira Cloud, Basecamp and [VibeQ](/projects/vibeq/).

Finally, **`0.16.1`** (live in both stores as of 7 December) closed three practical gaps we hit using Lens ourselves:

- **Firefox console and CSP error capture:** Firefox doesn't expose Chrome's `debugger` API, so Lens now hooks page console errors and Content Security Policy violations directly in Firefox too.
- **Cleaner network evidence:** Expected aborted requests (navigations and cancelled fetches) are filtered out instead of cluttering the failed-request count.
- **Tab videos attached to VibeQ:** When "Record tab video" is enabled, the recorded WebM attaches straight to VibeQ tasks just like Basecamp drafts.

## Try it

Sirv Lens is free, runs in your browser with no account, and is open source under Apache 2.0:

- [Install for Chrome, Edge or Brave](https://chromewebstore.google.com/detail/sirv-lens/lihjnfpbomppjmdlnchkookggmefanbg)
- [Install for Firefox](https://addons.mozilla.org/firefox/addon/sirv-lens/)
- [Project page](/projects/sirv-lens/) · [lens.sirv.studio](https://lens.sirv.studio) · [Source on GitHub](https://github.com/sirv/native-browser-lens)
