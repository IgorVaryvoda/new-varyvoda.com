---
title: "Building an offline, glide-typing iOS keyboard with RequestsOpenAccess = false"
date: 2026-12-17
draft: false
content_type: "Essay"
description: "What iOS actually takes away when a custom keyboard refuses Full Access, and the engineering tricks that make shared settings, glide typing, suggestions, and per-field language memory work inside a 50 MB offline sandbox."
keywords: ["ios", "swift", "privacy", "keyboard", "mobile engineering"]
featuredImage: "/images/posts/ortholinear-a-keyboard-for-big-thumbs.webp"
image_alt: "A straight grid of large blank keycaps receding into fog, with one key glowing amber in the middle."
ogImage: "https://www.varyvoda.com/images/posts/ortholinear-a-keyboard-for-big-thumbs.jpg"
---

Almost every third-party iOS keyboard asks you to turn on **Allow Full Access** during setup. When you flip that switch, iOS pops up a blunt warning: the developer can transmit anything you type, including credit card numbers and street addresses.

Most developers ask for it out of habit—or because they want analytics, crash reporting, haptics, or a cloud prediction model. When I built [Ortholinear](/ortholinear/) (an open-source iOS and iPadOS keyboard with big equal-width keys in straight rows), I wanted the opposite guarantee: `RequestsOpenAccess = false` in `Info.plist`. Not a privacy policy promise, but a hard OS sandbox boundary.

That single boolean changes almost every architectural decision in the app. Here is what iOS actually locks down, and how to make a real daily-driver keyboard work inside the box.

## What `RequestsOpenAccess = false` really takes away

Everyone knows it blocks networking. In practice it also removes a surprising list of local capabilities:

- **No network requests** — zero analytics, zero telemetry, zero remote dictionaries, and no StoreKit inside the keyboard extension.
- **No writing to the App Group container** — the extension can *read* from the shared container, but any write fails silently or throws.
- **No haptics or keyboard click sounds** — `UIImpactFeedbackGenerator` and `UIDevice.current.playInputClick()` do nothing without Full Access.
- **No shared pasteboard** — clipboard managers are impossible in this mode.
- **No app or chat identity** — iOS runs one keyboard process across every app; you never see the host bundle ID, window, or conversation.

On top of that, iOS enforces a tight memory ceiling on keyboard extensions—roughly 48–60 MB depending on device and OS version. Cross it and iOS jetsams the keyboard mid-sentence and falls back to the stock one.

## One-way IPC through an atomic JSON file

Because Apple explicitly permits read-only access to the containing app's App Group container without Full Access, settings flow strictly one way:

1. The SwiftUI containing app validates the user's geometry, theme, languages, and custom layouts, then atomically writes a single `geometry.json` into the App Group container.
2. When the `UIInputViewController` appears, the extension reads `geometry.json`. If the file is missing or malformed, it falls back to validated defaults instead of crashing.

One-way storage gets interesting when the user wants the containing app to reset state owned by the *extension*—for example, clearing the keyboard's remembered language per field type. The containing app cannot write into the keyboard extension's private container, and the extension cannot write a confirmation flag back to the App Group.

The workaround is a monotonic reset counter inside `geometry.json`. When you tap **Forget remembered languages** in the app, the app increments the counter and saves. The next time the keyboard opens, it compares the counter against the last counter it stored in its own private container; if it advanced, the keyboard wipes its local map and records the new counter.

User-taught words hit the same boundary. Teaching a word from the keyboard saves it in the extension's private container (capped at 200 words per language); teaching in the app's test preview keeps its own local list. Neither process ever needs bidirectional writes.

## Remembering language without knowing which app you're in

Bilingual users want Ukrainian in Telegram and English in Safari. A third-party keyboard cannot see which app it is inside, and `documentIdentifier` changes every time a field regains focus.

What *does* survive across focus changes is the host field's `UITextInputTraits` signature: its `keyboardType`, `returnKeyType`, and `textContentType`. Bucketing those traits gives four useful field kinds:

- Ordinary messages and notes
- Search fields
- Email fields
- Web address fields

