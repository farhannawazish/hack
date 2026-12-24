# Recoil Courier

A lightweight, single-file HTML5/JavaScript anti-gravity delivery game built for **CrazyGames Basic Launch** using native Vanilla JS, Canvas 2D, plain CSS, Web Audio API, and optional local GSAP polish.

---

## How to Play (Quick Tutorial)

1. **Click `PLAY`** on the start screen to launch **Level 1: Tutorial**.
2. **Grab the Cargo**: Your drone spawns hovering just above the floating fragile package on the cyan **START** pad. Drift down or fly near it to snap on the magnetic tether (`CARGO LOCKED`).
3. **Blast to Fly (Recoil Propulsion)**: There are **no** thrust or movement keys. Aim your cursor where you want to shoot and **click/tap** (or hold) to fire. Firing pushes the drone in the **exact opposite direction**.
   - Fire **straight down** to rise upward.
   - Fire **down-left** to glide up and to the right.
   - Fire **opposite your drift** to brake and cushion your landing!
   - A faint dashed **green arrow behind your drone** previews the recoil push direction.
4. **Watch Your Energy**: Every shot consumes a sliver of battery (`3.8%`). Hover inside the dashed ring of a glowing cyan **Energy Node** to rapidly recharge (`+40%/s`). A slow emergency trickle also kicks in after a brief pause so you can never get permanently stuck.
5. **Dodge Hazards**: Navigate narrow neon tunnels, wait out blinking **Laser Gates** (they telegraph with a dashed warning line before activating), dodge **Moving Hazard Blocks**, and sling-shot around swirling **Gravity Wells**.
6. **Land Gently on the Delivery Zone**: Carry your cargo into the glowing emerald green **DELIVERY ZONE** pad and hold steady for ~`0.32s` until the landing bar fills.

> **Tip:** The fragile package hangs on a springy tether below your drone—sharp whips and hard wall slams will chip away at its integrity. Smooth, pulsed shots keep it safe and earn a higher Integrity Bonus!

---

## Controls

Controls automatically adapt via a single `getInputMode()` helper (preferring CrazyGames SDK device info when present, otherwise detecting mobile with `(pointer: coarse)` + `Math.min(innerWidth, innerHeight) < 900` so touchscreen laptops stay in desktop mode):

### Desktop Mode
| Action | Mouse | Keyboard |
| :--- | :--- | :--- |
| **Aim Blaster** | Move mouse cursor | `W` `A` `S` `D` or `Arrow Keys` |
| **Fire (Recoil Boost)** | Click (hold for auto-fire) | `Space` or `X` |
| **Pause / Resume** | `⏸ PAUSE` button | `P` or `Esc` |
| **Restart Current Level** | Pause menu → `RESTART LEVEL` | `R` |
| **Mute / Unmute SFX** | `🔊 SFX` / `🔇 OFF` button | `M` |

*All on-screen touch controls are completely hidden in desktop mode.*

### Mobile Mode
- **Drag to Aim**: Use the bottom-left virtual **Aim Pad** (or drag anywhere on the canvas).
- **Blast**: Tap or hold the bottom-right **FIRE** button (multi-touch safe so you can aim and fire simultaneously).
- **Pause & Sound**: Fixed top-right `⏸ PAUSE` and `🔊 SFX` buttons with safe-area padding.
- **Portrait Phones (`< 768px`)**: The arena fills `100dvh` cleanly with adaptive camera framing instead of a tiny horizontal strip, and shows a subtle `Rotate for best view` hint on the start screen.

---

## Game Rules & Mechanics

### 1. Recoil-Only Anti-Gravity Flight
- Low environmental gravity (`210 px/s²`) continuously pulls both your drone and attached cargo downward.
- Your blaster fires on a crisp cooldown (`0.145s`) and pushes the drone in the exact opposite vector of your aim direction.
- Maximum speeds are capped so flight stays smooth and controllable.

