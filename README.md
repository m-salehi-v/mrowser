# mrowser — Android TV Browser for Streaming Video

> A sideload-only **Android TV browser** for **watching video from websites your TV has no app for**. It detects the page's video stream automatically (**HLS**, **DASH**, or a plain video file) and plays it in a proper native **Media3 / ExoPlayer** player — correct **A/V sync**, quality and audio-track selection, and **subtitles you can retime while watching** — with a **D-pad-driven virtual mouse cursor** to get you there from the remote. No Google Play Services required.

<!-- Badges: update the owner/repo path once the repository is public. -->
[![Build](https://github.com/m-salehi-v/mrowser/actions/workflows/build.yml/badge.svg)](https://github.com/m-salehi-v/mrowser/actions/workflows/build.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Latest release](https://img.shields.io/github/v/release/m-salehi-v/mrowser?include_prereleases&sort=semver)](https://github.com/m-salehi-v/mrowser/releases)
[![Platform: Android TV](https://img.shields.io/badge/platform-Android%20TV-success.svg)](#requirements)

---

## What is mrowser?

**mrowser** (`net.mrowser`) is a lightweight, open-source **smart TV web browser** built specifically for **Android TV** and the **D-pad remote**. Its point is **streaming video from sites the TV has no app for**: open a site, start its video, and mrowser hands the stream to a real player instead of the WebView — so a whole film stays in sync. Everything else in the app exists to make that possible from a remote.

> **mrowser hosts no content and breaks no DRM.** It ships with no preset sites or bookmarks, and it only replays the standard streams (HLS, DASH, or a plain video file) that the page you are visiting has already loaded in your own browser session — DRM/Widevine-protected content stays in the WebView. See [Scope of use & disclaimer](#scope-of-use--disclaimer).

### The problem it solves

Watching video on Android TV means **whatever apps the store carries**. A site with the video you want and no app to match is effectively unreachable:

- Most TV apps are walled gardens. There is no good way to just *open a website* and watch its video.
- The handful of TV browsers that exist play video **inside the WebView**, whose built-in player gives **poor audio/video sync** — lips drift, audio lags, subtitles slip.
- Websites assume a mouse and a touchscreen. A **D-pad remote** can't click links, hover menus, or hit a tiny play button.

mrowser fixes all three:

1. **Find the real stream automatically.** As you browse, mrowser **sniffs the page's network traffic for a video stream** — an HLS manifest (`.m3u8`), a DASH manifest (`.mpd`), or a plain video file (`.mp4`, `.m4v`, `.webm`, `.mkv`) — and surfaces a play chip the moment one appears. See the [FAQ](#faq) for what is not covered.
2. **Play it properly.** The stream is handed to a **native Media3 / ExoPlayer** activity — with the session's User-Agent, Referer and cookies attached so it keeps working — for **correct A/V sync**, quality / audio-track selection, and **live, nudgeable subtitle timing**. Not the WebView's player.
3. **Get there with a D-pad.** A **virtual mouse cursor** is driven entirely by the remote's directional pad and OK button, so any mouse-and-pointer website becomes navigable from the couch.

### What it is optimized for

- **Streaming video from ordinary websites** — the whole pipeline, from sniffing the page's stream to native playback, exists for this.
- **Correct A/V sync** via native ExoPlayer instead of the WebView player, so a two-hour film does not drift.
- **Side-loaded subtitle support** (VTT and SRT) with a **live timing nudge** (±0.5s per press) — fix out-of-sync subtitles without rebuffering.
- **Android TV and D-pad remotes** — no touchscreen, no mouse, no keyboard assumed.
- **Low-power TV hardware** — plain Kotlin, framework `Activity` + XML layouts, **no AndroidX/Compose** beyond Media3, single Gradle module.
- **No Google Play Services** — fully sideload-only; works on de-Googled and minimal Android TV builds.

---

## Demo

![mrowser: playing a web page's video in the native player, shifting its subtitles live, downloading a file, and switching to desktop mode and zoom](docs/screenshots/demo.gif)

*Play on a web page → the stream is detected and handed off to the native Media3 player → the app-rendered subtitles are shifted live with **Subtitle delay** while the film keeps playing → a file downloads (new in 1.5) → desktop site and zoom. Recorded on an Android TV device; the page serves Sintel (© Blender Foundation, CC BY) with a side-loaded subtitle track.*

---

## Screenshots

| Home screen | Native player with live subtitle sync |
| --- | --- |
| ![mrowser home screen — address bar, History, Downloads, Settings, and a favorites grid](docs/screenshots/home.png) | ![mrowser native player showing the sub-sync box (CC button and Subtitle delay +2.0s) over a subtitled scene from Sintel](docs/screenshots/player-sub-sync.png) |
| D-pad-friendly launcher: address bar, favorites grid, History, Downloads and Settings. | Stream handed off to Media3/ExoPlayer; the top-left **sub-sync box** toggles subtitles and shifts their timing with **Subtitle delay** (±0.5s per press) live — no rebuffer. |

---

## Features

- **D-pad mouse cursor** — a remote-driven virtual pointer (`CursorLayout` + `CursorController`) for sites a remote normally can't navigate; adjustable cursor speed.
- **Automatic stream detection and handoff** — the browser sniffs every WebView request, classifies media URLs (**HLS** `.m3u8`, **DASH** `.mpd`, or a progressive `.mp4`/`.m4v`/`.webm`/`.mkv` file), and auto-opens the stream in the native player when one appears (toggle off if you prefer a manual play chip). A manifest outranks a plain file, so a page that serves a preview clip next to a real stream still hands off the stream.
- **Native Media3 / ExoPlayer playback** — correct **A/V sync**, with in-player **quality**, **audio-track**, and **playback-speed** selection in the player's settings gear.
- **Live subtitle sync** — the app renders side-loaded subtitles itself (VTT **and** SRT) so you can nudge their timing **±0.5s per press** (clamped to ±30s) **instantly, with no rebuffer** — solving the classic "subtitles are a second behind" problem ExoPlayer can't fix live.
- **Smart subtitle labelling** — side-loaded tracks carry no language metadata, so mrowser infers a readable name (English, Persian, …) from the subtitle URL, else a generic `Subtitle N`.
- **Search from the address field** — type an address or just words: anything that doesn't read as an address goes to your search engine (DuckDuckGo by default; Google, Bing, Brave Search or Startpage in Settings).
- **Home screen with favorites** — a favorites grid; add/remove the current page with the ★ button. Export them to a file, and import that file or a `bookmarks.html` exported from Chrome, Firefox, Edge or Safari.
- **Browsing history** — newest-first, deduplicated, with relative "Nm ago" labels; long-press to favorite.
- **Ad blocking** — requests to ~90k known ad and pop-under hosts (OISD small + HaGeZi Pop-Up Ads, bundled and refreshed weekly) are answered with an empty stand-in, and a `window.open` or in-page redirect to one of them is refused while the page stays put. Per-site allow from the chrome bar, blocked counter, never touches the video stream itself.
- **System browser registration** — links from other apps offer mrowser in the chooser, and one arriving while it runs navigates the page you are on instead of stacking a second browser. A link that belongs to another app (`market://`, `mailto:`, `intent://`, …) is handed to the system when you click it rather than dead-ending on the WebView's error page.
- **Downloads** — a file a site offers is saved to the device's `Downloads/` folder once you confirm it, with the page's cookies attached. The **Downloads** page shows progress, speed and time left, and plays a video in the native player, opens a file, retries a failed download, or installs an APK through Android's own installer.
- **Desktop site and zoom** — the ⋯ menu in the chrome bar switches a site to its desktop version and zooms the page from 50% to 200%, both remembered per site; a Settings switch makes desktop the default.
- **Loading feedback and error screen** — a thin red line and a ring round the cursor while a page loads; a page that fails to load says why in plain words (no internet, site not found, certificate problem, server error, …) with **Try again**, **Go back** and **Home**, instead of a blank or grey page.
- **Pop-up handling** — a window the user opens loads in the current window (there are no tabs) unless its destination is a known ad host; `target="_blank"` links still work and BACK returns you.
- **Global settings** — auto-open-player, display-mode matching, block-pop-ups, block-ads, search engine, desktop-site-by-default, and cursor-speed, applied live with no restart.
- **Fullscreen HTML5 video** support in the WebView for sites that need it.
- **D-pad chrome bar** — address bar summoned with **MENU** or a held **BACK**, taking an address or a search, plus a ★ favorite toggle, a shield button that allows/blocks ads per site and shows a blocked-request count, History, Downloads and the ⋯ page menu.
- **Netflix-style dark UI**, brand red `#E50914`.
- **Sideload-only, no Google Play Services**, `minSdk 23`.

---

## How it works

The core pipeline is **browse → sniff → handoff → play**:

```
WebView (D-pad cursor)
   │  every resource request
   ▼
SniffingWebViewClient ──▶ StreamSniffer ──▶ MediaUrlClassifier
   │                         (off UI thread)   (.m3u8 → HLS, .mpd → DASH,
   │                                            .mp4/.mkv → file, .vtt/.srt → subtitle)
   │  first stream
   ▼
onStreamAvailable ──▶ play chip + automatic handoff
   │
   ▼
bestRequest()  (StreamCandidateSelector picks manifest + subtitle tracks,
   │            attaches User-Agent / Referer / Cookie headers)
   ▼
HandoffController ──▶ serializes PlaybackRequest ──▶ PlayerActivity
                                                       (Media3/ExoPlayer + app-rendered subtitles)
```

1. **Browse.** You drive a virtual mouse cursor with the D-pad over a normal `WebView`.
2. **Sniff.** `SniffingWebViewClient` forwards every resource request to `StreamSniffer`, which classifies each URL with the pure `MediaUrlClassifier` (extension-based: `.m3u8` → HLS, `.mpd` → DASH, `.mp4`/`.m4v`/`.webm`/`.mkv` → progressive file, `.vtt`/`.srt` → subtitle) and accumulates candidates. A `.mp4` is both a whole film and the segment container of fMP4 HLS/DASH, so the filename decides which it is.
3. **Handoff.** On the first manifest, a play chip appears and (unless auto-open is off) `HandoffController` serializes a `PlaybackRequest` — stream + subtitle tracks + playback headers — and launches `PlayerActivity`. A plain video file is the weakest signal, so it announces only after a 1.5s grace window — a manifest arriving inside it wins the handoff.
4. **Play.** ExoPlayer plays the stream with correct A/V sync — the container is declared by MIME type rather than guessed from the URL, since a query string can hide the extension. **BACK returns to the browser** (the WebView pauses during playback). Subtitles are **rendered by the app, not the player**, so a ~150ms ticker can push cues at `currentPosition + offset` into the `SubtitleView` — which is why the **sub-sync box** can nudge timing live.

Throughout, **pure decision/parsing/geometry logic is separated from Android glue** so it can be unit-tested on the JVM without a device (`MediaUrlClassifier`, `StreamCandidateSelector`, `SubtitleCueParser`, `ActiveCueFinder`, `CursorGeometry`, and more).

---

## Installation (sideload on Android TV)

mrowser is **sideload-only** — it is not on the Play Store and needs no Google Play Services.

1. Download the latest `app-release.apk` from the [**Releases**](https://github.com/m-salehi-v/mrowser/releases) page.
2. Get the APK onto your Android TV device using any of:
   - a USB stick + a file manager app, or
   - a sideloading helper app (e.g. "Send files to TV" / "Downloader"), or
   - `adb install app-release.apk` from a computer.
3. When prompted, allow **install from unknown sources** for the installer app.
4. Launch **mrowser** from the Android TV launcher (it registers as a Leanback launcher app).

No ADB is strictly required — copying the APK to the device and opening it works.

### Update notices

mrowser checks GitHub for a new stable release once a day and, when there is one, shows a quiet
**Update available** line at the bottom of the home screen. Opening it shows the release notes and
a **Download** button that saves the APK to your `Downloads/` folder. Your settings, favorites and
history are kept — the new APK is signed with the same key, so it updates in place.

The APK then appears on mrowser's **Downloads** page. **Install** there hands it to Android's own
installer, which shows the app and asks you to confirm; the first time, Android also asks you to
allow installs from mrowser. Nothing is ever installed without your press. A file manager works
too, and Obtainium below — the dialog's **Automatic updates** button sets it up — keeps mrowser
updated for you.

### Automatic updates with Obtainium

[Obtainium](https://github.com/ImranR98/Obtainium) installs apps directly from GitHub Releases and keeps them updated — no store account, no Play Services. Add mrowser as an app source with this URL:

```
https://github.com/m-salehi-v/mrowser
```

---

## Usage / remote controls

mrowser is driven entirely by a standard **D-pad remote** (directional pad + OK + BACK, plus MENU where the remote has one).

| Control | Action |
| --- | --- |
| **D-pad arrows** | Move the virtual mouse cursor (with acceleration and edge detection) |
| **OK / Center** | Click at the cursor position |
| **OK long-press** | Toggle between **CURSOR** mode (free pointer) and **FOCUS** mode |
| **D-pad held at the top / bottom edge** | Scroll — at the cursor, so an overlay or cookie dialog with its own scrollbar scrolls too |
| **MENU** *or* **BACK long-press** | Open the chrome / address bar to type an address or a search. Many TV remotes (e.g. the Mi Box 4K) have no MENU key — hold BACK for 500ms instead. |
| **BACK** (tap) | Step back: chrome bar → WebView history → "Close this page?" → home |
| **★ (favorite button)** | Add/remove the current page to favorites |
| **Shield button** | Allow/block ads on the current site (shows a blocked-request count) |
| **Downloads button** | Open the Downloads page (a ring fills on it while something downloads) |
| **⋯ (page menu)** | **Desktop site** switch and **Zoom** for the current site (LEFT/RIGHT steps the zoom, OK resets it) |

In the **native player**:

| Control | Action |
| --- | --- |
| **BACK** | Return to the browser (re-enter later via the play-synced chip) |
| **Settings gear** | Quality / Audio track / Playback speed |
| **CC button** (sub-sync box, top-left) | Toggle subtitles on/off and pick a track |
| **`[−]` / `[+]`** (sub-sync box) | Nudge subtitle timing by ±0.5s (live, no rebuffer) |

On the **Downloads page**, OK runs a row's action (**Play**, **Install**, **Open** or **Retry**); hold OK or press MENU for Cancel download, Delete file, Remove from list and Copy link.

The **home screen** offers a favorites grid, an address/search field, browsing **History**, **Downloads** (its icon turns red while something downloads), and **Settings** (auto-open-player, match frame rate and resolution, block pop-ups, block ads, search engine, desktop site by default, cursor speed, an ad-block-lists attribution row, and favorites export/import).

> For the full, authoritative control scheme and edge cases, see the milestone specs and plans in [`docs/superpowers/`](docs/superpowers/).

---

## Building from source

**Toolchain:** JDK 17 · AGP 9.1.1 (built-in Kotlin) · Gradle 9.3.1 · `compileSdk 36` / `minSdk 23` / `targetSdk 34`. You need the SDK packages `platforms;android-36` and `build-tools;36.0.0`. Dependency versions are pinned in `gradle/libs.versions.toml` (version catalog).

```bash
./gradlew test               # unit tests (JVM, no device needed)
./gradlew assembleDebug      # debug APK   -> app/build/outputs/apk/debug/
./gradlew assembleRelease    # signed APK  -> app/build/outputs/apk/release/  (needs keystore.properties; unsigned if absent)
```

Run a single test class:

```bash
./gradlew test --tests "net.mrowser.stream.MediaUrlClassifierTest"
```

**Release signing.** Release builds read a gitignored `keystore.properties`; if absent, the release APK is produced unsigned. CI builds a **signed** APK on a published GitHub Release using the repository secrets `KEYSTORE_BASE64`, `STORE_PASSWORD`, `KEY_ALIAS`, and `KEY_PASSWORD`. See [`.github/workflows/build.yml`](.github/workflows/build.yml).

---

## Tech stack

- **Language:** Kotlin (single Gradle module `:app`)
- **UI:** framework `Activity` + XML layouts in `res/layout` — **no AndroidX/Compose** beyond Media3
- **Playback:** AndroidX **Media3 / ExoPlayer** (`media3-exoplayer`, `media3-exoplayer-hls`, `media3-exoplayer-dash`, `media3-ui`)
- **Streaming:** HLS, DASH, and progressive video files, detected by an in-app network sniffer over the `WebView`
- **Build:** Gradle (Kotlin DSL), AGP 9.1.1, version catalog, GitHub Actions CI
- **No Google Play Services**, no analytics, no bundled content
- **Tests:** JUnit on pure Kotlin modules (`app/src/test/`)

---

## Requirements

- **Android TV** (registers as a Leanback launcher app; also runs on phones/tablets as a landscape browser)
- **Android 6.0+** (`minSdk 23`, `targetSdk 34`)
- **No Google Play Services** required
- Permissions: Internet, storage on Android 9 and older (for downloads), and permission to ask Android to install apps you download

---

## FAQ

**Is mrowser a free, open-source Android TV browser?**
Yes. It is MIT-licensed and distributed only as a sideloaded APK from GitHub Releases — there is no Play Store listing and no account required.

**Why does it need a separate native player instead of just playing video in the browser?**
Android TV WebViews play video with **poor A/V sync** — audio drifts out of step with the picture. mrowser detects the page's stream and plays it in a native **Media3 / ExoPlayer** activity, which keeps audio and video in sync.

**How do I move the cursor on Android TV without a mouse?**
mrowser provides a **D-pad virtual mouse cursor**: the remote's arrow keys move an on-screen pointer and OK clicks. This makes pointer-and-mouse websites usable from a TV remote.

**Does it work on every site?**
It works on sites that stream over **HLS** (`.m3u8`), **DASH** (`.mpd`), or a plain video file (`.mp4`, `.m4v`, `.webm`, `.mkv`) — which is most of the streaming web. Two things stay out of scope: **DRM/Widevine** content remains in the WebView by design, and detection is by URL, so a site whose stream URLs carry no recognizable extension (YouTube among them) is not handed off. In both cases the page still loads and its video still plays in the browser — you just do not get the native player, and so not the A/V-sync fix.

**What is the "stream sniffer"?**
As you browse, mrowser inspects the page's network requests and recognizes HLS manifests (`.m3u8`), DASH manifests (`.mpd`), plain video files (`.mp4`, `.m4v`, `.webm`, `.mkv`) and subtitle files (`.vtt`, `.srt`). When it sees a video stream it offers to hand it off to the native player. A manifest is preferred over a plain file, and segments of a larger stream are told apart from a whole film by their filename.

**Does the ad blocker block everything?**
No. It blocks by **host**: requests to ~90k known ad and pop-under domains are dropped, and being sent to one of them by a click-hijack is refused. It does not hide empty ad slots (no cosmetic filtering) and cannot block ads served from the same host as the content, as YouTube does. The page's own video stream is never touched. Turn it off per site with the shield in the chrome bar, or globally in Settings.

**Why do online ad-blocker tests score mrowser badly?**
Because they infer "blocked" from a request *failing*. mrowser answers a blocked request with an empty stand-in (a 1×1 GIF, an empty script) and HTTP 200, so the page sees a successful load rather than an error — that is deliberate, since an outright failure fires a page's `onerror` handlers and breaks iframe layouts. The same property keeps anti-adblock detectors quiet. The blocked counter on the shield is the real measure of what was stopped.

**Can I open links from other apps in mrowser?**
Yes. mrowser registers as a system browser, so an `http`/`https` link from another app offers it in the chooser and it appears under the system's browser category; a link arriving while it is already running navigates the page you are on. Only ordinary web addresses are followed — a `file:` or `javascript:` URL handed in from another app is refused.

**Can mrowser download files?**
Yes — a file a site offers for download (an APK, a PDF, a video sent as an attachment) is saved to `Downloads/` after you confirm it, and listed on the Downloads page. It does not download or record HLS/DASH streams; those play in the native player.

**Can I bring my bookmarks from another browser?**
Yes. Export them from Chrome, Firefox, Edge or Safari as `bookmarks.html`, then use **Settings → Import favorites**; folders are flattened into the favorites grid. Import needs a file picker, which some TV boxes do not ship.

**My subtitles are out of sync — can I fix that?**
Yes. mrowser renders side-loaded subtitles itself, so the **sub-sync box** in the player lets you nudge subtitle timing by ±0.5s per press (up to ±30s), applied **instantly without rebuffering** — true **ExoPlayer subtitle sync** that the underlying player can't do on its own.

**Does it work without Google services / on de-Googled TVs?**
Yes. mrowser has **no Google Play Services** dependency. It needs Internet, storage on Android 9 and older (for downloads), and permission to ask Android to install apps you download.

**What subtitle formats are supported?**
Side-loaded **WebVTT (.vtt)** and **SubRip (.srt)** tracks discovered alongside the stream. Embedded/HLS-muxed text tracks are intentionally dropped (these sites use side-loaded VTT, which are the ones that need live sync).

**Does mrowser come with any content or preset streaming sites?**
No. It is a general-purpose browser with no bundled content and no preset sites. You are responsible for the content you choose to access and for complying with applicable law.

**Will it run on my phone?**
It targets Android TV but runs on any Android 6.0+ device in landscape; the experience is built around a D-pad remote.

---

## Contributing

Contributions are welcome. A good workflow:

1. Read [`CLAUDE.md`](CLAUDE.md) and the relevant milestone plan in [`docs/superpowers/`](docs/superpowers/) before changing cursor input or the handoff pipeline — they document the intended control scheme and edge cases.
2. Keep the **pure-logic / Android-glue split**: put decision, parsing, and geometry in plain Kotlin objects/classes (with JVM unit tests) and keep Android code thin.
3. Run `./gradlew test` and `./gradlew assembleDebug` before opening a PR — CI runs both on every push and pull request.
4. Follow conventional-commit style messages and keep changes focused.

Issues and feature requests are tracked on the GitHub [issue tracker](https://github.com/m-salehi-v/mrowser/issues).

---

## Support the project

mrowser is free and built in spare time. If it is useful to you, these all help:

- **Star the repository** — it is how other people find it.
- **Report what breaks** — a site whose stream isn't detected, or a TV box where something misbehaves, is worth an [issue](https://github.com/m-salehi-v/mrowser/issues).
- **Donate in crypto:**

| Coin | Network | Address |
| --- | --- | --- |
| USDT | TRON (TRC-20) | `TU3mJBpHnsjttf4L2B7fQV9cNKfR7Tx9RQ` |
| USDT / ETH / BNB | BNB Smart Chain (BEP-20) or Ethereum (ERC-20) | `0xbAAF33501f9121341686eeb8BE248fe82d380d04` |
| BTC | Bitcoin | `bc1qa782jwxfwg9h9k3t0lskwmd3hsf5cq6mzsa24m` |

Send each coin **only on the network listed next to it** — a transfer on a different network is lost.

---

## Scope of use & disclaimer

mrowser is a **general-purpose web browser**. It hosts, bundles, indexes, and links to **no content** — it ships with no preset sites and no default bookmarks; every site you visit is one you type in yourself.

Technically, it renders pages in a standard Android `WebView` and — like a browser's built-in developer tools — observes the page's own network requests to detect a standard stream — an **HLS** or **DASH** manifest, or a plain video file — so it can play it in a native player with correct A/V sync. **It does not circumvent DRM or any technological protection measure** (DRM/Widevine content remains in the WebView), and it does not download, record, or redistribute streams.

Use mrowser **only to access content you are authorized to access**, and in compliance with applicable law and the rights of content owners. The authors do not endorse or condone copyright infringement or unauthorized access to protected content. The software is provided **"as is", without warranty of any kind** — see [LICENSE](LICENSE).

---

## License

Released under the **MIT License** — see [LICENSE](LICENSE). Bundled block lists are GPL-3.0; see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

---

## Acknowledgements

mrowser was built with substantial help from **Anthropic's Claude** (via **Claude Code**). Architecture, planning docs in `docs/superpowers/`, much of the Kotlin implementation, and this README were produced in collaboration with Claude, with human direction and review. We're noting this honestly because the project's design and code genuinely reflect that collaboration.

Built on the AndroidX **Media3 / ExoPlayer** library for HLS, DASH and progressive playback.

---

## Star History

<a href="https://www.star-history.com/?repos=m-salehi-v%2Fmrowser&type=date&legend=top-left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=m-salehi-v/mrowser&type=date&theme=dark&legend=top-left" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=m-salehi-v/mrowser&type=date&legend=top-left" />
    <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=m-salehi-v/mrowser&type=date&legend=top-left" />
  </picture>
</a>
