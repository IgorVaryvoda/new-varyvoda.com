---
title: "My demo store never broke Lens. Shopify's did in 9 seconds."
date: 2026-11-29
draft: false
content_type: "Build record"
description: "I asked an agent for new store screenshots of Sirv Lens on a real site. The real site found three bugs in the replay that my own demo store could never show."
keywords: ["sirv lens", "ai agents", "shopify", "testing"]
featuredImage: "/images/posts/the-demo-store-never-broke-lens.webp"
image_alt: "A small wooden boat leaves a calm cove for a rough night sea, and the first wave shows a glowing amber crack along its hull."
ogImage: "https://www.varyvoda.com/images/posts/the-demo-store-never-broke-lens.jpg"
---

[Sirv Lens](https://lens.sirv.studio) is a browser extension that records a bug. You press Record, use the site and say what's wrong. Lens keeps your clicks, the network, the console and your voice, and turns them into a task that a developer or a coding agent can reproduce. Since version 0.13 it is only an extension. There is no desktop app to install.

Every screenshot of it so far came from a demo store built for that purpose: a fake shop called Juniper, with a fake coupon bug. Today I asked an agent for new Chrome Web Store screenshots "on some real site".

That turned out to be the best test Lens has had.

## A real bug on a real store

The agent found one on Shopify's public Hydrogen demo store. Add a snowboard to the cart, type a discount code that doesn't exist, press Apply Discount. The cart request returns an HTTP 500, and the whole page is replaced by "Something's wrong here."

It's a demo store. It's allowed to have a bug, and I'm grateful for this one.

So the agent recorded it with Lens. A synthetic voice played into a fake microphone: "I add the Oxygen snowboard to the cart. Now I apply the discount code, Winter20. And the whole page breaks." The speech model in the browser wrote that down. It heard "the full page breaks", which is fair.

Lens caught the 500. The steps were right. The words were right. Then the agent opened the replay, and the replay still showed the cart.

## The replay stopped at 8.8 seconds

The recording was 19 seconds long. Its last page change was at 8.8 seconds, the moment of the click. After that, nothing. Ten seconds of a broken page, and Lens had kept none of it.

The cause is how the error page arrives. Hydrogen is built on Remix, and when the root of the app fails, React doesn't patch the page. It removes the `<html>` element and puts in a new one. rrweb, the library Lens records the page with, kept watching the old tree. The old tree was no longer on the screen.

The fix is small. Lens now watches for a new `<html>` element and takes a fresh copy of the page when one appears.

My demo store could never have shown me this. Its bug is a total that says `$NaN`. A polite bug, which keeps the page in place.

## Two more, once the first was fixed

With the error page back in the replay, two smaller faults were easy to see.

Empty boxes sat in the cart. Lens leaves hidden inputs out of a recording on purpose, because they often hold tokens. rrweb puts an empty placeholder where each one was. The store's stylesheet gives every input a border, so each placeholder was drawn as a little box. Now a hidden input that Lens left out stays hidden.

And the product pictures were missing. They had loaded. But they fade in with a CSS animation, and a paused replay freezes every animation at its first frame. For a fade-in, the first frame is invisible. A paused frame now shows where each animation ends.

{{< responsive-image src="/images/posts/the-demo-store-never-broke-lens-replay.webp" alt="The Sirv Lens recording editor after the fixes: the replay shows the store's error page, Something's wrong here, circled in red, beside a table of what the tester said and the HTTP 500 the store returned." sizes="(max-width: 760px) 100vw, 720px" fallbackWidth="800" >}}

Three bugs, all in the first twenty seconds on a site I don't own. The fixes are in version 0.13.8, which went to the stores the same day.

## The film took three tries

The agent also made a film. The first one was cut from stills, with a soundtrack the agent built and couldn't hear. The music was bad, and I said so.

The second came with two tracks to choose from. I liked the funk one. I didn't like the rest: the copy, the motion, the pacing. It was still a slideshow of screenshots.

For the third, the agent recorded the session again as real screen footage. You see the cursor move, the code typed, the page break. A voice from ElevenLabs played into the fake microphone, and Lens wrote down every word of it.

The page breaks on the break in the music, because the agent measured the track: 120 beats per minute. Measured is the word. It can't hear.

<video controls playsinline preload="none" poster="https://lens.sirv.studio/assets/film-3.jpg" style="max-width:100%;">
<source src="https://lens.sirv.studio/assets/film-3.mp4" type="video/mp4">
</video>

## Demo on something you didn't build

The site, the store listing and the film now show that one bug, recorded for real, with nothing invented: the words the model heard, the title a model wrote, the 500 that Shopify's store returned.

I used to think a demo store was the honest way to show a tool. I control it, so nothing in it is fake by accident. But its bugs were written for the demo too, and they were the kind my tool could already handle.

*Source: Sirv Lens commits `5db8164` (the three replay fixes) and `a901893` (the site and the film), 29 November 2026, in [sirv/native-browser-lens](https://github.com/sirv/native-browser-lens).*
