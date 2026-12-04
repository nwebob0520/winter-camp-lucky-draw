# Winter Camp 2027 Lucky Draw

A single-file, big-screen classroom and event raffle web app built for **Winter Camp 2027** — deployable directly on GitHub Pages or pasted into a Google Sites Full-Page Embed.

**Live App:** https://nwebob0520.github.io/winter-camp-lucky-draw/

## Features

- **2027 Winter Wonderland Gala Stage**: Aurora borealis backdrop, overhead spotlight beam, 3-depth snowfall, 16-bulb marquee frame, on-stage Quick Prize Picker (`🔑 Keychain`, `🔖 Bookmark`, `🎲 Board Game`, synced with Settings presets), weekly Session Drawn Counter & Per-Prize "How Many Left" Countdown Banner (`3` / `5` / `10` / `∞` or custom goal + `↺ New Session`), and a 3D-styled slot drum.
- **Full-Screen Winner Celebration Modal**: Theatrical reveal with rotating spotlight rays, prize banner, single and multi-winner (`1 / 3 / 5 / 10`) displays, multi-wave gold & frost confetti, `Extra Fireworks`, `Absent / Undo Last Draw`, and Spotlight Replay from the Winners Log.
- **Projector / Presentation Mode**: Toggle via header button or `P` shortcut to hide navigation chrome and show a floating control pill (`Spin`, Fullscreen `F`, Sound `M`, Exit `P`).
- **300+ Camper Roster Manager**: Single-name add, bulk paste with optional deduplication, `.txt`/`.csv` upload, 300-name sample loader, search/filter (`All`, `Eligible`, `Drawn`), and paginated grid rendering.
- **Winners Log & Export**: Searchable history, `Spotlight` replay, `Return to Pool`, `Copy List`, `Download CSV`, and `Reset All`.
- **Settings & Fairness**: Editable cloud-synced Quick Presets, `Normal` vs `Grand Suspense` spin modes, MC stage test effects (`Drumroll`, `Snow Burst`, `Fireworks`), Web Audio synthesizer SFX, `crypto.getRandomValues` Fisher-Yates selection, and Firebase Firestore room sync (`?room=WINTER-CAMP-2027` default) with automatic offline/local fallback.

## Usage

- **Online (GitHub Pages):** Open https://nwebob0520.github.io/winter-camp-lucky-draw/ (optionally append `?room=YOUR-ROOM` to isolate an event).
- **Google Sites Full-Page Embed:** Copy the contents of `index.html` into a Google Sites **Embed code** block.
- **Keyboard Shortcuts:** `Space` spins on the Draw Stage, `1`–`9` selects Quick Prizes on the Draw Stage, `P` toggles Projector Mode, `F` toggles Fullscreen, `M` toggles Sound, and `Esc` closes modals.
