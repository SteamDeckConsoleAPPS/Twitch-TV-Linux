# Twitch TV for Linux

The original Twitch television interface in a Linux host with fullscreen and controller-friendly navigation.

**Working preview.** The original guest TV Home and live catalogue render in the Linux host. The gallery documents these screens; packaged stream playback, account pairing and controller behavior need further device testing.

[Ελληνικά](README.el.md) · [All apps](https://github.com/SteamDeckConsoleAPPS) · [Releases](https://github.com/SteamDeckConsoleAPPS/Twitch-TV-Linux/releases)

<!-- release-status:start -->
**AppImage:** [Download 0.1.0-preview.1](https://github.com/SteamDeckConsoleAPPS/Twitch-TV-Linux/releases/tag/v0.1.0-preview.1) for Linux x86_64. The release includes the image, build information and SHA-256 checksums. Package checks passed; physical Steam Deck playback remains a separate test.
<!-- release-status:end -->

## Features

- Original provider-served TV frontend and service menus.
- Private application profile; no account or token is included.
- Keyboard, mouse and standard-controller translation.
- Proportional TV layout, F11 fullscreen and Steam Gaming Mode detection.
- Renderer sandbox, context isolation and restricted external navigation.

## Screenshots

<table>
<tr><td width="50%"><img src="docs/screenshots/twitch-tv-guest-home.png" alt="Original Twitch TV guest Home and live catalogue." width="480" /><br />Original Twitch TV guest Home and live catalogue.</td><td width="50%"><img src="docs/screenshots/twitch-tv-consent.png" alt="Original Twitch cookie and advertising choices." width="480" /><br />Original Twitch cookie and advertising choices.</td></tr>
</table>

## Try on Steam Deck / Linux

When a verified AppImage asset is available, make it executable and open it once in Desktop Mode. Add it to Steam as a native Linux non-Steam game, **without Proton**. Use the provider's ordinary sign-in screens. First setup needs internet access; some playback runtimes request one restart.

If FUSE is unavailable, `--appimage-extract-and-run` is the fallback for supporting AppImages. Keep sandboxing enabled. Each app, build and handheld needs its own physical-device test; a development-PC playback result is a separate milestone.

## Controls

D-pad / left stick → arrows · A → Enter · B → Back where supported · F11 → fullscreen. Physical-controller behavior remains app/build dependent.

## Validation and limits

Account pairing, stream quality, long viewing sessions and physical Steam Deck operation need repeatable coverage in the packaged candidate. A rendered catalogue alone does not establish playback. The host keeps its real Linux/Electron User-Agent and does not inject a manufacturer bridge.

[Research and verification](docs/research.md)

<details>
<summary>Source development</summary>

Use the runtime version pinned by this repository and Node.js 22.12+.

```sh
npm ci
npm test
npm run check
npm start
```

`--fullscreen` requests fullscreen. `--native-input` disables the added controller translator. The source check opens no window or account session.

</details>

## License and credits

Host and controller source: MIT, SteamDeckConsoleAPPS contributors. Twitch and its service interface, content and trademarks belong to their respective owners. This independent project is not affiliated with Twitch or Amazon.