Email and URL fields default to a Latin layout (English, unless you're already typing another Latin language), and switching language inside an email field doesn't bleed back into your next message. It isn't per-chat memory, because iOS won't let you build that, but it eliminates 90% of the manual globe-tapping.

## Offline suggestions and glide typing in ~50 MB of RAM

A keyboard that refuses network calls still has to feel fast. For English and Ukrainian, Ortholinear ships compact, pre-built binary/JSON dictionaries generated offline from public corpora (`wordfreq` + `spylls`, pruned to common surface forms) and loaded on demand:

- **Symmetric-delete spelling index:** At build time we precompute 1-edit deletions for the vocabulary. At tap time, generating candidates takes a handful of hash lookups instead of scanning tens of thousands of words.
- **Geometry-aware nearby-key ranking:** Because Ortholinear lets users resize keys or rearrange every letter in [Layout Workshop](/ortholinear/layouts/), candidate ranking reads the *live* key-center coordinates rather than assuming standard QWERTY distances. A typo hitting an adjacent key on Colemak-DH or a custom `.ortholayout` ranks higher than an unrelated 1-edit neighbor.
- **Pruned bigram/trigram next-word tables:** Next-word suggestions run locally with zero typing-history collection.
- **Dynamic time warping (DTW) glide decoder:** Sliding across keys resamples the touch path and compares its normalized shape and start/end anchor positions against candidate word paths built from the active layout's key centers. On our test suite (`swift test`), English hits **96/100 top-1** (100/100 top-3) and Ukrainian hits **100/100 top-1**, decoding in a fraction of a millisecond per candidate pass.
- **Memory discipline:** Only the last two loaded dictionaries stay resident (so toggling UA ↔ EN stays instant), and `didReceiveMemoryWarning()` drops both caches immediately.

For the other 13 European layouts (Polish, German, French, Spanish, Czech, Slovak, Croatian/Serbian/Bosnian, Swedish, Norwegian, Danish, Dutch, Russian), we avoid bloating the bundle with 13 more dictionaries by calling Apple's on-device `UITextChecker` and re-ranking its suggestions using the active keyboard's key distances.

Two other zero-Full-Access APIs carry a lot of weight:
- `requestSupplementaryLexicon(completion:)` pulls the user's iOS Text Replacements and Contact names directly from the OS—no Full Access, no Contacts permission dialog.
- Wrong-layout recovery checks whether an unknown word typed on English maps cleanly to a valid Ukrainian word at the same grid coordinates (`ghbdsn` → `привіт ⇄`), offering a one-tap fix that also switches the active layout.

## What about paid features without StoreKit in the extension?

Ortholinear's core is MIT open source and free; an optional one-time **Ortholinear Pro** purchase unlocks 4-way flicks on every key, sculpted keycap colorways, custom layers, and text expansions.

Keeping StoreKit completely out of `KeyboardExtension` is straightforward with the same one-way boundary: StoreKit runs *only* in the containing app. When the app writes `geometry.json`, a thin publisher strips gated extras if Pro isn't unlocked, and includes them once unlocked. The keyboard extension literally doesn't link StoreKit and has no concept of purchases—it just renders whatever valid layout file sits in the App Group.

## The trade-off is worth it

Giving up haptics and click sounds stings a little at first. Everything else—fast offline glide typing, tap-only suggestions (nothing is ever autocorrected behind your back), 15 languages, custom `.ortholayout` sharing, and one-time Pro features—turned out to be completely doable inside the offline sandbox.

More importantly, `RequestsOpenAccess = false` turns privacy from marketing copy into something anyone can verify in ten seconds in iOS Settings or in the [MIT source on GitHub](https://github.com/IgorVaryvoda/Ortholinear).

---

*If you want to inspect the code, try the [12 free downloadable `.ortholayout` files](/ortholinear/layouts/) (Big Keys, Colemak-DH, Dvorak, Workman, Programmer Symbols), or test the app on iPhone/iPad: [Ortholinear on the App Store](https://apps.apple.com/us/app/ortholinear-big-keys-keyboard/id6808996711?ppid=84b3d396-c2f6-44ea-aecb-f6543f6d0f26&pt=126383357&ct=hn&mt=8).*
