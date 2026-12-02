# 🚤 River Rush

A fast, top-down boat racing game that runs in your browser. Steer down a winding river, dodge rocks, logs and buoys, and race up to two friends on the same keyboard.

**▶ Play it here:** `https://<your-username>.github.io/<repo-name>/` *(replace with your GitHub Pages link)*

No install, no download, no internet needed after it loads. It's a single `index.html` file.

---

## Features

- **1, 2 or 3 players** on one screen, in side-by-side split screen. Every player races the exact same course.
- **Three game modes**
  - **Time limit** (60 / 90 / 120 s): whoever goes the furthest wins.
  - **Distance** (500 / 1000 / 2000 m): first across the finish line wins.
  - **Unlimited**: an endless river. Play until you quit.
- **Obstacles:** rocks, drifting logs, and buoy lines with a gap to squeeze through.
- **Boost pads:** yellow arrow pads give a short burst of speed.
- **Crashes cost you:** hit an obstacle or the riverbank and you're stuck for **3 seconds** before you respawn.
- **🌊 Tsunami mode (optional):** every 20 seconds a wave sweeps down the river and pushes every boat backward.
- **Gets harder as you go:** the river narrows and obstacles get denser the further you travel.
- **Personal bests** are saved in your browser for single-player runs.
- **Touch controls** appear automatically on phones and tablets.

## Controls

| Player | Gas | Brake | Steer left | Steer right |
|---|---|---|---|---|
| Player 1 | `W` | `S` | `A` | `D` |
| Player 2 | `↑` | `↓` | `←` | `→` |
| Player 3 | `U` | `J` | `H` | `K` |

- In single-player, either **WASD** or the **arrow keys** work.
- **Esc** or **P** pauses the game.
- **Enter** starts a race from the menu.
- On touch screens, use the on-screen **◀ ▶ ▼ ▲** buttons. For multiplayer on a phone, turn it sideways.

Your boat keeps cruising forward even when you let go of the gas, so you can play with just steering.

## How to play locally

1. Download or clone this repository.
2. Double-click `index.html`. It opens in your web browser.

That's it. Any modern browser works, including Chrome, Edge, Firefox and Safari.

## Hosting on GitHub Pages (free)

1. Push this repository to GitHub as a **public** repo.
2. Go to **Settings → Pages**.
3. Under *Build and deployment*, choose **Deploy from a branch**, select **main** and **/ (root)**, then click **Save**.
4. After a minute or two, your game is live at `https://<your-username>.github.io/<repo-name>/`.

## Tweaking the game

The main tuning values are constants near the top of the `<script>` in `index.html`:

| Constant | What it controls | Default |
|---|---|---|
| `MAXS` | Top speed | `330` |
| `CRUISE` | Speed when not pressing gas or brake | `150` |
| `STEER` | How quickly boats move sideways | `230` |
| `CRASH_WAIT` | Seconds stuck after a crash | `3` |
| `WAVE_EVERY` | Seconds between tsunami waves | `20` |
| `WAVE_PUSH` | How far a wave pushes you back (10 = 1 m) | `160` |

## Tech

- Plain HTML, CSS and JavaScript, drawn on a `<canvas>`.
- No libraries, frameworks, images or sound files. Graphics are drawn in code and sounds use the Web Audio API.
- The layout adapts to any screen size, so it can later be wrapped as an Android or iOS app (for example with [Capacitor](https://capacitorjs.com/)).