### 2. Fragile Cargo & Rope Tether
- Cargo starts every level at **100% Integrity** and connects to the drone via a damped spring tether.
- **Wall / Block Bumps**: Gentle taps are safe. Impacts exceeding safe speed (`145 px/s`) deal damage scaled by impact force (capped at `32` HP per single bump, with a brief cooldown so sliding doesn't drain health unfairly).
- **Laser Gates**: Touching an active laser beam deals `22` HP damage (whether it hits the cargo directly or conducts through the drone's tether) and knocks the drone back with `0.5s` invulnerability frames.
- **Game Over**: If Cargo Integrity reaches `0%`, the package shatters and you can immediately retry the level.

### 3. Energy & Battery
- Starts at **100%** every level and refills to **100%** upon successful delivery.
- Each blast costs **3.8%** energy (~26 shots on a full bar).
- **Cyan Energy Nodes**: Hovering within `148px` links a crackling beam that recharges energy at **40%/s**.
- **Emergency Trickle**: If you haven't fired for `0.75s`, energy slowly regenerates at **4.2%/s** to prevent soft-locks far from nodes.

### 4. Scoring & High Score
Each completed level awards up to **200 points** (**1,000 max** across all 5 levels):

| Bonus | Points | Condition |
| :--- | :--- | :--- |
| **Delivery** | `+100` | Completing a level |
| **Time Bonus** | `+50` | Finishing within the level's **Par Time** (gradually drops by `2 pts/sec` after par, min `0`) |
| **Integrity Bonus** | `0` to `+50` | Half of remaining Cargo Integrity (`Math.round(hp × 0.5)`) |

- Your best total score is automatically saved in `localStorage` under the key `recoil_courier_high_score`.
- Retrying a level resets your score to what it was at the start of that level.

---

## Levels

| # | Name | Par Time | Features |
| :---: | :--- | :---: | :--- |
| 1 | **Tutorial** | `18s` | Single-screen wide bay, center arch hurdle, 1 Energy Node |
| 2 | **Shaft Bounce** | `28s` | Vertical climb/descent shafts, camera follow, 2 Moving Blocks, 3 Energy Nodes |
| 3 | **Laser Alley** | `32s` | Rhythmic horizontal corridor, 4 telegraphing Laser Gates, 2 Moving Blocks, 3 Energy Nodes |
| 4 | **Gravity Well** | `36s` | 2 swirling Gravity Wells, 2 Laser Gates, 1 Moving Block, 4 Energy Nodes |
| 5 | **Master Delivery** | `46s` | Full gauntlet combining shafts, 4 Laser Gates, 3 Moving Blocks, 1 Gravity Well, 6 Energy Nodes |

---

## Tips for High Scores

- **Feather your shots**: Short, rhythmic downward clicks give much tighter hover control than holding fire nonstop.
- **Lead the cargo swing**: Because the crate trails behind you on a spring rope, slow down early before entering vertical shafts or clearing laser gates.
- **Wait for the dashed telegraph**: Laser gates flash a dashed amber/pink warning line for `0.6s` before firing—use that cue to pause at an Energy Node and recharge.
- **Slingshot Gravity Wells**: Let the violet well curve your flight path while tapping blasts tangentially to save energy and beat Par Time.
- **Cushion landings**: Fire straight up right before reaching the emerald pad to keep Cargo Integrity near `100%` for the full `+50` bonus.

---

## Technical & CrazyGames Basic Launch Rules

- **Single-file app**: Everything (HTML, CSS, Canvas 2D renderer, physics, levels, and Web Audio synthesizer) lives inside [index.html](./index.html).
- **Relative paths only**: No external CDNs, fonts, audio links, or absolute `/` paths.
- **Responsive layout & safe-area HUD**: Locked `1280×720` (16:9) design resolution on desktop/landscape and full `100dvh` adaptive framing on portrait phones (`< 768px`). `SFX` and `PAUSE` live in a fixed top bar using `env(safe-area-inset-top)` with `pointer-events: none` on the bar container and `pointer-events: auto` only on buttons. Modals use `max-height: calc(100dvh - 96px)` and `overflow-y: auto` so top buttons never overlap instructions or borders.
- **Device-specific UI**: Separate desktop vs mobile hints and thumb-friendly mobile touch controls (`>= 48px × 48px`, `touch-action: none`).
- **Build size**: Single lightweight HTML file (~45 KB), well under CrazyGames' 20 MB mobile homepage limit.
- **No custom fullscreen button**: Fully compliant with CrazyGames embedding rules.
- **Delta-time (`dt`) physics**: `dt = Math.min((currentTime - lastTime) / 1000, 0.05)` with 120Hz-equivalent internal sub-stepping, exponential damping, and overshoot-preserving auto-fire cadence so gameplay feels identical at 60Hz, 120Hz, 144Hz, and 165Hz.
- **Unified Web Audio API**: Synthesizes all sound effects procedurally with zero `.mp3`/`.wav` dependencies; automatically suspends audio and pauses gameplay on `visibilitychange` (tab hidden).
- **Local GSAP safety**: All GSAP calls are guarded with `if (window.gsap)` so missing `./gsap.min.js` never throws errors.
- **State machine**: `'start'`, `'playing'`, `'paused'`, `'level_win'`, `'game_over'`, `'victory'`.

---

## Running Locally & Optional Local GSAP

1. **Open directly**: Double-click `index.html`, or run a quick local static server:
   ```bash
   python3 -m http.server 8000
   ```
   Then visit `http://localhost:8000/index.html`.
2. **Optional GSAP polish (local only — no CDN)**:
   - Place a copy of `gsap.min.js` in the same folder as `index.html` (`./gsap.min.js`).
   - When present, GSAP powers screen shake timelines, floating score popups, overlay transitions (`transform` + `opacity` only), HUD score pop, and delivery pad glow pulse.
   - When absent, the game safely falls back to built-in animations with zero runtime errors.
