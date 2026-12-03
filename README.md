# Twitch TV for Linux

A small, independent Linux host for the original Twitch TV interface, with fullscreen viewing and controller-friendly navigation. The interface loads from the service, so its design and catalog can update remotely.

![Original Twitch TV home running in the Linux test host](assets/screenshots/home.png)

**Preview status:** the original TV interface has been observed in a sandboxed Linux test host. The guest TV home and live catalog rendered after rejecting optional cookies. Account sign-in, stream playback and physical Steam Deck operation still need end-to-end testing.

[Ελληνικά](README.el.md) · [Research and verification](docs/research.md)

## Features

- Original remote TV interface and service menus.
- Private application profile that keeps its own sign-in state.
- Keyboard, mouse and standard controller input.
- A consistent 1280×720 TV layout, fitted inside desktop or fullscreen windows.
- Automatic fullscreen entry when launched from Steam Gaming Mode.
- Sandboxed renderer, isolated preload and restricted service origins.

## Run from source

Requires Linux, Node.js 22.12 or newer, npm and the desktop libraries required by Electron 44.8.0.

```bash
git clone https://github.com/SteamDeckConsoleAPPS/Twitch-TV-Linux.git
cd Twitch-TV-Linux
npm ci
npm start
```

```bash
npm start -- --fullscreen
npm run check
npm test
```

`check` reads only the public application files; it opens no window and creates no account profile. This repository currently provides source code. There is no AppImage release yet.

## Controls

| Input | Host mapping |
| --- | --- |
| D-pad / left stick | Arrow keys |
| A | Enter / select |
| B | Escape / back |
| F11 | Toggle fullscreen |
| F5 | Reload the TV interface |

Release the controller buttons and stick after startup or focus changes. The input layer pauses when the window loses focus. If a service already handles the controller directly, use `npm start -- --native-input` to disable the host translator. Individual service actions still need testing on real hardware.

## Accounts and playback

Sign in through the original service interface. Twitch handles authentication and access to content. The host ships no account session, application bootstrap credential, TV certification file or content key. User data is stored privately under `${XDG_CONFIG_HOME:-~/.config}/twitch-tv-linux`.

The Twitch host uses its real Linux/Electron User-Agent and the public TV entry identified from the original application launcher. No manufacturer bridge is injected.

Playback resolution, DRM support and service availability are not established by a successful UI load. The pinned stock Electron runtime includes no custom Widevine provisioning code in this project.

## Startup troubleshooting

Chromium sandboxing stays enabled. On systems that restrict unprivileged user namespaces, Electron may require an administrator-configured sandbox helper or a distribution policy change. The launcher never retries with `--no-sandbox`. Keep any manually configured `CHROME_DEVEL_SANDBOX` helper appropriate to the exact runtime you install.

## Roadmap

- [x] Identify the original TV entry and document its platform boundary.
- [x] Observe original TV UI rendering on Linux.
- [x] Add an isolated source host and controller input tests.
- [ ] Verify all menus and account pairing in the source host.
- [ ] Verify one complete playback session and report codec/resolution limits.
- [ ] Test Desktop and Gaming Mode on a physical Steam Deck.
- [ ] Package a reproducible Linux release after those checks.

## License and credits

Host and controller source: MIT, SteamDeckConsoleAPPS contributors. Twitch and its service interface, content and trademarks belong to their respective owners. This independent project is not affiliated with Twitch or Amazon.

<!-- screenshots:start -->

## Screenshots

<table>
<tr><td width="50%"><img src="docs/screenshots/twitch-tv-guest-home.png" alt="Original Twitch TV guest home and live catalog; stream playback is not demonstrated." width="480" /><br />Original Twitch TV guest home and live catalog; stream playback is not demonstrated.</td><td width="50%"><img src="docs/screenshots/twitch-tv-consent.png" alt="Original Twitch cookie and advertising choices." width="480" /><br />Original Twitch cookie and advertising choices.</td></tr>
</table>

<!-- screenshots:end -->

