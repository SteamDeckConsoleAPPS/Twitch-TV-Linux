# Artifact findings and verification boundary

## Evidence ledger

| Item | Observed fact | Limit |
| --- | --- | --- |
| Original package | LG Twitch 11.0.0, web launcher with a remote TV destination | Original packages and proprietary resources are retained privately, outside the source repository. |
| TV entry | `https://lavender-iyymhlrjmtdazys11.tv.twitch.tv/?lnchv=lsr-b427060` | A public entry is not a promise of service availability or account entitlement. |
| Linux UI observation | Original Home/Browse/Search/Sign In and live catalog at 1280×720 | No account pairing or media playback action was performed. |
| Input layer | Standard-controller mapping, neutral gate, direction repeat, focus loss and disconnect tested with synthetic controllers | Real Steam Deck/controller service behavior is pending. |
| Source runtime | Electron 44.8.0 pinned for this preview | UI research used an isolated Linux Electron host; there is no protected-playback certification claim. |

The observed launcher source checks the TV deployment health and redirects to the remote entry. The current public deployment serves a Next.js TV application. A plaintext source map helped identify the launcher structure; the normal authorized application-file reader confirmed the actual compiled destination without exporting content keys. Linux rendered the original TV home with its real User-Agent and no manufacturer shim. Only error-reporting telemetry was blocked during the bounded observation; actual stream delivery remains untested.

## Source and research separation

Published files are the independent host, input translator, tests, documentation and any approved non-sensitive screenshot. Original IPKs, native TV libraries, protected or recovered service bundles, source maps, pairing codes, cookies, account profiles and raw diagnostics stay in ignored private research storage. None is required by the public host startup.

## Next validation

1. Run this exact source host and exercise original menus with keyboard/controller.
2. Let the user perform normal service account pairing, then verify one playback session.
3. Record runtime version, actual codec/resolution and failures using bounded non-sensitive diagnostics.
4. Test physical Steam Deck Desktop/Gaming Mode before making release-readiness claims.
