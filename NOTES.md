# Cybertruck then Mars — offline backup notes

- **Live URL:** https://cybertruck-starship-launch.grok.me/
- **Published title:** Cybertruck then Mars (also described as “Cybertruck to the moon, then Starship to the Mars base”)
- **Backup path:** `/workspace/game-backups/cybertruck-then-mars/`
- **Captured:** Saturday, Nov 14, 2026, 11:11 PM America/New_York
- **Grok App Builder project id** (from the published HTML): `01a10aca-6e5e-73d0-8699-4821e8635a3b`
- **How to play locally:** from this folder, run `python3 -m http.server` and open `http://127.0.0.1:8000/`.

## Capture status

- HTML, JS, CSS, `acid.jpg`, planet/vehicle/FX sprites, favicon, PWA icon, and web manifest were saved from the public site.
- Fonts were originally pulled by an `@import` in `assets/styles-hNLPejbh.css` from Google Fonts (Barlow Condensed 500/600/700, IBM Plex Mono 400/500, IBM Plex Sans 400/500/600). Those woff2 files were downloaded, the `@import` now points at `/fonts/fonts.css`, and `index.html` also links that sheet. `index.original.html` is the verbatim live HTML.
- **No source maps.** Tried `/assets/index-yuJDMJ-6.js.map`, `/assets/routes-v8JdrBQ5.js.map`, and `/assets/styles-hNLPejbh.css.map` (all HTTP 404). No `sourceMappingURL`. No `src-from-maps/` directory was created.
- **No audio files.** Engine, UI, liftoff, separation, landing, crash, and ACID “blip” callouts are Web Audio API.
- **Local test (this capture):** every referenced local asset returned HTTP 200. Headless Chrome showed the title screen (Cybertruck on the Gulf pad, ACID portrait and line, Launch button), canvas painted, no console errors, no missing assets.

There is no built-in “load failed” overlay like the other two games. Image helper `V(src)` resolves to `null` on error instead of rejecting, and the renderer falls back to procedurally drawn shapes if a sprite is missing.

## Online-only pieces

- `https://grok.com/grok-app-builder/extensions.js` — “Created with Grok / Remix” badge. Left as a remote URL. Not required to play.
- Framework `/_serverFn/` helper in `assets/index-yuJDMJ-6.js` is unused by the game route.
- Save data is `localStorage["starship-to-mars-v2"]` (muted flag, best time, etc.). The save key still says “to Mars” even though the shipped title is “then Mars.”

## File list

