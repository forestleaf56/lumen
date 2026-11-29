# Lumen OS

A modern, console-style "operating system" that runs entirely in your browser from a single HTML file. Open `index.html` directly, or host it anywhere (e.g. GitHub Pages). No build step, no server, no dependencies.

## Features

- **Profiles:** register and sign in with a username and password (salted PBKDF2 hashes stored locally in the browser). Each profile has its own settings, saves, trophies and pet. Lock, sign out, restart and power off from the quick menu.
- **Games:** Neon Snake, Brick Blitz, Merge 2048, Sky Hopper, Pair Up and Tri-Tac, with high scores and play time.
- **Apps:** Browser, Pets, Music (live generative synth tracks), Trophies, Settings, Notes, Paint, Calculator and Clock (world clock, stopwatch, timer), plus your own web shortcuts.
- **Gamepad first:** D-pad/stick navigation, A select, B back, Start quick menu, Select search, LB/RB tabs, Y options, rumble, controller tester, Xbox/Nintendo layouts. Keyboard, mouse and touch work too.
- **Controller everywhere:** every app, game and menu works with a gamepad. Long pages scroll when there's nothing focusable nearby, the right stick scrolls, LT/RT page up/down, LB/RB switch tabs, sections, tracks and browser history. Wikipedia and Wiktionary open in a controller-friendly Reader mode (links and search included); other websites can be scrolled with the controller. Paint has a controller cursor (hold A to draw). Settings → Controllers has a full controller guide.
- **On-screen keyboard** for text fields when using a controller. While a controller is connected the phone's own keyboard never pops up.
- **Status bar:** time and date, network status and speed test, battery, controller indicator, notifications.
- **Fun:** a desktop pet that roams the home screen, wobbly jelly animations, confetti, 20 trophies, animated wallpapers, dark/light/OLED themes, screensaver.
- **Mobile friendly** in portrait and landscape, notch-safe.
- **Smooth performance:** a performance manager (Settings → Effects) with Auto / Quality / Smooth modes. Auto switches to Smooth if it detects sustained lag. Optional FPS counter.

Fullscreen is on by default and starts on your first click or key press (browsers require a gesture; controller buttons don't count).

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| Arrows | Move focus |
| Enter / Space | Select (A) |
| Esc | Back (B) |
| F1 or `` ` `` | Quick menu (Start) |
| `/` | Search (Select) |
| `[` `]` | Tabs, sections, back/forward (LB / RB) |
| PgUp PgDn | Page up / down (LT / RT) |
| Delete | Tile options (Y) |
| WASD, P | Move / pause in games |
