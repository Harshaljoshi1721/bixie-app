<div align="center">

<img src="images/header.webp" width="100%" alt="Bixie">

<br>

### A calm little companion that lives in your Mac's notch.

![Coming soon](https://img.shields.io/badge/status-coming%20soon-5B9BC9) ![macOS 15 or later](https://img.shields.io/badge/macOS-15%2B-4A5568?logo=apple&logoColor=white) ![Swift 6](https://img.shields.io/badge/Swift-6-F05138?logo=swift&logoColor=white) ![Apple silicon and Intel](https://img.shields.io/badge/Apple%20silicon%20%2B%20Intel-universal-4A5568)

[Features](#features) · [Meet Bixie](#meet-bixie) · [Privacy](#privacy) · [Under the hood](#under-the-hood)

<br>

<img src="images/home.webp" width="100%" alt="Bixie's open island at the top of a Mac screen: the cloud character beside a clipboard tile and a battery tile">

</div>

<br>

Bixie is a small notch that's always there. Hover it and it opens in one smooth motion, with a friendly cloud on the left and two tiles you choose beside it. Your music, next meeting, files and clipboard are one glance away, and everything stays quiet until you need it.

It's a native Mac app: no web views, no account and no analytics.

> [!NOTE]
> Bixie isn't out yet. This page shows what it does. The source code is private.

## Features

| Feature | What it does |
| --- | --- |
| **Home tiles** | Pick any two: clock, now playing, next meeting, battery, weather, shelf or clipboard. The Smart tile shows whatever matters right now. |
| **Now playing** | Artwork, scrolling titles and controls for Music and Spotify. Bixie grooves along. |
| **Next meeting** | Your next calendar event, with a countdown in the small notch before it starts. |
| **File shelf** | Drop files on the notch to keep them close. Drag them out, email them or AirDrop them when you're ready. |
| **Clipboard history** | Off until you turn it on. Keeps the last 10 copied texts, in memory only. |
| **Volume and brightness** | Shown in the notch instead of the big macOS overlay. |
| **Weather** | Type your city once. When it rains there, it rains from Bixie too. |
| **Break reminder** | A gentle nudge after a long stretch at the screen. |

### Agent Team

<img src="images/team.webp" width="100%" alt="The Team tab: two Codex workers, Interface and Review, with what each one is doing">

Connect a Codex project and each worker gets its own colored Bixie. See what everyone is doing, open approvals right in the notch, and look back through History when the work is done.

### Teleprompter

<img src="images/teleprompter.webp" width="100%" alt="The teleprompter tab with a script and playback controls">

Write or paste a script and read it just below your camera. Adjust the speed and text size as you go.

## Meet Bixie

<img src="images/moods.webp" width="100%" alt="Eight of Bixie's moods: resting, petted, grooving, working, searching, Focus, busy Mac and low battery">

Bixie notices what your Mac is going through. It sweats when the processor is busy, looks worried when the battery is low and hops when a download finishes. It wears a sleep mask while a Focus is on, yawns late at night and cheers up on Friday afternoons. Click it to say hello.

## Privacy

- **No account and no analytics.** Bixie doesn't collect anything about you.
- **No permissions at first launch.** Accessibility, Calendar and Focus access are only asked for when you allow them in Settings.
- **The network is optional.** It's used only for features you turn on: weather, album artwork, Agent Team and update checks.

## Under the hood

- **Native:** Swift 6 with strict concurrency, SwiftUI and AppKit.
- **The island:** a borderless panel that hugs the notch, driven by a small, tested state machine. On a display without a notch, Bixie draws its own.
- **The character:** every face is drawn in code with SwiftUI `Canvas`, with no image files.
- **Light on your battery:** idle motion runs on Core Animation, and Bixie only redraws when something moves.
- **Sound:** 17 sounds made just for Bixie, from soft wood taps and glass chimes.

---

<div align="center">

Designed and built by [**Harshal Joshi**](https://github.com/Harshaljoshi1721)

Copyright © 2026 Harshal Joshi. All rights reserved.

</div>