| File | Size | Bytes |
|---|---:|---:|
| `__grok/icon-180.png` | 2.1 KiB | 2,100 |
| `__grok/manifest.webmanifest` | 308 B | 308 |
| `acid.jpg` | 58.9 KiB | 60,328 |
| `assets/index-yuJDMJ-6.js` | 389.9 KiB | 399,233 |
| `assets/routes-v8JdrBQ5.js` | 80.6 KiB | 82,506 |
| `assets/styles-hNLPejbh.css` | 31.5 KiB | 32,259 |
| `favicon.svg` | 398 B | 398 |
| `fonts/02cdddce--F6qfjptAgt5VM-kVkqdyU8n3twJwl9FgtIU.woff2` | 5.9 KiB | 6,012 |
| `fonts/0564cf0e-zYXzKVElMYYaJe8bpLHnCwDKr932-G7dytD-Dmu1syxaKYbABA.woff2` | 28.8 KiB | 29,512 |
| `fonts/0e8ca2c6--F63fjptAgt5VM-kVkqdyU8n1pUL8lJdhg.woff2` | 5.2 KiB | 5,340 |
| `fonts/0f65a3b4-HTxwL3I-JCGChYJ8VI-L6OO_au7B4-Lwz3jWuZEC.woff2` | 13.8 KiB | 14,180 |
| `fonts/14013cca--F6qfjptAgt5VM-kVkqdyU8n3twJwl1FgtIU.woff2` | 6.8 KiB | 6,972 |
| `fonts/3a2f55ed--F63fjptAgt5VM-kVkqdyU8n1isq129k.woff2` | 8.1 KiB | 8,324 |
| `fonts/3e9c5ad6--F63fjptAgt5VM-kVkqdyU8n1iEq129k.woff2` | 13.0 KiB | 13,356 |
| `fonts/423a96ca-HTxwL3I-JCGChYJ8VI-L6OO_au7B46r2z3nWuZEC.woff2` | 7.5 KiB | 7,636 |
| `fonts/49f2730e-HTxwL3I-JCGChYJ8VI-L6OO_au7B4-Lwz3bWuQ.woff2` | 20.9 KiB | 21,424 |
| `fonts/5048d744-HTxwL3I-JCGChYJ8VI-L6OO_au7B4873z3bWuQ.woff2` | 21.8 KiB | 22,308 |
| `fonts/632855d1-zYXzKVElMYYaJe8bpLHnCwDKr932-G7dytD-Dmu1syxQKYbABA.woff2` | 30.2 KiB | 30,964 |
| `fonts/72cc2c2d--F6qfjptAgt5VM-kVkqdyU8n3twJwupkp-8tFQ.woff2` | 5.2 KiB | 5,348 |
| `fonts/868a235a-zYXzKVElMYYaJe8bpLHnCwDKr932-G7dytD-Dmu1syxeKYY.woff2` | 44.6 KiB | 45,712 |
| `fonts/876101ac--F6qfjptAgt5VM-kVkqdyU8n3twJwl5FgtIU.woff2` | 13.1 KiB | 13,400 |
| `fonts/8fa7c070--F63fjptAgt5VM-kVkqdyU8n1iIq129k.woff2` | 6.8 KiB | 6,912 |
| `fonts/92e63ec1-zYXzKVElMYYaJe8bpLHnCwDKr932-G7dytD-Dmu1syxdKYbABA.woff2` | 19.0 KiB | 19,500 |
| `fonts/9c2bd7b0--F63fjptAgt5VM-kVkqdyU8n1i8q1w.woff2` | 14.3 KiB | 14,648 |
| `fonts/a1e409dd-HTxwL3I-JCGChYJ8VI-L6OO_au7B46r2z3jWuZEC.woff2` | 14.3 KiB | 14,640 |
| `fonts/a6dd2276-zYXzKVElMYYaJe8bpLHnCwDKr932-G7dytD-Dmu1syxTKYbABA.woff2` | 23.0 KiB | 23,568 |
| `fonts/c73940f4-zYXzKVElMYYaJe8bpLHnCwDKr932-G7dytD-Dmu1syxRKYbABA.woff2` | 12.9 KiB | 13,160 |
| `fonts/ccfb61e1-HTxwL3I-JCGChYJ8VI-L6OO_au7B4-Lwz3nWuZEC.woff2` | 7.3 KiB | 7,524 |
| `fonts/cd853b62--F63fjptAgt5VM-kVkqdyU8n1iAq129k.woff2` | 5.7 KiB | 5,852 |
| `fonts/e0ffcfa6-HTxwL3I-JCGChYJ8VI-L6OO_au7B4873z3jWuZEC.woff2` | 14.2 KiB | 14,516 |
| `fonts/e2ae8357-HTxwL3I-JCGChYJ8VI-L6OO_au7B4873z3nWuZEC.woff2` | 7.5 KiB | 7,696 |
| `fonts/e5509a1e--F6qfjptAgt5VM-kVkqdyU8n3twJwlBFgg.woff2` | 14.6 KiB | 14,904 |
| `fonts/e7616768-HTxwL3I-JCGChYJ8VI-L6OO_au7B46r2z3bWuQ.woff2` | 21.9 KiB | 22,444 |
| `fonts/f5f5cc2d--F6qfjptAgt5VM-kVkqdyU8n3twJwlRFgtIU.woff2` | 8.3 KiB | 8,456 |
| `fonts/fonts.css` | 14.6 KiB | 14,925 |
| `index.html` | 5.0 KiB | 5,142 |
| `index.original.html` | 5.1 KiB | 5,178 |
| `og.jpg` | 165.1 KiB | 169,081 |
| `sprites/booster.png` | 87.8 KiB | 89,856 |
| `sprites/earth.png` | 405.8 KiB | 415,518 |
| `sprites/explode-1.png` | 8.4 KiB | 8,589 |
| `sprites/explode-2.png` | 23.2 KiB | 23,726 |
| `sprites/explode-3.png` | 26.1 KiB | 26,747 |
| `sprites/explode-4.png` | 18.9 KiB | 19,311 |
| `sprites/flame-1.png` | 4.7 KiB | 4,832 |
| `sprites/flame-2.png` | 8.4 KiB | 8,569 |
| `sprites/flame-3.png` | 9.4 KiB | 9,641 |
| `sprites/flame-4.png` | 6.7 KiB | 6,863 |
| `sprites/mars.png` | 313.2 KiB | 320,678 |
| `sprites/ship.png` | 69.8 KiB | 71,467 |
| `sprites/stack.png` | 74.0 KiB | 75,738 |
| `sprites/tower.png` | 108.8 KiB | 111,384 |
| `x-banner.jpg` | 32.1 KiB | 32,881 |
| **Total (53 files)** | **2.29 MiB** | **2,401,566** |

