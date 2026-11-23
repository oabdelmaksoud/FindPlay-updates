# Find & Play — updates

Release files for **Find & Play**, a personal iPhone app for movies, series, live TV and live sports. Search for a
title, press **Play**, and the app finds a working stream from your own sources and plays it in its own player.

This repository holds **release files only**: signed interface bundles and IPA builds. There is no source code,
no keys and no personal data here.

<table>
  <tr>
    <td align="center"><img src="screenshots/home.jpg" width="200" alt="Home"><br><sub>Home</sub></td>
    <td align="center"><img src="screenshots/title.jpg" width="200" alt="Title page"><br><sub>Title page</sub></td>
    <td align="center"><img src="screenshots/player.jpg" width="200" alt="Player"><br><sub>Player</sub></td>
    <td align="center"><img src="screenshots/sources.jpg" width="200" alt="Quality, audio and source picker"><br><sub>Quality, audio &amp; server</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/live.jpg" width="200" alt="Live sports"><br><sub>Live &amp; upcoming events</sub></td>
    <td align="center"><img src="screenshots/channels.jpg" width="200" alt="Live channels"><br><sub>Live channels</sub></td>
    <td align="center"><img src="screenshots/discover.jpg" width="200" alt="Discover feed"><br><sub>Discover</sub></td>
    <td align="center"><img src="screenshots/settings.jpg" width="200" alt="Settings: all sources"><br><sub>Settings: all sources</sub></td>
  </tr>
</table>

## What the app does

* **Movies & series:** trending titles, Top 10, browsing by genre, network and language, search, cast pages, a
  watchlist, and resume where you left off.
* **One-tap play:** **Auto** picks the best working source. You can also pin a quality (4K to SD), an audio
  language or a specific server, and a source that fails is skipped.
* **Live TV:** live and upcoming sports events matched to the channels carrying them, plus thousands of channels
  you can filter by category, country and network, with a TV guide where one is available.
* **Discover:** a vertical feed of trailers and clips.
* **Your sources:** TMDB, several Xtream accounts (each switched on or off, in your order), Real-Debrid or TorBox,
  AIOStreams, verified public addons, and free live-TV providers. Everything runs on the phone; no server is
  needed.

## Install

1. Install [SideStore](https://sidestore.io) or [AltStore](https://altstore.io) on your iPhone (iOS 17 or later).
2. Add this source:

   ```
   https://github.com/oabdelmaksoud/FindPlay-updates/releases/download/sidestore-source/apps.json
   ```

3. Install **Find & Play** from the source.
4. Open **Settings** in the app and add your own TMDB key and any accounts you use.

## How updates work

| Update | Release | How it arrives |
| --- | --- | --- |
| Interface and engine (most changes) | `bundle-<version>` (the *latest* release) | Downloaded in the background at launch and used from the next launch |
| Whole app (native changes) | `app-<build>` | Through SideStore or AltStore, using the source above |

## Security

* Every interface bundle comes with a `manifest.json` and an Ed25519 signature, `manifest.sig`. The app holds only
  the public key and accepts a bundle only if the signature checks out and every file matches the SHA-256 hash in
  the signed manifest. The signing key never leaves the developer's Mac.
* A downloaded bundle is used from the next launch. If that launch fails to start the app, the app returns to the
  previous bundle automatically.
* Interface bundles can't change native code: they contain only `engine.js`, `web/` and `migrations/`.
* IPA builds are checked before publishing, so they contain no saved keys, logins or watch history.
* Keys and logins you enter in the app stay in the iPhone's Keychain.