Sprites: earth 473×476, mars 475×476, stack/ship/booster/tower are tall ~117–151×476 strips, plus 4 flame and 4 explode frames. The Cybertruck on the title/pad is drawn procedurally in canvas (no `cybertruck.png`). ACID’s portrait is `/acid.jpg` (640×640).

## Code read (from `assets/routes-v8JdrBQ5.js`)

Canvas 2D flight game with a fixed timestep of **1/60s** (`Gt`). Modes include `title`, `play`, `pause`, and end/results. `Game.frame` polls input, steps physics, draws, and pushes HUD (MET, ALT, SPD, stage, fuel, throttle, ACID callout).

### Legs and vehicles

1. **Gulf → Moonbase** in the **Cybertruck** (`leg: moon` / vehicle `truck`).
2. Dock, then board **Starship** (`leg: board` / `mars`).
3. **Moon → Mars base** in the **ship**, with booster separation.

World bodies:

| body | position | radius | surface g (`g0`) | atmosphere |
|---|---|---:|---:|---|
| Earth / Gulf (`H`) | (0, -2200) | 2200 | 200 | rho0 1.15, scaleH 150, atmoH 520 |
| Moon (`U`) | (2280, 1620) | 400 | 96 | none (rho0 0) |
| Mars (`W`) | (4576, 5467) | 680 | 86 | rho0 0.16, scaleH 72, atmoH 240 |

Fuel / thrust (minified constants): truck fuel `rn = 2.55`, truck dry mass `nn = 1.45`, truck thrust `an = 2300`; ship fuel `tn = 2.35`, ship dry `Xt = 1.05`, ship thrust 640; booster dry `Yt = 2.4`, booster thrust `Zt = 3870`.

Controls: hold Space / W / Up for throttle (T latches throttle), A/D or arrows to steer, P or Esc to pause, R to restart. Gamepad is also read. Touch controls exist in the HUD.

### ACID callouts (examples)

Truck: `PITCH TO THE MOON`, `MOONBASE AHEAD`, `FLIP AND BURN`, `FUEL LOW` (truck fuel < 22% of 2.55 while still far from the pad), `TAIL DOWN`.

Ship: `PITCH TO MARS`, `COAST`, `MARS BASE AHEAD`, `FLIP AND BURN`, `FUEL LOW` (ship fuel < 20% of 2.35), `LANDING BURN`.

### Endings / ratings

Fail kinds include `LOST VEHICLE`, `MISSED THE PAD`, `HARD IMPACT`, `NO TRUCK DOCK`, `MISSED THE BASE`, `OFF COURSE`. Win ratings: `TEXTBOOK`, `PINPOINT`, `HARD LANDING`, `DEAD STICK`, `TOUCHDOWN`, depending on landing speed, angle error, and remaining ship fuel. Best time is recorded in the v2 save.

---

*Backup is the published, minified build — not the Grok App Builder editable source.*
