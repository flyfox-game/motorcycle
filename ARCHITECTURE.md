# Cangling Tianlu · Mountain Road Motorcycle Ride — Architecture Design Document

> Document version: 1.0  
> Code covered: `index.html` (about 10,900 lines: HTML + inline CSS + one IIFE script with modules 01–09 and 99 boot), `favicon.ico` (16 / 32 / 48 / 256 PNG-in-ICO)  
> Language: English | [简体中文](./ARCHITECTURE.zh-CN.md)

---

## 1. Overview

### 1.1 Project Goals

Build a **pseudo-3D mountain-road motorcycle game** in pure HTML, CSS and vanilla JavaScript that runs offline by double-clicking `index.html`, while meeting these experience goals:

- **A pseudo-3D mountain road with depth**: no 3D engine or game library. Canvas 2D implements an OutRun-style pseudo-3D projection: a 165-segment view distance along a looping mountain road, curves and slopes, rumble strips / edge lines / double yellow, cliff walls, guardrails, a suspension bridge (towers / main cables / hangers / lamp strings / welcome banner) and roadside decor.
- **A complete playable loop**: main menu (time of day / difficulty / sound / route planner / local rankings / exit) → countdown → riding (steering, throttle and brake, nitro, avoiding oncoming and same-direction traffic, hitting energy orbs) → score depletion or a stay-limit ending → results (peak score, per-item stats, hero board, share, restart, exit).
- **Two complete worlds, day and night**: sky, sun / moon, stars, clouds, ridges, road, terrain, sprites, lights and HUD blend together (`nightMix`, about 0.55 s).
- **Fully procedural audio**: an original 92 BPM, 16-bar synthesized score, a speed-dependent twin-cylinder engine, wind and tyre noise, and 12 kinds of real-time effects; music runs through the menu, countdown, riding, pause (ducked) and results.
- **Continuously added gameplay**: energy orbs (own lane only, ≥60 km/h to hit, higher speed scores more, dissipate at low speed, at most 2 per minute), same-direction slow vehicles and oncoming cars, stay-limit endings, instant fall on dangerous sections, crash tumble, turn signals / brake light / acceleration flames, route planner map, mini navigation map, share poster, local leaderboard and exit game.
- **Stable, jitter-free visuals**: fixed 60 Hz logic step with render interpolation at the display refresh rate; continuous integration of lateral curve offsets; vehicles and road stay smooth while approaching, cornering and at high speed.
- **Zero dependencies, offline, verifiable**: one file (plus the `favicon.ico` site icon), classic script + IIFE (no ES Modules blocked by `file://` CORS), no third-party libraries, no CDN, no external resource requests; a `window.__cangling` debug interface; end-to-end verification during development used Node.js' built-in `WebSocket` connected to a headless Edge (DevTools protocol).

### 1.2 Key Constraints and Design Trade-offs

| Constraint | Architectural decision |
| --- | --- |
| Runs by double-clicking the HTML, no build tools | All HTML / CSS / JS is inline in a single `index.html`; `<script>` is a classic script with one IIFE, modules are delimited by comments (`/* ---- 0x_*.js ---- */`) and share the IIFE lexical scope — no bundling or module loading step |
| Zero third-party dependencies, works offline | No engine, audio files or image assets. Visuals, sprites, particles, stars, ridges, clouds, vehicles, motorcycle and rider, music and effects are all generated live with native Canvas 2D / Web Audio API; the only extra file is `favicon.ico` |
| Pseudo-3D rather than true 3D | Classic pseudo-3D projection: `scale = CAM_DEPTH / zRel`; segment samples project to screen `(x, y, w)`; the road is drawn as trapezoid bands; sprites and vehicles are placed by `sampleAtRel` interpolation; the camera pans with the player's lateral position (`playerX`) for a real lane feel |
| Must support curves, slopes and a closed loop | 13 track pieces form a closed 1708-segment track (`TRACK_PIECES` → `buildTrack()`), 200 world units per segment, elevations closing at the start/finish; curves use a smooth ramp (`smooth` easing at both ends), slopes ease in and out with `smooth` |
| Double track length and scenery | Starting from the original 854 segments, every piece's `n` (segment count) and `dy` (elevation delta) are both doubled: 1708 segments / 341,600 units ≈ 3.95 km in total, elevation range 1920 → 3840, while per-segment slope and curve curvature stay identical (same handling); scenery is generated procedurally per segment and therefore doubles automatically |
| Widen each side's lane by half | Lateral road geometry ×1.5: asphalt ±1.395, rumble 1.395–1.5825, white edge lines 1.272–1.3275, double yellow ±0.03–0.078; cliff wall 1.905 / 2.355, guardrail 1.755, bridge deck 1.6725, main cables 1.875, towers ±1.95, signs ±2.58, lamps 1.65 and all vegetation / crags / delineators move outward together; vehicle and bike sizes unchanged |
| No vehicle or screen jitter / flicker | ① Fixed step + render interpolation (`snapshotRenderPrev` / `renderWithInterpolation`); ② lateral curve offsets changed from "reset every segment" to continuous integration (the base segment only counts its remaining length); ③ stable visibility via `maxy` occlusion clipping + `drawn[]` |
| Complex orb rules (frequency, lane, speed gate, score) | Dedicated `boxes` object pool (2) + `orbLog` timestamp sliding window: at most 2 orbs in any 60 s, minimum gap 25 s, one active at a time, spawned only in the right lane `[0.45, 0.87]` and avoiding slow vehicles and other orbs; hit gate `ORB_MIN_SPEED = 60`, score is the pure function `orbRewardFor(speed)` |
| Realistic dangerous sections | `FALL_ZONE = { cliff, bridge, steep }`: leaving the road (`\|playerX\| ≥ 1.65`) on these sections calls `endRun('fall_cliff' / 'fall_bridge')` directly; forest sections keep −20 and the 10-second return limit (`offroad_timeout`) |
| Rear-end and head-on crashes should feel like accidents | `startTumble(kind)`: `state.tumbleT / tumbleDur` describes a "full airborne flip → landing bounce" animation; `drawBike` derives lift height, rotation around the bike's centre and lateral drift from progress, and landing triggers dust / spark particles and a light shake |
| All sound synthesized live | A single `Sound` singleton (IIFE): `AudioContext` is created and resumed on the first user gesture; music, effects and engine each have their own gain bus; no audio files |
| Testable and reproducible | Logic state lives in readable objects `state`, `cars`, `sameCars`, `boxes`; control and observation are exposed through `window.__cangling`; render samples can be recorded with the `traceRoad` switch |

### 1.3 Requirements Traceability Matrix

| Requirement | Main implementation | Verification |
| --- | --- | --- |
| 1. Browser game, no extra dependencies, runs by opening `index.html` | Single-file `index.html` (inline CSS + IIFE script) | Headless Edge opens the `file://` page with no errors and no external requests |
| 2. Day / Night modes | `PAL_RGB_DAY / NIGHT`, `framePalette(nightMix)`, `drawSky`, `drawModeImage`, `nightMix` transition in `updateAttract/step`, `refreshSettingsUI` | Screenshots and state checks after `setMode('day' | 'night')` |
| 2. Score ranking records | `SETTINGS_KEY / BOARD_KEY`, `loadBoard / saveRecord / trimBoard / renderBoard`, local leaderboard modal | Inject records, persistence across reloads, pages, clearing |
| 3. Straight, bends, acceleration, braking | `TRACK_PIECES` (curve / dy pieces), steering / acceleration / braking / centrifugal force / cruise settle in `updatePlaying` | Real operations and `state.speed / playerX / position` sampling |
| 4. Edge −10, off-road −20, oncoming car −30 | `PENALTY`, `applyPenalty`, collision checks in `updatePlaying` | Trigger each and verify score and counts |
| 4′. Leaving the road on dangerous sections ends the run | `FALL_ZONE`, off-road check in `updatePlaying`, end-reason text in `renderGameOver` | Triggered on Cliff Walkway / Cloudspine Bridge / Eagle's Beak Climb / Echo Crag |
| 5. Easy / Medium / Hard | `DIFFICULTY`, `initTraffic`, `setDifficulty`, `refreshMapPlan` | Traffic counts 3/5/7 and 2/3/5 across the three levels, speed parameters |
| 6. Riding simulation sounds | `Sound.updateEngine`, `Sound.updateEngineAudioFrame`, each `sfx*` | `soundDebug()` checks engine frequency / gain against speed |
| 7. Background music throughout | `Sound.scheduleStep`, `Sound.setBgmState` (menu / play / pause / over) | Scheduling advances; state switches per screen |
| 8. ←/→ steer, ↑/↓ accelerate/brake, Space boost, Enter start | `onKeyDown / onKeyUp`, `keys`, `startGame / resumeGame` | Keyboard-event driven tests |
| 9. Steep mountain road, bridge, cliff, oncoming cars | `TRACK_PIECES`, `drawCliffWall / drawGuardrail`, `drawBridgeTower / drawBridgeSection`, `CAR_TYPES` | Screenshots and per-zone teleport sampling |
| 10. Energy orb +100 (minimum) | `boxes`, `makeOrb / spawnOrbAhead / orbSpawnAllowed / orbRewardFor / collectBox`, `drawBoxItem` | Rate limits, lane, score formula, low-speed dissipation |
| 11. Start at 100, ends at 0 | `state.score = 100`, `applyPenalty` reaching 0 → `endRun(kind)` | Score reaching 0 opens results |
| 12. Realistic motorcycle + helmeted rider | `makeBikeCanvas(night)`, `drawBike` (shadow, lean, bounce, tail light, lighting, flames, tumble) | Screenshot checks |
| Added: orb effects and two halvings | `drawBoxItem` (plasma core, rings, arcs, light pillar, ground array, four-point glints, live tag), `pxD = 0.12 × s.w` | Screenshots |
| Added: motorcycle and oncoming vehicles halved | `CAR_TYPES.roadW / halfW` (0.215–0.25 / 0.105–0.125), `bikeMetrics` (height ≈ 18.5% of screen) | Screenshots and collision tests |
| Added: same-direction slow vehicles 2/3/5 by difficulty, scrape −20 | `SAME_TYPES`, `sameCars`, `initTraffic`, `moveTraffic`, `applyPenalty('same')` | Counts for the three levels and collision tests |
| Added: route planner map | All of `06 · routemap` | Open / close, zone highlight, difficulty planning |
| Added: mini navigation map | `initNavMap / drawNavMap / navViewLapZ`, `.hud-navmap` in module 08 | Zone index / lap distance follow position; no overlap on mobile |
| Added: share results | `07 · share` (`drawSharePoster / buildShareText / shareToFriends / copyTextToClipboard / saveSharePoster`) | Poster Blob, mocked system share, copy fallback |
| Added: local leaderboard display | `renderBoardPanel / renderBoardModal / openBoardModal / clearBoardForCurrent` | Summary, pages, two-step clear, current-run highlight |
| Added: exit game (Q) showing rankings | `09 · exit` (`openExitScreen / renderExitScreen / tryClosePage / handleExitKey`) | Menu / pause / results sources |
| Added: orbs ≥60 km/h + score scales with speed | `ORB_MIN_SPEED / ORB_BASE_SCORE / orbRewardFor`, `collectBox / vanishOrb`, live tag in `drawBoxItem` | Low-speed dissipation, score formula at different speeds |
| Added: 5 s oncoming / 10 s off-road endings | `ONCOMING_LIMIT_SEC / ONCOMING_X / OFFROAD_LIMIT_SEC`, `state.oncomingTime / offroadTime`, countdown warning in `updateHudDom` | Timer triggers, reset on return, HUD warning |
| Added: brake light / turn signals / acceleration flames | `drawBike` (`brakeLit`, `state.turnSide / turnStart / turnTimer`, `state.throttle`), continuous particles in `step` / `updatePlaying` | State and screenshots |
| Added: crash tumble | `startTumble`, `applyPenalty`, tumble timer in `step`, tumble transform in `drawBike`, `burstSparks('land')` | Time-series screenshots and `tumbleT / tumbleDur` |
| Added: double track and scenery | `TRACK_PIECES` (n / dy ×2), dynamic distances (`ROUTE_KM`, route map, mini map, poster) | `TOTAL_SEGS = 1708`, `TRACK_LEN = 341600`, map stats 3.95 km / 66 s |
| Added: jitter / flicker fixes | `snapshotRenderPrev / renderWithInterpolation`, continuous integration in `renderWorld` | Smooth under 120 Hz simulation; 7231 boundary samples with 0 reversals |
| Added: Cloudspine Bridge welcome banner (once per lap) | Banner between the crossbeams in `drawBridgeTower(s, P, alpha, showBanner)`; `drawBridgeSection` passes `true` only for `bp === b.t1` | Shown on the first tower, not on the second |
| Added: GitHub icons, favicon | `.github-link` in the main menu tools and HUD `.hud-actions`; `<link rel="icon" href="./favicon.ico">` | Link and icon decoding checks |

---

## 2. Overall Architecture

### 2.1 Single-File Layer View

```text
index.html
├── <head>  meta (viewport / theme-color / description), title, favicon links, <style> (~2200 lines of CSS)
├── <body>
│   ├── #app[data-screen]
│   │   ├── canvas#scene + #vignette + #flash          ← main game canvas and full-screen overlays
│   │   ├── #hud (score card, event feed, zone capsule, stay warning, action buttons + GitHub, mini map, readouts, speedometer)
│   │   ├── #menu (top: route shield / route planner / day-night / sound / GitHub; title block; mountain pass: time of day, difficulty, sound, hero board, rules, start)
│   │   ├── #pause / #gameover / #countdown / #zone-banner
│   │   ├── #touch (mobile virtual buttons)
│   │   ├── #route-map (route planner sheet)
│   │   ├── #share-modal (share results sheet)
│   │   ├── #board-modal (local leaderboard sheet)
│   │   └── #exit-screen (exited game + local rankings)
│   └── <script> (one IIFE, 'use strict')
│       ├── 01_core      utilities / constants / difficulty / track generation / signs / palettes / fog / roadside decor
│       ├── 02_sprites   procedural sprites and the motorcycle canvas
│       ├── 03_audio     Sound: music / engine / ambience / effects
│       ├── 04_render    sky, pseudo-3D road, cliff wall, guardrail, suspension bridge, vehicles, orbs, bike, particles, floating text, render()
│       ├── 05_game      state / saves / traffic / orbs / scoring / screens / input / main loop / render interpolation / __cangling
│       ├── 06_routemap  route planner map
│       ├── 07_share     share results and poster
│       ├── 08_navboard  mini navigation map + local leaderboard
│       ├── 09_exit      exit game
│       └── 99_boot      initRouteMap → initNavMap → initBoardModal → initShareFeature → initExitFeature → initGame
```

All modules share one IIFE scope: constants and utilities are defined in 01 and referenced directly by later modules; `window.__cangling` is created in 05 and modules 06–09 attach their debug sub-interfaces during initialisation; `99_boot` initialises everything once all top-level declarations are complete.

### 2.2 Per-Frame Runtime Sequence

```text
requestAnimationFrame(frame(now))
  │ rawDt = clamp((now - lastFrameTs) / 1000, 0, 0.1)
  │ simAcc += rawDt
  │ while (simAcc >= FIXED && steps < 6):          ← FIXED = 1/60 s
  │     snapshotRenderPrev()                        ← save the "from" state for render interpolation
  │     step(FIXED)                                 ← fixed-step logic
  │         ├ timeAbs += dt; orbClock += dt (menu / countdown / playing)
  │         ├ nightMix eases to target; shake / energyFlash / dangerFlash / crashWobble / tumble advance
  │         ├ zoneBannerTimer countdown
  │         └ switch(screen): updateAttract / updateCountdown / updatePlaying / gameover particles
  │     simAcc -= FIXED
  │ if (steps >= 6) simAcc = 0
  │ viewAlpha = clamp(simAcc / FIXED, 0, 1)         ← render interpolation factor
  │ if (screen ∈ {playing, countdown, paused}) updateHudDom()
  │     └ DOM text and arcs, stay warning show/hide and countdown, drawNavMap()
  │ updateEngineAudioFrame()                        ← Sound.updateEngine(...)
  │ renderWithInterpolation(viewAlpha)              ← interpolate → render() → restore
  └ next frame
```

Order inside `step(dt)` / `updatePlaying(dt)`:

1. `runTime += dt`; read arrow keys and Space; nitro state machine (empty lock, regen, boost).
2. Steering and centrifugal force: `steerInput`, smoothed `steerVis`, turn-signal timers (`turnSide / turnTimer / turnStart`), `playerX` update clamped to `±2.325`.
3. Speed: target speed from `off / down / boost / up / no input`, clamped to `[minSpeed, boostMax + 0.5]`; off-road cap and slow-down.
4. Advance: `position = mod(position + speed × 24 × dt, TRACK_LEN)`; `distance += speed / 3600 × dt`; sky pan `pan`.
5. Cooldowns (`edgeCd / offroadCd / carCd / sameCd`).
6. `moveTraffic(dt)`, `recyclePassedBoxes()`, `updateOrbSpawns()`.
7. Oncoming-lane penalty (once per entry) and stay timer (`oncomingTime`, 5 s → `endRun('wrongway')`).
8. Off-road check: dangerous sections (`FALL_ZONE`) → `endRun('fall_bridge' | 'fall_cliff')`; forest sections accumulate `offroadTime`, 10 s → `endRun('offroad_timeout')`.
9. Edge −10 (only when pressing outward, cooldown 0.95 s) and off-road −20 (forest sections, cooldown 1.35 s).
10. Oncoming car collision −30 (longitudinal `< 250` and lateral `< halfW + 0.1`, cooldown 1.4 s) and same-direction slow vehicle collision −20 (cooldown 1.8 s; shoves the slow car ahead and slows the player).
11. Orb collision: lateral `< 0.25` and longitudinal `< 210`; `speed ≥ 60` → `collectBox(box)`, otherwise `vanishOrb(box)`.
12. Zone change (banner + sound), slope, gear D1–D6, lean `lean`.
13. Continuous particles: nitro / acceleration flame embers / off-road dust.

### 2.3 Module Responsibilities and Dependencies

| Module | Main exports (functions / objects) | Depends on | Used by |
| --- | --- | --- | --- |
| `01_core` | `clamp / lerp / smooth / mod / rand / hash / rrect / shadeHex / fmtTime`, `SEG_LEN…`, `DIFFICULTY`, `TRACK_PIECES`, `SIGN_DEFS`, `segments / pieceRuns / pieceStart / TOTAL_SEGS / TRACK_LEN`, `ZONE_INFO`, `decorateTrack()`, `PAL_RGB_* / framePalette / withA / FOG_TABLE` | — | all modules |
| `02_sprites` | `buildSprites(mode)`, `makeBikeCanvas(night)`, `BIKE_W / BIKE_H / BIKE_GROUND`, drawing of `CAR_TYPES / SAME_TYPES / SIGN_DEFS` | 01 | called once by `initGame()`; read by `drawModeImage` at render time |
| `03_audio` | `Sound` (`unlock / init / setEnabled / setBgmState / updateEngine / sfx* / getDebug / sfx`) | — | 05, 07, 08, 09 |
| `04_render` | `resizeCanvas`, `drawSky`, `projectBoundary`, `drawRoadSegment`, `drawCliffWall`, `drawGuardrail`, `drawBridgeTower`, `drawBridgeSection`, `drawRoadItems`, `drawBoxItem`, `drawBike`, `drawParticles`, `drawFloatTexts`, `render` | 01, 02, and `state / cars / sameCars / boxes / particles / floatTexts` from 05 | `renderWithInterpolation` |
| `05_game` | `state`, `settings`, `board`, `keys`, `els`, `cars / sameCars / boxes`, `orbSpawnAllowed / orbRewardFor`, `applyPenalty / collectBox / vanishOrb / startTumble / endRun`, screen switching, `updatePlaying`, `step`, `frame`, `renderWithInterpolation`, `onKeyDown`, `window.__cangling` | 01–04 | interaction entry points used by 06–09 (`retriggerSheet`, `clearKeys`, `backToMenu`, …) |
| `06_routemap` | `PLAN_ZONES / ROUTE_SAMPLES / ROUTE_RANGES / ROUTE_KM`, `zoneOfSegment / sampleIndexForSegment`, `openRouteMap / closeRouteMap / handleRouteMapKey`, `initRouteMap` | 01, 05 | keyboard, buttons; module 08's mini map reuses its data |
| `07_share` | `shareState`, `openShareModal / closeShareModal / handleShareKey`, `drawSharePoster`, `shareData / buildShareText / getShareUrl`, `initShareFeature` | 01, 05, 06 (`ROUTE_KM`) | results sheet 「分享成绩」 |
| `08_navboard` | `NAVID / initNavMap / drawNavMap / navViewLapZ`, `boardModal / renderBoardPanel / openBoardModal / handleBoardKey / clearBoardForCurrent / initBoardModal` | 01, 05, 06 | `updateHudDom` calls `drawNavMap` every frame; menu / results buttons |
| `09_exit` | `exitState / openExitScreen / closeExitScreen / handleExitKey / tryClosePage / initExitFeature` | 01, 05, 08 (`renderBoardPanel`) | menu / pause / results buttons and the `Q` key |
| `99_boot` | Initialises in order and starts `requestAnimationFrame(frame)` | all | page load |

### 2.4 Coordinates, Units and Time Conventions

| Concept | Convention |
| --- | --- |
| Longitudinal `z / position` | World units; `TRACK_LEN = TOTAL_SEGS × SEG_LEN = 1708 × 200 = 341,600`; every position wraps with `mod(·, TRACK_LEN)` |
| Lateral `lat / lane / playerX` | 1 unit = half the road width (`ROAD_W = 1400` world units): road centre is `0`, right (own) lane positive, left (oncoming) lane negative; after widening, asphalt is ±1.395, rumble outer edge ±1.5825, drivable range clamped to `±2.325` |
| Screen projection | `scale = CAM_DEPTH / zRel`, `CAM_DEPTH = 1 / tan(FOV/2)` (FOV 100° ≈ 0.8391); `x = W/2 + (centerOff − playerX·ROAD_W)·scale·W/2`, `y = H/2 − (worldY − camY)·scale·H/2`, `w = scale·ROAD_W·W/2` |
| Camera | Behind and above the motorcycle: `CAM_HEIGHT = 1500`, `PLAYER_Z = CAM_HEIGHT × CAM_DEPTH ≈ 1258.65`; `camY = playerY + CAM_HEIGHT` |
| Speed | HUD shows km/h; `1 km/h = SPEED_UNITS = 24` world units / second; distance `distance(km) += speed × dt / 3600` |
| Route distance | `ROUTE_KM = TRACK_LEN / 86400 ≈ 3.95 km` (since 24 units/s = 1 km/h = 1/3600 km/s) |
| Time | Fixed logic step `FIXED = 1/60 s`; `timeAbs` monotonic; `orbClock` runs in menu / countdown / playing (orb frequency counts game time); frozen while paused |
| Orientation | Right lane (own) is positive `x`; oncoming cars `lane = −0.705`, same-direction slow vehicles `lane ∈ [0.555, 0.66]`, orbs `lane ∈ [0.45, 0.87]` |

### 2.5 Boot Order (`99_boot`)

```js
initRouteMap();     // 06: build PLAN_ZONES / ROUTE_SAMPLES from the generated segments, bind events
initNavMap();       // 08: normalised mini-map geometry and canvas aspect from ROUTE_SAMPLES
initBoardModal();   // 08: bind the local leaderboard modal
initShareFeature(); // 07: bind the share panel
initExitFeature();  // 09: bind the exit screen
initGame();         // 05: sprites / bike canvas → resizeCanvas → gauge ticks → sound → bind events → enterMenu → rAF
```

Inside `initGame()`, `enterMenu()` calls `setScreen('menu')`, `refreshSettingsUI()` (renders the menu hero-board top 5) and `updateHudDom()` (the HUD is hidden at this point, so `drawNavMap()` skips automatically because the canvas has zero size).

---

## 3. Utilities, Track Data and Palettes (`01 · core`)

### 3.1 Utility Functions

- `$ / $$`: shorthand for `querySelector / querySelectorAll`; `clamp / lerp / smooth(t)=t²(3−2t) / mod / rand`.
- `hash(n) = frac(sin(n·127.1 + 311.7) × 43758.5453)`: deterministic pseudo-randomness used for roadside decor distribution and many visual variations.
- `makeCanvas(w, h)`, `hexToRgb / shadeHex(hex, amt)` (amt>0 lightens, <0 darkens), `makePaletteCss`, `withA(P, key, alpha)` (builds `rgba` from `P._raw`), `fmtTime(sec)`.

### 3.2 Core Constants

| Constant | Value | Meaning |
| --- | --- | --- |
| `SEG_LEN` | 200 | Length of one segment (world units) |
| `ROAD_W` | 1400 | World units per half road width |
| `CAM_HEIGHT` / `FOV` / `CAM_DEPTH` | 1500 / 100° / 0.8391 | Camera height, field of view and projection depth |
| `PLAYER_Z` | 1258.65 | Forward distance of the player from the camera |
| `DRAW_DIST` | 165 | Number of visible segments (33,000 world units) |
| `RUMBLE_LEN` | 3 | Alternation period of rumble strips / terrain shading (segments) |
| `FOG_DENSITY` | 3.35 | Fog factor `FOG_TABLE[i] = 1 − exp(−(i/DRAW_DIST)² × 3.35)` |
| `FIXED` / `SPEED_UNITS` | 1/60 / 24 | Fixed step; 1 km/h = 24 units/second |

### 3.3 Difficulty Configuration `DIFFICULTY`

| Field | easy | medium (default) | hard | Meaning |
| --- | --- | --- | --- | --- |
| `traffic` | 3 | 5 | 7 | Oncoming car count |
| `sameTraffic` | 2 | 3 | 5 | Same-direction slow vehicle count |
| `trafficSpd` | [34, 46] | [42, 56] | [52, 68] | Oncoming car speed range (km/h) |
| `maxSpeed` / `boostMax` | 160 / 186 | 215 / 244 | 265 / 298 | Top speed / nitro top speed (km/h) |
| `accel` / `boostAccel` | 32 / 54 | 38 / 62 | 44 / 70 | Acceleration / nitro acceleration (km/h/s) |
| `brake` / `drag` | 68 / 15 | 76 / 17 | 86 / 19 | Braking / settle-back speed |
| `cruise` / `minSpeed` | 44 / 18 | 46 / 18 | 48 / 18 | Cruise speed / minimum speed |
| `steer` | 1.44 | 1.16 | 1.02 | Lateral steering rate (lane widths / s) |
| `centrifugal` | 0.16 | 0.25 | 0.33 | Curve centrifugal coefficient |
| `boostDrain` / `boostRegen` | 24 / 11 | 25 / 10 | 27 / 9 | Nitro drain / regen (per second) |

### 3.4 Track Generation `buildTrack()`

`TRACK_PIECES` defines 13 consecutive pieces (final values after the track was doubled):

| # | zone | zoneKey | n | curve | dy | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | forest | forest1 | 168 | 0 | +560 | Pine Post Trail (straight, sign `sign_forest1`) |
| 1 | cliff | cliff1 | 152 | +2.0 | +360 | Cliff Walkway: right bend |
| 2 | cliff | cliff1 | 96 | 0 | −520 | Transition straight |
| 3 | cliff | cliff1 | 144 | −2.2 | −1120 | Left bend downhill |
| 4 | bridge | bridge | 132 | 0 | +440 | Cloudspine Bridge, first half (towers / cables / lamps) |
| 5 | bridge | bridge | 132 | −1.1 | −440 | Cloudspine Bridge, second half (gentle left bend) |
| 6 | steep | steep | 128 | 0 | +3000 | Eagle's Beak Climb: long steep climb |
| 7 | steep | steep | 108 | +2.3 | +840 | Right bend |
| 8 | steep | steep | 108 | −2.3 | −720 | Left bend (hairpin pair) |
| 9 | steep | steep | 68 | 0 | −1400 | Descent after the crest |
| 10 | cliff | cliff2 | 128 | −2.1 | −600 | Echo Crag: sharp left bend |
| 11 | forest | forest2 | 152 | +1.7 | −300 | Downhill Forest Road: right bend |
| 12 | forest | forest2 | 192 | 0 | −100 | Straight back to the start |

Total 1708 segments; `dy` sums back to 0 (closed elevations: highest +3120 on the way, lowest −720).

Generation algorithm (per piece):

```text
ramp = min(max(2, floor(n × 0.28)), 18)                    // curve ease-in / ease-out window
for k = 0..n-1:
    y1 = y + dy × smooth(k / n)                            // segment start height
    y2 = y + dy × smooth((k+1) / n)                        // segment end height
    curve = piece.curve × smooth(k / ramp) × smooth((n-1-k) / ramp)
    segments.push({ index, piece, zone, zoneKey, curve, y1, y2, bridge: null, bridgePos: 0, sprites: [] })
    y += dy; idx++
pieceRuns.push({ piece, start, end, zone, key, curve })
```

After generation:

- `TOTAL_SEGS = segments.length = 1708`, `TRACK_LEN = TOTAL_SEGS × 200 = 341,600`;
- **Bridge range**: adjacent `zone === 'bridge'` pieces (#4, #5) merge into one bridge range `{ start, end, len: 264, t1: round(264×0.205) = 54, t2: len − t1 = 210 }`, written into each segment's `bridge` and `bridgePos`; the two towers are drawn at `bridgePos === t1` and `t2`;
- **Cliff wall easing**: each continuous terrain run records `zoneLen` / `zonePos`; `wallRamp()` eases from 0.24 to 1.0 over the first and last 12 segments of a run so walls do not pop in at piece boundaries;
- `ZONE_INFO` provides Chinese names and descriptions for the 6 named zone keys (`forest1 / cliff1 / bridge / steep / cliff2 / forest2`);
- Roadside decor is generated per segment by `decorateTrack()`.

### 3.5 Roadside Decor `decorateTrack()`

`add(segIndex, key, lat, h, extra)` appends a sprite definition to the segment's `sprites`; `lat` is the lateral position (lane units, already ×1.5 after widening), `h` is the world height. Distribution rules:

| Element | Condition and position (after widening) |
| --- | --- |
| Signs (8 kinds in `SIGN_DEFS`) | 24–30 segments before pieces: 12 boards such as `sign_forest1` (+2.58), `sign_cliff1` (+2.58), `sign_curveL` (−2.58), plus reminders before the lap start and finish |
| Forest pines (`pine0–2`) | 48% chance per side per segment: `lat = side × (2.325 + hash × 4.35)`, height 1380–2460, random mirror |
| Forest bushes | 15% chance per side per segment: `side × (1.83 + hash × 0.63)` |
| Forest / steep delineators (`marker`) | One per side every 10 segments: `±1.755`, height 250 |
| Steep pines / rocks / bushes | 15% / 22% / 14% chance: pines `side × (2.43 + hash × 3.6)`, rocks `side × (2.04 + hash × 2.55)`, bushes `side × (1.875 + hash × 0.6)` |
| Cliff valley crags (`crag`) | Every 5 / 7 segments: `−(3.225 + hash × 2.25)` and `−(2.73 + hash × 0.9)`, in the left-hand valley |
| Cliff rocks / bushes | `−(2.445 + hash × 1.65)` / `−(2.01 + hash × 0.45)` |
| Bridge lamps (`lamp`) | On bridges where `bp % 9 === 4`: alternating sides `side × 1.65`, height 1220 |

### 3.6 Palettes and Day/Night Transition

- `PAL_RGB_DAY / PAL_RGB_NIGHT` are RGB tables for every colour (sky, sun / moon, clouds, three ridge layers, fog, four terrain bases, asphalt A/B, edge lines, double yellow, red / cream rumble, four wall tones, guardrail, bridge steel / dark / cable / lantern, lights, grass, dust, spark, nitro blue, smoke, teal FX, road edge and so on — about 40 entries).
- `framePalette(nightMix)` returns each frame: `nightMix ≤ 0.002` → the day CSS palette; `≥ 0.998` → the night palette; in between RGB is mixed linearly by `nightMix` and re-rendered as `rgb(...)` strings (`P._raw` keeps the mixed RGB for `withA` translucent colours).
- In `step()`, `nightMix` moves toward the target (day 0 / night 1) by `dt / 0.55` per step, giving a full-scene transition of about 0.55 s; meanwhile `drawModeImage` cross-fades the day / night sprite sets by `nightMix`, and at night the headlight glows, lamp glows, lantern glows and the `drawHeadlightPool` light pool are layered on top.

---

## 4. Procedural Sprites (`02 · sprites`)

### 4.1 `buildSprites(mode)` Inventory

`buildSprites('day')` and `buildSprites('night')` generate two sets of offscreen canvases once in `initGame()` (`SPRITE_DAY / SPRITE_NIGHT`); the night set is overall darker with brighter light sources.

| key | Generator | Notes |
| --- | --- | --- |
| `pine0 / pine1 / pine2` | `makePineSprite(variant, night)` | Three-tier triangular pines (different heights / tones / snow or night shade) |
| `bush` | `makeBushSprite(night)` | Bush cluster |
| `rock` | `makeRockSprite(night)` | Polygonal rock (lit and shaded faces) |
| `crag` | `makeCragSprite(night)` | Valley crag spire (layered rock body + highlights) |
| `marker` | `makeMarkerSprite(night)` | Road delineator post (post + reflector) |
| `lamp` | `makeLampSprite(night)` | Bridge lamp (pole + head + night glow) |
| `sign_*` (8 kinds) | `makeSignSprite(def, night)` | Signs: green / amber board, white border and post, `SIGN_DEFS` title and subtitle |
| `orb` | `makeOrbSprite(night)` | Energy orb core (paired with the plasma layers in `drawBoxItem`) |
| `car_sedan_cream / car_sedan_amber / car_van / car_truck` | `makeSedanSprite / makeVanSprite / makeTruckSprite` (via `makeCarSprite`) | Oncoming car front views: roof / windscreen / lights / grille / plate; light positions go to `CAR_TYPES.heads` for night glows |
| `same_sedan / same_van / same_truck` | `makeRearSedanSprite / makeRearVanSprite / makeRearTruckSprite` (via `makeSameCarSprite`) | Same-direction slow vehicle rear views: rear window, tail lights, bumper, plate; tail light positions go to `SAME_TYPES.tails` |

Drawing techniques: everything is Canvas 2D paths + linear / radial gradients + rounded rectangles `rrect`; `makeCanvas` returns an offscreen canvas; `headGlow` / `shadeHex` help with glows and shading.

### 4.2 Motorcycle and Rider `makeBikeCanvas(night)`

A 420×620 pixel rear view (ground contact at `BIKE_GROUND = 612`), in day and night versions (the night version darkens the body and raises contrast on the tail light / reflective details):

1. Rear wheel, mudguard, twin exhausts (silver-grey metal gradient, pipe mouths);
2. Frame and tail fairing, red body, seat, grab rail;
3. Saddle bags on both sides (canvas, buckles, stitching);
4. Plate 「云A·318」 (dark backing, white plate + border) and the horizontal tail light (red-orange gradient + highlight bar);
5. Rider: legs and riding boots either side of the bike, red / dark-blue jacket torso and arms, gloved hands on the bars, two mirrors and stalks, white helmet (red centre stripe, visor reflection and vents);
6. At render time `drawBike` layers dynamic effects: ground shadow, tail-light glow, tail-light core highlight, brake light, turn signals, acceleration flames, nitro flames and the tumble transform.

Size: `bikeMetrics()` uses `h = clamp(min(H × 0.185, W × 0.30), 96, 230)`, `k = h / 612`, ground point `baseY = H × 0.962`, centred horizontally at `baseX = W / 2` (the camera always follows the motorcycle).

---

## 5. Audio System (`03 · audio`)

### 5.1 Audio Graph

```text
                                 ┌── master (0.9) ── DynamicsCompressor(-16 dB, knee 18, 3:1, 4 ms / 0.22 s) ── destination
                                 │
  musicDry (0.92) ───────────────┼── musicGain (setBgmState × enabled.music) ── master
      ▲                          │        ▲
      │                          │        │ wet (0.42)
  schedulePad / Pluck / Bass /   │   echo: echoIn → delay (STEP_DUR × 1.5) → lowpass 2000 ↔ feedback 0.28 → wet
  schedKick / schedRim / noise   │
                                 │
  sfxGain (enabled.sfx ? 1 : 0) ─┴── sfxTone / sfxNoise (all cue sounds)
      ▲
      └── engine: osc1(f) + osc2(f/2) + osc3(f×2.02) → lowpass → toneGain
                  wind (band-passed noise) → windGain; road (low-passed noise) → roadGain; whineOsc → whineFilter → whineGain
```

- `init()` on first call creates the `AudioContext`, `master`, compressor, `musicGain`, `musicDry`, the echo bus (`delay 1.5 × STEP_DUR`, `feedback 0.28`, `lowpass 2000 Hz`, `wet 0.42`), `sfxGain`, the 2-second white-noise buffer `noiseBuf` and the engine nodes.
- `unlock()` is called on user gestures (`keydown` / `pointerdown`): `ctx.resume()`, then syncs `setEnabled`, `setBgmState` and starts the scheduler.
- `setEnabled(music, sfxOn)` only changes the bus target gains (`bgmLevel` or 0 / `sfxGain` 1 or 0) without interrupting the scheduler.
- `setBgmState(name)` sets `LEVELS = { menu: 0.62, play: 0.58, pause: 0.32, over: 0.56 }` with a 0.25 s time constant.

### 5.2 Music Scheduling

- **Parameters**: `BPM = 92`, `STEPS = 8` (8 eighth-note slots per bar), `BARS = 16`, `STEP_DUR = (60 / BPM) / 2 ≈ 0.326 s`.
- **Scheduler**: `setInterval(scheduler, 42 ms)`; each run schedules every step with `nextStepTime < currentTime + 0.2` (at most 8 steps per call) so timer jitter does not destabilise the beat.
- **Form**: 16 bars A + B: `BGM_PROG = [D, D, Bm, Bm, G, G, A, A, D, F#m, G, A, Bm, G, A, A]`; `CHORDS` gives each chord's root MIDI note and pad notes; `BGM_MELODY` lists the plucked melody for the 8 slots of each bar (D major pentatonic D E F# A B, 0 = rest).
- **Per-step `scheduleStep`**:
  - `s === 0`: `schedulePad(pad, whole bar)`; syncopated bass `scheduleBass` (s = 0 / 2 / 4 / 6, plus an octave above on s = 7 of odd bars);
  - melody slots with a note call `schedulePluck(midi, t, long or short, 0.1, echo)`; in the B section (bar ≥ 8) empty melody slots (s = 1 / 5 / 7) get a broken-chord pluck;
  - kick `schedKick` (s = 0 / 4), snare-like `schedRim` (s = 2 / 6), a light hi-hat noise on every step (`highpass 6200 Hz`, slightly louder on odd steps).
- **Voices**:
  - `schedulePad`: each chord note = triangle (detune −5) 0.032 + sawtooth (detune +6) 0.013 through `lowpass 940 Hz`, 0.55 s swell and release before the bar ends;
  - `schedulePluck`: triangle lead + sawtooth (detune +5) through a `2300 → 720 Hz` envelope low-pass (0.32 mix), 8 ms attack then exponential decay, sent to the echo bus;
  - `scheduleBass`: triangle + 0.75 × sine through `lowpass 540 Hz`;
  - `schedKick`: sine sweep 120→44 Hz + 0.22 s exponential decay; `schedRim`: band-passed noise (1750 Hz, 85 ms) + triangle 185 Hz blip (rim-shot / snare feel); hi-hat: 40 ms high-passed noise (6200 Hz) per step.

### 5.3 Engine and Ambience `updateEngine(inp)`

```text
sp = clamp(speedPct, 0, 1.32); thr = countdown ? 0.14 : throttle; boost = 0/1; off = 0/1
f      = 33 + sp×96 + thr×16 + boost×28 + off×(±4.5 wobble)
osc1 = f; osc2 = f × 0.5; osc3 = f × 2.02
lowpass = 260 + sp×1150 + thr×430 + boost×560; Q = off ? 2.7 : 1.6
toneGain = countdown ? 0.052 : (0.07 + sp×0.075 + thr×0.036 + boost×0.038) × (braking ? 0.76 : 1)
windGain = countdown ? 0 : 0.01 + 0.075·sp² + 0.04·boost; windFilter = 470 + sp×800
roadGain = countdown ? 0 : 0.018·sp + off×0.085
whineFreq = 380 + sp×620 + boost×180; whineGain = boost
```

All parameters change smoothly with `setTargetAtTime` (time constants 0.045–0.1 s); when `active === false` (menu / pause / results) the gains return to zero. Every frame `updateEngineAudioFrame()` maps `state` to `{ active, countdown, speedPct, throttle, boosting, braking, offroad, time }` and calls `updateEngine`.

### 5.4 Effect Recipes (`Sound.sfx`)

| Method | Trigger | Synthesis layers |
| --- | --- | --- |
| `click` | All buttons | Triangle 760→540 Hz, 55 ms |
| `countdown(final)` | Each countdown step | Triangle + sine (counts 523 / 784 Hz); go 880 / 1318 Hz and longer |
| `edge` | Hit the road edge | Band-passed noise 1700→600 Hz + square 165→62 Hz (lowpass 900) |
| `offroad` | Leave the road (forest) | Low-passed noise 720→180 Hz + sine 96→42 Hz |
| `oncoming` | Enter the oncoming lane | Two rounds of horn-like double tones (saw 466 + square 349 Hz through 1500 / 1100 low-pass) + band-passed noise |
| `same` | Scrape a same-direction car | Band-passed scrape 2400→700 Hz + low-passed noise 500→140 + triangle 190→70 + square 720→260 |
| `crash` | Hit an oncoming car | Low-passed burst noise 2600→260 + high band-passed debris + saw 150→36 + triangle 620→180 |
| `pickup` | Hit an energy orb | Four-note pentatonic arpeggio (MIDI 86 / 90 / 93 / 98, each triangle + octave sine, 55 ms apart) |
| `boost` | Nitro starts | Band-passed noise 420→2400 + saw 130→300 |
| `zone` | Zone change | Triangle double tone 659.25 / 987.77 Hz |
| `vanish` | Orb dissipates at low speed | Sine 720→230 + triangle 480→180 + band-passed noise 1800→480 |
| `gameover(reason, record)` | Enter results | Six descending triangle notes (78→66); an ascending four-note flourish (74→86) on a new record |

Low-level helpers: `sfxTone(type, f0, f1, dur, vol, delay, cutoff)` (oscillator + 6 ms attack + exponential decay + optional low-pass) and `sfxNoise(type, f0, f1, dur, q, vol, delay, attack)` (looping noise buffer + sweepable filter + envelope); they only sound when `ctx.state === 'running' && enabled.sfx`.

---

## 6. Rendering Pipeline (`04 · render`)

### 6.1 Canvas and Resolution

`resizeCanvas()`: `W = max(320, innerWidth)`, `H = max(320, innerHeight)`, `DPR = min(devicePixelRatio, 2)`; if `W × H × DPR² > 4,600,000` DPR is capped at 1.5; the pixel size is `W·DPR × H·DPR`, and `ctx.setTransform(DPR, 0, 0, DPR, 0, 0)` keeps all drawing in CSS pixels.

### 6.2 Sky `drawSky(P)`

Back to front: three-stop sky gradient (`skyTop → skyMid → skyLow`) → stars (150 at night, `STARS` holds position / size / twinkle phase) → moon / sun (radial glow + disc + halo rings) → clouds (`drawClouds` two layers: `CLOUDS_BACK` / `CLOUDS_MID`, radial-gradient puffs that pan with `state.pan` and darken with `nightMix`) → ridges (`drawRidge` three layers: base y, amplitude, colour, pan factor, frequency, phase, snow flag; ridges are polylines built from summed sines, snow caps are conditional triangular patches) → birds `drawBirds(P, alpha)` (a few V-shaped silhouettes by day).

### 6.3 Pseudo-3D Projection and Road Segments

```js
function projectBoundary(zRel, worldY, centerOff, camY) {
  const scale = CAM_DEPTH / zRel;
  return {
    x: W / 2 + (centerOff - state.playerX * ROAD_W) * scale * W / 2,
    y: H / 2 - (worldY - camY) * scale * H / 2,
    w: scale * ROAD_W * W / 2,
  };
}
```

`renderWorld(P)` every frame:

1. `posMod = mod(state.position, TRACK_LEN)`, `baseIdx`, `basePercent`; from the player's segment `pIdx` derive `playerY` and `camY = playerY + CAM_HEIGHT`; `drawSky(P)`;
2. `samples.fill(null); drawn.fill(false);`
3. Project each segment for `n = 0 … DRAW_DIST − 1` (see 6.4), writing `samples[n] = p1`, `samples[n + 1] = p2`;
4. Skip conditions: `!p1.valid || !p2.valid` (near end within 4 units of the camera plane), `p1.z <= CAM_DEPTH`, `p2.y >= p1.y − 0.02` (back-facing / too small), `p2.y >= maxy` (occluded by nearer hills); otherwise `drawRoadSegment(seg, p1, p2, n, P)`, `maxy = p2.y`, `drawn[n] = true`;
5. `drawDecor(P, baseIdx)` (roadside sprites / cliff walls / guardrails / bridge / towers, far to near);
6. `drawFireflies(P)` (night), `drawHeadlightPool(P)` (night light pool), `drawSpeedLines(P)`, `drawRoadItems(P, posMod)` (vehicles and orbs, far to near).

`band(p1, p2, a, b, color)` draws a trapezoid whose edges sit at `lat = a / b`; the bands of `drawRoadSegment` (after widening):

| Area | lat range | Colour |
| --- | --- | --- |
| Terrain base (full row) | whole screen | `terrainKeys(zone)` picks two alternating colours per forest / cliff / bridge / steep (`alt = floor(index / RUMBLE_LEN) & 1`) |
| Rumble strip | ±[1.395, 1.5825] | `rumbleA` (vermilion) / `rumbleB` (cream) alternating |
| Asphalt | ±1.395 | `roadA / roadB` alternating |
| White edge lines | ±[1.272, 1.3275] | `roadEdge` |
| Centre double yellow | ±[0.03, 0.078] | `roadYellow` |
| Distance fog | whole row | `P.fog`, α = `FOG_TABLE[n] × 0.94` |

### 6.4 Continuous Integration of Lateral Curve Offsets

The old code shifted every boundary ahead sideways by `(2n−1)·curve` whenever the camera crossed a segment boundary, making the road and vehicles flicker on curves. The current implementation counts only the remaining fraction `d = 1 − basePercent` of the camera's base segment, and `d = 1` for every following segment:

```text
x  = 0   // lateral offset of the current segment's near boundary from the camera heading
dx = 0   // accumulated slope (offset added per full segment)
for n = 0 .. DRAW_DIST-1:
    d      = (n === 0) ? (1 - basePercent) : 1
    c      = seg.curve
    xEnd   = x + dx × d + 0.5 × c × d²       // trapezoid integral to the far end of this segment
    dxEnd  = dx + c × d
    p1 = projectBoundary(z1, seg.y1, x,    camY)
    p2 = projectBoundary(z2, seg.y2, xEnd, camY)
    x  = xEnd; dx = dxEnd
```

As `basePercent → 1`, `d → 0`, `xEnd → 0` and `dxEnd → 0`, matching the next segment's `basePercent = 0` initial state exactly, so all far boundary screen positions are continuous in time; far away it is equivalent to the quadratic integral `0.5·c·n²`, preserving the original curve feel (measured: 7231 boundary samples, 0 reversals).

### 6.5 Cliff Wall and Guardrail

- `drawCliffWall(seg, s1, s2, P, alpha, n)`: the wall narrows upward from `baseLat = 1.905` to `topLat = 2.355`; height `wallHeightAt(index) = clamp(880 + 360·sin(k×0.19+1.2) + 260·sin(k×0.057+0.4) + 150·sin(k×0.43), 420, 1850) × ramp` (`wallRamp` eases over the first and last 12 segments of a cliff run); draws the main face (`wallA / wallB` alternating), lit top layer, shaded lower faces, lit top edge stroke, two strata lines (f = 0.4 / 0.62) and vertical cracks / facets chosen by hash.
- `drawGuardrail(seg, s1, s2, P, alpha, side, n)`: `lat = side × 1.755`; a post (with reflector) every 3 segments and a two-tone rail band.
- Only `zone === 'cliff'` draws the cliff wall (right) and the left guardrail; valley crags / rocks / bushes were already placed per segment by `decorateTrack`.

### 6.6 Suspension Bridge

- `cableHeightAt(b, p)`: cable height profile — 2700 at the tower tops, sagging to 1120 at mid-span and rising again (side spans rise smoothly from anchor 560 to tower top 2700), with towers at `t1 = 54`, `t2 = 210`.
- `drawBridgeSection(seg, s1, s2, P, alpha, n)` (only `zone === 'bridge'`):
  - both deck sides (`lat = ±1.6725`): deck thickness, upper and lower steel beams, posts (every 2 segments), highlight strokes;
  - main cables on both sides (`lat = ±1.875`): thick line + highlight along `cableHeightAt`; a hanger every 3 segments; a lamp-string light every 6 segments (`lighter` blending, brighter at night);
  - when `bp === b.t1 || bp === b.t2`, calls `drawBridgeTower(s1, P, alpha, bp === b.t1)`.
- `drawBridgeTower(s, P, alpha, showBanner)`:
  - `topY = baseY − 2900·px`; the two columns sit at `leftX / rightX = s.x ∓ 1.95·s.w` with width `pw = max(2.4, s.w × 0.085)`, gradient face + lit strip + cap stone;
  - two crossbeams: `beams = [1560, 2360]`, thickness `thick = max(2, 138·px)`, steel → dark → bottom-shadow gradient + top highlight line;
  - **welcome banner** (only when `showBanner === true`, i.e. the first tower): placed in the gap between the upper crossbeam's lower edge `2360 − 69` and the lower crossbeam's upper edge `1560 + 69`; `gapH = 662·px`; drawn when `gapH ≥ 9` and the gap intersects the screen: deep pine-green gradient plate `#1C5A4B → #0D332B` + gold outline `rgba(242,177,52,.95)` + gold rivets on both ends; two lines 「欢迎访问飞狐的部落格」 (`#FFE9A8`) and 「https://lucumt.info」 (`#FFD166`); font size is constrained by both the plate height (0.46 / 0.3×) and the clear width between the columns (84%) and scaled as a whole, with a soft text shadow; the second tower has no banner, so the text appears exactly once per lap on Cloudspine Bridge;
  - lantern at the centre of the lower crossbeam: hanging wire, radial glow (`lighter`, brighter at night), lantern body and core.

### 6.7 Roadside Sprites, Ambient Light and Speed Lines

- `drawSegSprite(sp, n, fade)` → `drawModeImage(key, x, y, pxW, pxH, fade, ax, ay, flip)`: `pxH = sp.h × s.scale × H / 2`; `drawModeImage` cross-fades the day / night sprite sets by `nightMix` and mirrors horizontally when `flip`.
- `drawDecor(P, baseIdx)`: `n` from far to near; cliff segments draw wall → non-sign sprites → signs → left guardrail; bridge segments draw the bridge body (with towers); other segments draw non-sign sprites → signs. Nearer sprites overwrite farther ones.
- `drawFireflies(P)`: deep at night, 16 slowly drifting / twinkling fireflies drawn with `lighter`.
- `drawHeadlightPool(P)`: at night, an elliptical headlight pool is blended onto the lower screen.
- `drawSpeedLines(P)`: when speed exceeds about 52% of top speed or nitro is active, radial speed lines (screen space) generated from `hash`, strength controlled by `state.speed` / `boosting`.

### 6.8 Vehicles and Energy Orb

- `sampleAtRel(rel)`: converts relative distance `rel` to sample index `n = floor(rel / SEG_LEN)` and fraction `t`, interpolating `x / y / w / scale` linearly between `samples[n] / samples[n + 1]`; returns `null` if neither side is marked `drawn`.
- `drawRoadItems(P, posMod)`: collects three kinds of items — oncoming cars (`rel ∈ [620, DRAW_DIST × SEG_LEN)`), same-direction slow vehicles (`rel ∈ [600, …)`), active orbs (`rel ≥ PLAYER_Z − 70`) — sorts by `rel` far to near and samples each; with `traceRoad` enabled, each item is written to `window.__cangling.lastRoadItems`.
- `drawCarItem(car, s, P)`: draws the front-view sprite at `x = s.x + lane·s.w`, `pxW = roadW × 2 × s.w`; at night adds two radial headlight glows (`def.heads`).
- `drawSameCarItem(v, s, P)`: draws the rear-view sprite and adds red tail-light glows at night / dusk (`def.tails`).
- `drawBoxItem(box, s, P)`: full orb visuals (`pxD = 0.12·s.w`):
  1. Light pillar (outer gradient + pulsing bright core) and 6 spiralling energy motes;
  2. Ground array (radial soft glow + rotating dashed ring + expanding pulse ring);
  3. Core glow and the `orb` sprite (plasma inner layers), two tilted orbit rings with running dots, random electric arcs, four-point star glints;
  4. Floating score tag: capsule + pointer + energy diamond + live text `+score` (`orbRewardFor(current speed)`); below 60 km/h the tag dims, its outline and diamond turn amber and 「车速 ≥ 60 km/h 才能撞击」 appears above; the menu demo shows +100 at 60 km/h.

### 6.9 Motorcycle and Rider `drawBike(P)`

```text
bm = bikeMetrics() (k = h / 612, baseY = H × 0.962, baseX = W / 2)
bob    = sin(t×13.5)×0.7 + sin(t×23.1)×0.35 (riding); slow in menu; off-road adds sin(t×39)×2.4
wobble = off-road: sin(t×27)×0.022 + sin(t×13)×0.013
crash  = crashWobble × sin(t×36)
lean   = state.lean + wobble + crash
tumble: tumbleOn = tumbleT > 0 && tumbleDur > 0
        tp = tumbleT / tumbleDur
        tp < 0.82: a = tp / 0.82; lift = sin(π·a)·tumbleH·k; spin = −tumbleDir·2π·a; drift = tumbleDir·sin(π·a)·46·k
        tp ≥ 0.82: b = (tp−0.82)/0.18; lift = sin(π·b)·tumbleH·0.2·k (landing bounce); spin = 0
```

Draw order:

1. **Ground shadow**: ellipse offset by `lean`, shrinking and fading with `liftNorm` while airborne;
2. `translate(bx + drift, by − lift)` → `rotate(lean)` → if `spin` is non-zero, rotate around the bike's centre `cy = −150·k` (`translate(0, cy) → rotate(spin) → translate(0, −cy)`);
3. **Tail-light glow** (radius 138→176k and higher α when braking);
4. **Bike sprite**: cross-fade `BIKE_DAY / BIKE_NIGHT` by `nightMix`;
5. **Tail-light core highlight** (brighter and larger when braking);
6. **Brake light** (`brakeLit = state.braking && screen === 'playing'`): extra radial glow, `lighter` tint over the whole tail lamp, hot core bar;
7. **Turn signals** (`state.turnSide !== 0 && screen === 'playing'`): phase `ph = mod((t − turnStart) × 2.7, 1)`, lit while `ph < 0.56`; when lit: amber glow, tint on the matching half of the tail lamp, lamp body `#FFD35A` + white-hot core; when dark: translucent lamp body only; lamp position `lx = side × 21·k`, `ly = (429 − 612)·k`;
8. **Nitro flames** (Space boost): per exhaust (`ex = ±67·k`, `ey = (577 − 612)·k`) orange-red outer flame + blue-white inner flame + hot core glow, flicker modulated by `sin(t×43)`;
9. **Acceleration flames** (`!boosting && throttle > 0 && screen === 'playing'`): smaller but crisp orange-yellow outer flame + blue-white inner flame + hot core glow (`len = (48 + 30f)·k·flick`), paired with the sparks / light smoke emitted continuously in `updatePlaying`.

`lean` is smoothed in `updatePlaying` via `leanTarget = steerVis × 0.24 + curve × 0.032` (first-order low-pass `dt × 8`) and the attract-mode sway in `updateAttract`.

### 6.10 Particles and Floating Text

- `particles` is an object-pool array (cap about 280) with fields `x, y, vx, vy, grav, drag, life, max, size, color, shape, alpha, rot, vr, grow`; `drawParticles(P)` supports `ring` (expanding / contracting) and `circle / rect`; colours come from `P[color]` in the current frame palette (`spark, boost, roadEdge, smoke, dust, tealFX, rumbleA, …`).
- `burstSparks(kind)` presets: `crash` (head-on sparks + smoke), `edge` (edge sparks), `offroad` (dust), `same` (scrape sparks + smoke), `energy` (multi-layer shockwave rings + cyan / gold particles + rising motes), `vanish` (pale cyan ring + cool motes + light smoke), `land` (tumble landing dust + sparks), `boost` (nitro flame embers).
- `floatTexts`: `addFloat(delta, label, tone)` (large score + small caption, staggered when triggered rapidly), `addNotice(label)` (plain notice without a number); `drawFloatTexts()` draws outlined text that rises and fades.
- `addFeed(delta, label, tone)`: top-left event-feed DOM chips (up to 4, fade after 2.35 s).

### 6.11 Main Render Entry

`render()`: `framePalette(state.nightMix)` → random translation shake from `state.shake` (only when `shake > 0.1`) → `renderWorld(P)` → energy flash (`energyFlash`) → `drawBike(P)` → `drawParticles(P)` → `drawFloatTexts()` → red oncoming-lane edge warning (`dangerFlash`).

### 6.12 Render Interpolation `renderWithInterpolation(alpha)`

```text
if (!rInterp.valid || alpha >= 0.999) { render(); return; }
save render-facing state fields (position, playerX, speed, timeAbs, lean, steerVis, pan, energyFlash, dangerFlash, shake, crashWobble)
mix(prev, cur, limit) = |cur − prev| > limit ? cur : lerp(prev, cur, alpha)   // no interpolation on teleport / reset
state.position = lerp(rInterp.position, cur, alpha) with wrap-around correction (cur if |Δ| > 4000)
other fields use mix() with their own limits
for each object in cars / sameCars / boxes: if the reference is unchanged and |Δz| ≤ 1500, temporarily set o.z = lerp(prevZ, curZ, alpha) and record it for restore
render()
restore every temporary state and z change
```

`snapshotRenderPrev()` is called before every `step(FIXED)` and saves the "before-step" values, so when a frame runs several steps `rInterp` is the state before the last step, and `alpha = simAcc / FIXED` is exactly the fraction of time elapsed since that step. On 60 / 120 / 144 Hz displays the rendered position advances evenly with real time; respawns (`|Δz| > 1500`) and start teleports (`|Δposition| > 4000`) skip interpolation automatically. `viewAlpha` is reused by the mini-map `drawNavMap` so its marker stays perfectly in sync with the main view.

---

## 7. Game Logic (`05 · game`)

### 7.1 Global State `state`

| Group | Fields | Meaning |
| --- | --- | --- |
| Flow | `screen, prevScreen, difficulty, finishReason` | Current screen and end reason (`edge / offroad / oncoming / same / car / wrongway / offroad_timeout / fall_bridge / fall_cliff`) |
| Position / motion | `position, playerX, speed, throttle, braking, boosting, boostLocked, offroad, boost, lean, steerVis` | `position` is track progress; `boost` is nitro left (0–100) |
| Lights | `turnSide, turnTimer, turnStart` | Turn signal: current side (−1 / 1), remaining extra-blink time (0.42 s after release), start time |
| Feedback | `shake, crashWobble, energyFlash, dangerFlash` | Screen shake, crash wobble, energy flash, red oncoming-lane edge |
| Tumble | `tumbleT, tumbleDur, tumbleDir, tumbleH` | Crash tumble progress / duration / direction / lift height |
| Timing | `timeAbs, runTime, orbClock, pan` | Global time, run time, orb clock, sky pan |
| Score | `score, peak, distance` | Current score, run peak (for the leaderboard), distance in km |
| Penalties | `edgeCd, offroadCd, carCd, sameCd, oncomingArmed, oncomingTime, offroadTime` | Cooldowns and stay timers |
| Statistics | `counts { edge, offroad, oncoming, same, car, box }` | Results and leaderboard records |
| Other | `zoneKey, zoneName, zoneDesc, slope, gear, newRecord, recordRank, lastRecordId, exhaustAcc, dustAcc, zoneBannerTimer, nightMix` | Zone info, gear, ranking results, effect accumulators |

Module-level objects: `cars` (oncoming cars), `sameCars` (same-direction slow vehicles), `boxes` (orb pool), `particles`, `floatTexts`.

### 7.2 State Machine and Screen Switching

```text
menu ──Enter / start──▶ countdown ──2.6 s──▶ playing
playing ──Esc/P/blur/hidden──▶ paused ──Enter/Esc/P/resume──▶ playing
paused ──restart──▶ countdown; paused ──main menu──▶ menu
playing ──score 0 / stay limit / off the road──▶ gameover ──Enter / another run──▶ countdown; ──Esc / main menu──▶ menu
```

- `setScreen(name)`: toggles the `hidden` class on `#menu / #hud / #countdown / #pause / #gameover` and writes `#app.dataset.screen`; hides the zone banner when leaving riding screens.
- `enterMenu()`: resets `state` (position, player, speed, score, counts, cooldowns, turn signal, tumble, orb clock, …), `initTraffic()`, `initBoxes()`, clears the event feed and banner, `setScreen('menu')`, `Sound.setBgmState('menu')`.
- `startGame()`: closes the share / leaderboard / exit sheets first, resets state (`position = 0`, `playerX = 0.72`, `speed = 0`, `score = 100`…), `initTraffic()`, `initBoxes()`, `setScreen('countdown')`, `countdown = 2.6`, `Sound.setBgmState('play')`.
- `beginRiding()`: `setScreen('playing')`, shows the starting zone banner and the go cue.
- `pauseGame()` / `resumeGame()`: freeze / resume, `Sound.setBgmState('pause')` / `'play'`, clear keys and render the pause panel data when pausing.
- `backToMenu()`: closes sheets, `enterMenu()`, refreshes the settings UI.
- `endRun(reason)`: only from `playing`; records `finishReason`, clears throttle / braking / keys / shake, `saveRecord()` writes the leaderboard, `setScreen('gameover')`, `renderGameOver()`, `Sound.setBgmState('over')`, `Sound.sfxGameOver(reason, newRecord)`.

### 7.3 Input

- `keys = { ArrowLeft, ArrowRight, ArrowUp, ArrowDown, Space }` holds the pressed state; `onKeyDown` first `preventDefault`s arrows / Space / Enter, then calls `Sound.unlock()` and writes `keys[code]`.
- Sheet interception order (checked immediately after writing `keys`; a hit returns early):

```text
handleExitKey(e)        → exit screen: Esc/Enter back to menu; ← → switch ranking difficulty; other keys swallowed
handleBoardKey(e)       → local leaderboard: Esc closes; ← → switch difficulty page; other keys swallowed
handleShareKey(e)       → share panel: Esc closes; other keys swallowed
handleRouteMapKey(e)    → route planner: Esc / M closes; Enter starts; ← → switch zone; other keys swallowed
```

- Then `if (e.repeat) return;`: `M` → open the route planner from the menu / pause, and from riding pause first; `Q` → open the exit screen from menu / pause / results; `Enter` → start from menu / results, resume from pause; `Esc` / `P` → pause while riding / counting down, resume while paused, return to the menu from results with `Esc`.
- `onKeyUp` resets `keys`; `clearKeys()` clears all keys and the `active` class on touch buttons; `window.blur` and `visibilitychange` (auto-pause if riding / counting down when hidden).
- Touch: `#touch button[data-vkey]` writes `keys[vkey]` directly through `pointerdown / pointerup / pointercancel / lostpointercapture`.

### 7.4 Traffic System

- `initTraffic()`:
  - **Oncoming cars** `cars`: count = `d.traffic` (3 / 5 / 7); initial positions spread randomly 42–(42 + min(142, n×22) + 9) segments ahead; types cycle through `CAR_TYPES` (cream sedan / amber sedan / van / truck); speed random within `d.trafficSpd`; `lane = −0.705`; `halfW = CAR_TYPES[type].halfW`;
  - **Same-direction slow vehicles** `sameCars`: count = `d.sameTraffic` (2 / 3 / 5); initial segments: easy `[142, 438]`, medium `[112, 320, 530]`, hard `[96, 236, 382, 528, 672]` (plus random offset); types cycle through `SAME_TYPES` (sedan / van / truck rear views); speeds 36–46 / 31–40 / 25–33 km/h; `lane = 0.555 + rand × 0.105`.
- `moveTraffic(dt)`:
  - Oncoming cars: `z = mod(z − speed × 24 × dt, TRACK_LEN)`; once `rel = mod(z − position, TRACK_LEN) > TRACK_LEN − 4500` (passed behind the player) they are re-deployed `(DRAW_DIST + 6 + rand × 58)` segments ahead with a new speed and up to 4 avoidance checks (if closer than `< 1500` to another oncoming car, move `+2200` further);
  - Slow vehicles: `z = mod(z + speed × 24 × dt, TRACK_LEN)`; once overtaken and behind the player (`rel > TRACK_LEN − 4500`) they are re-deployed `(DRAW_DIST + 12 + rand × 55)` segments ahead with a new random lane and avoidance against other slow vehicles (`< 1900` → `+2600`).

### 7.5 Energy Orb System

**Constants**:

| Constant | Value | Meaning |
| --- | --- | --- |
| `ORB_LANE_MIN / ORB_LANE_MAX` | 0.45 / 0.87 | Orbs appear only inside your own lane (right lane interior; centre ≈ 0.70 after widening) |
| `ORB_MAX_PER_MIN` | 2 | At most 2 spawns in any 60 s game-time window |
| `ORB_MIN_GAP` | 25 s | Minimum gap between two spawns |
| `ORB_MIN_SPEED` | 60 km/h | Below this speed the orb cannot be hit (dissipates) |
| `ORB_BASE_SCORE` | 100 | Base score for a hit at 60 km/h |

**Pool and cadence**:

- `boxes` holds 2 fixed objects (`{ z, lane, seed, serial, active }`): `initBoxes()` places the first 22 segments ahead at lane 0.705, marks it active and logs the `orbClock` moment in `orbLog`; the second stays inactive and pre-positioned 420 segments out.
- `orbSpawnAllowed(now)`: first drops `orbLog` entries `≤ now − 60`; returns false if `≥ 2` remain or the last entry is less than 25 s old; otherwise true.
- `spawnOrbAhead(box)`: places the orb in the fog `(DRAW_DIST + 6 + rand × 12)` segments ahead with a random `orbLane()`, pushes `now` to `orbLog`, and `resolveBoxConflict` moves it `+2800` segments if too close to another orb (`< 1100`) or a slow vehicle (`< 1900`).
- `updateOrbSpawns()`: only tries to refill the first inactive orb, and only when allowed (so a single orb is active at a time).
- `retireOrb(box)`: marks the orb inactive and immediately tries to refill (still gated by `orbSpawnAllowed`); `recyclePassedBoxes()` retires an active orb left more than `TRACK_LEN − 3200` behind.
- `orbClock` only advances in `step()` while `screen ∈ {menu, countdown, playing}`, so frequency limits are counted in game time and the menu demo never consumes quota ahead of time.

**Scoring and dissipation**:

- `orbRewardFor(speed) = 100 + max(0, round(speed − 60))`: +100 at 60 km/h, +1 for every extra km/h (Easy top speed 160 → +200; Medium nitro 244 → +284; Hard nitro 298 → +338).
- Collision condition (`updatePlaying`): longitudinal `|dz| < 210` and lateral `|playerX − box.lane| < 0.25`;
  - `speed ≥ ORB_MIN_SPEED` → `collectBox(box)`: add score, update `peak`, `counts.box += 1`, shake 4.5, `energyFlash = 0.85`, `Sound.sfxPickup()`, `burstSparks('energy')`, feed chip and floating `+reward 撞击能量球`, score bounce animation, `retireOrb(box)`;
  - `speed < ORB_MIN_SPEED` → `vanishOrb(box)`: `burstSparks('vanish')`, `addNotice('车速不足 60 km/h · 能量球消散')`, `Sound.sfxVanish()`, `retireOrb(box)` (no score, not counted in `counts.box`).

### 7.6 Scoring, Penalties and Stay Limits

`PENALTY` table:

| kind | delta | label | cd (s) | shake | Special effects |
| --- | --- | --- | --- | --- | --- |
| `edge` | −10 | 撞到路缘 | 0.95 | 7 | speed ×0.94; edge sparks; `sfxEdge` |
| `offroad` | −20 | 离开道路 | 1.35 | 10 | speed ×0.85; dust; `sfxOffroad` |
| `oncoming` | −20 | 驶入对向车道 | 0 | 9 | speed ×0.96; `dangerFlash = 0.8`; horn double tone `sfxOncoming` |
| `same` | −20 | 剐蹭同向车辆 | 1.8 | 11 | `crashWobble = 0.13`; speed ×0.4; `dangerFlash = 0.55`; sparks + smoke `burstSparks('same')`; `sfxSame`; **`startTumble('same')`** |
| `car` | −30 | 迎面相撞 | 1.4 | 18 | `crashWobble = 0.2`; speed ×0.34; `burstSparks('crash')`; `sfxCrash`; **`startTumble('car')`** |

`applyPenalty(kind)`: deduct score (min 0) → `counts[kind] += 1` → `shake` → per-kind effects + tumble trigger → feed / floating text / score shake → if `score ≤ 0`, `endRun(kind)`.

**Stay limits and falling** (`updatePlaying`):

- Oncoming lane: `playerX > 0.09` re-arms `oncomingArmed`; `playerX < −0.09` while armed triggers one `oncoming` penalty. `playerX < −0.09` accumulates `oncomingTime`; reaching `ONCOMING_LIMIT_SEC = 5` → `endRun('wrongway')` (HUD shows 「逆行 x.x 秒后收车」); cleared when back on the right side.
- Off the road (`|playerX| ≥ 1.65`):
  - `FALL_ZONE = { cliff, bridge, steep }` (Cliff Walkway, Echo Crag, Cloudspine Bridge, Eagle's Beak Climb) → immediately `endRun(pSeg.zone === 'bridge' ? 'fall_bridge' : 'fall_cliff')`;
  - forest zones (Pine Post Trail, Downhill Forest Road) → accumulate `offroadTime`; reaching `OFFROAD_LIMIT_SEC = 10` → `endRun('offroad_timeout')` (HUD shows 「出界 x.x 秒后收车」); cleared when back on the road.
- `updateHudDom()` compares both remaining times every frame and shows the more urgent one: `.hud-wrongway.show`, amber theme in `offroad` mode, badge text (逆行 / 出界), description and the `#wrongway-left` countdown (one decimal).
- The results title (`renderGameOver`) depends on `finishReason`: `wrongway → 对向车道滞留 5 秒 · 强制收车`, `offroad_timeout → 离开道路 10 秒未返回 · 强制收车`, `fall_bridge → 冲出桥面 · 坠入云脊峡谷`, `fall_cliff → 冲出悬崖 · 坠入深谷`, otherwise `积分耗尽 · 行程结束`.

**Crash tumble `startTumble(kind)`**:

```text
strong  = kind === 'car'
tumbleT = 0.0001; tumbleDur = strong ? 1.15 : 0.95; tumbleH = strong ? 200 : 150
tumbleDir = steering direction just before impact (left → −1, right → +1), random ±1 when not steering
```

- `step()` advances `tumbleT` independently of the screen: crossing `0.82 × tumbleDur` fires `burstSparks('land')` and `shake ≥ 3.5` (landing dust / sparks); reaching `tumbleDur` resets to 0. Because this logic lives at the top of `step()` rather than inside `updatePlaying`, the flip still finishes behind the results sheet even when the collision drives the score to 0 and switches the screen to `gameover`.
- `drawBike` derives lift height, the full rotation (`−tumbleDir × 2π × a`, upright again exactly at landing), lateral drift and the landing bounce from `tp = tumbleT / tumbleDur`; the shadow shrinks and fades; all lights and flames rotate with the bike.

### 7.7 Main Loop and HUD Beyond Orbs

- `updateCountdown(dt)`: 2.6-second countdown showing 「3、2、1、出发!」 in 0.65 s steps with matching sounds; subtitles hint at the orb rules; ends with `beginRiding()`.
- `updateAttract(dt)`: menu attract demo — fixed 54 km/h, slowly swaying between `0.72 ± 0.075`, advancing position, traffic and orbs, cycling zone info.
- `updateHudDom()`: speed number and arc `stroke-dashoffset`, nitro arc, `#speedo.boosting`, distance, slope, zone name and slope capsule, gear, nitro value, stay warning, `drawNavMap()`.
- `updateEngineAudioFrame()`: assembles engine input and calls `Sound.updateEngine`.
- `frame(now)`: see 2.2.

### 7.8 Saves and Leaderboard

- `SETTINGS_KEY = 'cangling.settings.v1'`: `settings = { difficulty, mode, music, sfx }` (`loadSettings / saveSettings`, each field validated on read).
- `BOARD_KEY = 'cangling.board.v1'`: `board` array; `loadBoard()` validates difficulty and score per entry and normalises to `{ id, score, finalScore, distance, time, boxes, edge, offroad, oncoming, same, car, difficulty, mode, date }`; `sortBoard` orders by `score ↓ → distance ↓ → time ↑ → date ↑`; `trimBoard` keeps at most 20 entries per difficulty.
- `saveRecord()`: builds a record from the run's `peak / distance / runTime / counts / difficulty / mode / Date.now()` → inserts → trims → computes the same-difficulty rank into `state.recordRank`, `state.newRecord = (rank === 0)`, `state.lastRecordId` → writes back to `localStorage`.
- `renderBoard(el, highlightId, difficulty)`: menu top 5 (rank, score, distance and time of day) with the empty hint 「暂无记录 · 首趟出发即可登榜」; `renderGameOver` additionally shows the run's rank (new record / hero board #N / not ranked).

### 7.9 Debug Interface `window.__cangling`

- Read-only getters: `state, settings, board, cars, sameCars, boxes, keys, spriteReady`.
- Constants and pure functions: `TRACK_LEN, TOTAL_SEGS, PLAYER_Z, SEG_LEN, ORB_MIN_SPEED, ORB_BASE_SCORE, orbRewardFor, ONCOMING_LIMIT_SEC, OFFROAD_LIMIT_SEC, ONCOMING_X`.
- Controls: `startGame, pauseGame, resumeGame, backToMenu, setMode, setDifficulty, applyPenalty, collectBox` (use with care).
- Observation: `soundDebug(), orbInfo()`; `advanceOrbClock(sec)` (advances the orb clock and tries to refill, used to verify rate limits).
- Sub-interfaces: `map.{open, close, state, zones}` (06), `share.{open, close, state, getShareUrl, buildText, getPosterBlob}` (07), `boardUI.{open, close, state, render}` and `navmap.{geometry, sampleForLap, viewLapZ}` (08), `exitUI.{open, close, state, tryClose}` (09).
- `traceRoad` switch: when true, `drawRoadItems` records `lastRoadItems` and `renderWorld` records `lastSamples` (sample x / y / z, `drawn[]`, `baseIdx`, `basePercent`).

---

## 8. Route Planner Map (`06 · routemap`)

### 8.1 Data Construction

- `PLAN_ZONE_DEFS`: display config for the 6 zones (`key, name, short, color, markerIdx, label, tip`); colours: Pine Post Trail `#2F8A66`, Cliff Walkway `#E0802F`, Cloudspine Bridge `#2E86C8`, Eagle's Beak Climb `#D8472B`, Echo Crag `#C96A2B`, Downhill Forest Road `#2F8A66`.
- `MAP_CTRL`: a closed loop of 30 control points (800×400 design coordinates); `MAP_SPANS` maps control points to 6 spans: `[0,4) [4,11) [11,15) [15,20) [20,25) [25,30)`.
- `buildPlanData()`:
  - counts each `seg.zoneKey` → `PLAN_ZONES[i] = { …def, zone: i, segs, segStart, km: ROUTE_KM × segs / TOTAL_SEGS }` (after doubling, `segs` and `km` per zone double automatically: 168 / 392 / 264 / 412 / 128 / 344 segments, 0.39 / 0.91 / 0.61 / 0.95 / 0.30 / 0.80 km);
  - for the 6 spans, runs Catmull-Rom interpolation with `MAP_STEPS = 22` per control interval to build `ROUTE_SAMPLES` (each point tagged with `zone`) and records each zone's sample range `ROUTE_RANGES[z] = { start, end }`, appending the start point at the end to close the loop.
- `zoneOfSegment(segIdx)`: locates the zone index via `PLAN_ZONES[i].segStart..+segs`; `sampleIndexForSegment(segIdx)`: maps the in-zone fraction to the corresponding route sample index (used by the 「当前位置」 marker when opened from pause).

### 8.2 Drawing (`drawRouteMap`)

- The canvas resizes by `devicePixelRatio`, then transforms to centred 800×400 design coordinates with `scale = min(cw / 800, ch / 400)`; `mapView = { scale, offX, offY, cw, ch }`.
- Layer order: paper base `#EFE6D0` → `drawMapBackground` (contours, pines, peaks 「松风岭」「云脊峰」, meadow patches) → `drawMapRiver` (Cloudspine Gorge with river ripples and slanted label) → `drawMapRoute` (route shadow, cream casing, per-zone coloured stroke, glow on the highlighted zone, fine highlight, direction arrows) → `drawMapMarkers` (numbered zone dots, zone names, start / finish, the 「当前位置」 yellow dot and label when opened from pause, compass rose).
- `drawElevation()`: draws the elevation area from `segments[i].y1 / y2` + six coloured slope polylines + zone boundary ticks + lowest point 「云脊大桥 · 最低点」 and highest point 「鹰嘴陡坡 · 最高点」 labels.

### 8.3 Interaction and Planning Panel

- `buildMapZoneList()` builds the 「沿途路段」 buttons; pointer moves / clicks on the canvas use `pointerToMapZone` to find the nearest route sample (21 px threshold) and highlight its zone; hovering / clicking the side list updates `mapState.hover / selected` and calls `updateMapSelectionUI()` to refresh the tip text.
- `refreshMapPlan()`: computes from `settings.difficulty` the **lap distance** `ROUTE_KM.toFixed(2)` (3.95 km), **estimated full-speed lap time** `TRACK_LEN / (maxSpeed × 24)` (66 s on Medium), top / nitro speed, oncoming cars, same-direction vehicles and orb frequency; menu origin can switch the planning difficulty (segmented buttons), pause origin locks to the run's difficulty and shows 「本局难度：…（已锁定）」; the menu origin starts via `Enter` → `startGame()`.
- `openRouteMap(origin)` / `closeRouteMap()`: shows / hides the `#route-map` sheet, replays the entrance animation with `retriggerSheet`; `handleRouteMapKey` intercepts the keyboard while the sheet is open (`Esc` / `M` closes, `Enter` starts, `←` `→` switch zones, other keys swallowed so they never leak into the game).

---

## 9. Sharing Results (`07 · share`)

### 9.1 Data and Text

- `shareData()`: summarises `state` into `{ score: peak, diffName, diffKey, night, modeName, distanceText, avg (distance / (runTime / 3600) rounded when runTime > 0.2), timeText: fmtTime(runTime), boxes, newRecord, rank: recordRank, dateText }`.
- `getShareUrl()`: when the page is served from a non-local `http(s)` host, uses `origin + pathname (without index.html)`; `file://` / localhost falls back to `SHARE_FALLBACK_URL = 'https://motorcycle.lucumt.info/'`.
- `buildShareText(data, url)`: four lines — score and whether it is a new record; difficulty / time of day / distance / average speed / orb hits; the fixed tagline 「穿越松林驿道、悬崖栈道、云脊大桥与鹰嘴陡坡，云在轮下，路在崖边。」; and the game link.

### 9.2 Result Poster `drawSharePoster(data)` (720×1000)

| Area | Content |
| --- | --- |
| Sky and celestial body | Two sky gradients (day / night); 80 stars at night; sun / moon at (606, 150) (radius 42 / 46) with halo and lunar maria; two clouds |
| Ridges | Three layers of sine-summed ridge silhouettes (colour varies with day / night) + far haze gradient + foreground pine silhouettes |
| Road | Perspective road with cream edge lines, vermilion shoulders and dark asphalt running to the bottom edge |
| Top | Translucent capsule top-left 「G318 苍岭风景道 · 山道摩托骑行」; top-right 「白昼 / 星夜」 capsule; big title 「苍岭天路」 (Kai fallback stack, dark drop shadow); vermilion 「摩旅」 seal (rotated 0.07 rad, two characters vertical); 「云在轮下，路在崖边。」 |
| Paper score slip | Rounded cream card + dashed inner frame + shadow: label 「本局最高积分」; extra-large score (auto-shrinks, ≥ 78 px); top-right 「新纪录」 vermilion stamp or 「英雄榜第 N 名」 capsule; bottom-left date 「分享于 YYYY.MM.DD」; bottom-right 「天色」「难度 · 中等」 chips; dashed divider; four stats (distance km, average speed km/h, orbs hit, ride time); 「路线足迹 · 单圈 3.95 km」 (dynamic `ROUTE_KM`); six-zone coloured curve with nodes; zone name sequence |
| Bottom | Gradient darkening; 「来苍岭天路，和我跑一趟山道」; gold-outlined link capsule (protocol and trailing slash removed) + 「打开即玩 · 无需下载」; footer 「G318 苍岭风景道 · 分享于 YYYY.MM.DD」 |

### 9.3 Share Flow

- `openShareModal()`: ignored while the route map is open; collects data, builds the text, draws the poster, starts `refreshSharePosterBlob()` (`canvas.toBlob` asynchronously produces the PNG Blob into `shareState.posterBlob`), updates the summary badges and capability note, shows `#share-modal` and focuses the primary button.
- `shareToFriends()`: when `navigator.share` exists — if `File` and `navigator.canShare` accept `{ files: [posterPNG] }`, shares `{ title, text, files }` (the link is already in the text), otherwise shares `{ title, text, url }`; user cancel (`AbortError`) returns silently; other failures or unsupported browsers automatically fall back to `copyTextToClipboard`.
- `copyTextToClipboard(text)`: prefers `navigator.clipboard.writeText` (secure context), otherwise falls back to a hidden `textarea` + `document.execCommand('copy')`.
- `saveSharePoster()`: awaits `ensureSharePosterBlob()`, then triggers a download via `URL.createObjectURL(blob)` + `<a download="cangling-tianlu-score-{score}.png">` and revokes the URL after a delay.
- Every action reports through `showShareToast(msg)`; clicking the text box selects everything; `handleShareKey` intercepts `Esc` (close) and other keys while the panel is open (`Tab` passes so focus stays reachable); clicking the backdrop closes.

---

## 10. Mini Navigation Map and Local Leaderboard (`08 · navboard`)

### 10.1 Mini Navigation Map

- **Geometry**: `initNavMap()` measures the bounding box of `ROUTE_SAMPLES` (`minX/maxX/minY/maxY`), scales it proportionally into a `NAV_W = 200` design width with `PAD = 9` to produce `NAVID.pts`, sets `NAVID.h = ceil(spanY × k + 2 × PAD)` and the `aspect-ratio` of `#navmap-canvas` to `w / h`; it also updates `.navmap-lap` to `环线 ${ROUTE_KM.toFixed(2)} km`.
- **Position mapping**: `navViewLapZ()` computes the lap progress `lapZ = mod(pos + PLAYER_Z, TRACK_LEN)` using the same interpolation as the main view (`rInterp + viewAlpha`) → `navSegmentAt(lapZ / SEG_LEN)` returns `{ zi, z, f }` (zone index, zone def, fractional sample index `f = range.start + local × (count − 1)`).
- **Drawing `drawNavMap()`** (called every frame by `updateHudDom`; the canvas sizes itself from CSS pixels × DPR):
  1. Dark backing for the whole loop;
  2. Ridden part (`0 → curF`) in pale cream; the route ahead highlighted in each zone's colour (for every zone from the current one, trace `max(range.start, curF) → range.end − 1`);
  3. Start / finish red-and-white dot;
  4. Current position: heading cone (26-design-unit amber fan gradient), pulse ring (`sin(timeAbs × 5.4)`), white disc + vermilion navigation arrow rotated to the route tangent;
  5. Top DOM: zone colour dot, zone name, index `n/6`; bottom: distance ridden this lap `km` (refreshed live from `lapZ`, two decimals).
- **Styling**: dark translucent card (automatically night-blue in night mode), `pointer-events: none`; on desktop below the top-right HUD buttons (`top = clamp(...) + 52px`, 178 px wide); on phones 124 px wide at `top: 102px` with the lap-total text hidden; never overlaps the score card, zone capsule, action buttons, speedometer or touch buttons.

### 10.2 Local Leaderboard Panel

- `renderBoardPanel(panel, diff, highlightId)`: shared rendering core, `panel = { summary, tabs, note, list }`.
  - Summary: `本地记录 N 条 / 最高积分 / 累计里程 km / 累计能量球 次`;
  - Page buttons `data-diff=easy|medium|hard` toggle `active` and `aria-pressed`;
  - Rows: medal (gold / silver / bronze discs for the top three) or a two-digit rank, peak score, a 「本局」 tag (the whole row gets `.current` when `id === highlightId`), distance, ride time, orb count, time-of-day chip, completion time (`formatRecordDate` outputs `YYYY-MM-DD HH:mm`, invalid time → `—`); an empty state shows guidance text.
- `renderBoardModal()` maintains the availability of 「清空该难度记录」 on top of the shared renderer; `clearBoardForCurrent()` is a two-step confirm (first click enters `confirm` and starts a 3.5-second reset timer; the second click filters `board`, writes back to `localStorage`, and refreshes the modal plus the menu / results top-five boards).
- Modal interaction: `openBoardModal(diff, highlightId)` (closes the share panel first if open), `closeBoardModal`, `handleBoardKey` (`Esc` closes, `←` `→` switch difficulty pages, other keys swallowed), backdrop click closes; `setBoardTab(diff)`.

---

## 11. Exit Game (`09 · exit`)

- **Entries**: `#menu-exit-btn` at the bottom of the main menu, `#pause-exit-btn` in the pause sheet, `#over-exit-btn` on the results sheet, and the `KeyQ` branch in `onKeyDown` (only on `menu / paused / gameover`).
- **`openExitScreen(from)`**:
  - Calls `pauseGame()` first when triggered while riding / counting down; closes the leaderboard / share sheets if open;
  - Normalises the source: `gameover → 'gameover'`, `menu → 'menu'`, anything else (pause) → `'pause'`; difficulty comes from the menu selection (`settings.difficulty`) or the run's difficulty (`state.difficulty`);
  - Resets the hint text, calls `renderExitScreen()`, shows `#exit-screen`, clears keys, `Sound.sfxClick()`, `Sound.setBgmState('menu')`, focuses the active difficulty tab.
- **`renderExitScreen()`**: reuses `renderBoardPanel` to render the "current local rankings" (the results source highlights the run's record `state.lastRecordId`); the intro text depends on the source:
  - `pause`: `本次骑行到此收车：最高积分 X 分 · 已行驶 Y km（中途退出不计入排行）。下面是这台设备上目前的本地排行：`
  - `gameover`: `本局最高积分 X 分，成绩已保存在本机。下面是这台设备上目前的本地排行：`
  - `menu`: `引擎熄火，山风先替你记着这一程。下面是这台设备上目前的本地排行：`
- **`tryClosePage()`**: the 「关闭页面」 button calls `window.close()` once; 140 ms later, if the page is still alive (scripts may not close tabs they did not open), the hint switches to the bold red 「浏览器没有允许网页自动关闭标签页：请直接关闭此标签页（Ctrl / ⌘ + W），或点「返回主菜单」继续留在游戏。」.
- **`exitReturnToMenu()`**: 「返回主菜单」 button, `Esc` / `Enter` or backdrop click: closes the exit screen with a click sound; if the source is not the menu (or the current screen is not the menu), calls `backToMenu()` to return and reset the session; from the menu it only closes the sheet.
- `handleExitKey`: `Esc` / `Enter` back to the menu; `←` `→` switch ranking difficulty pages; other keys swallowed (`Tab` passes). `handleExitKey` has the highest priority in `onKeyDown` (before leaderboard / share / map).
- The exit screen does not change the game state machine: exiting from pause abandons the run (nothing written to the leaderboard); exiting from results returns to the menu with the record already saved.

---

## 12. Presentation Layer (HTML + CSS)

### 12.1 Page Structure

| Region | Key elements | Notes |
| --- | --- | --- |
| Canvas layer | `canvas#scene`, `#vignette` (vignette), `#flash` (full-screen flash) | Canvas resizes with the window; overlays are pure CSS |
| HUD `#hud` | `.hud-score` (score card), `#event-feed`, `.hud-zone` (zone name + slope), `.hud-wrongway` (stay warning), `.hud-actions` (map / day-night / sound / pause / GitHub), `.hud-navmap` (mini map), `.hud-readouts` (distance / slope), `.speedo` (arc speedometer, nitro ring, gear, `空格 氮气` tag) | `pointer-events: none`, only the button group uses `auto` |
| Main menu `#menu` | `.menu-top` (G318 shield, 「路线图 · 提前规划」, day/night, sound, GitHub), `.menu-hero` (title + 「摩旅」 seal + pass panel), `.menu-bottom` (control hints + `Q 退出游戏`) | The pass holds time-of-day segments, three difficulty cards, sound toggles, the hero board (top 5 + 「本地排行 ›」), the rules summary (`pass-note`) and the start button |
| Sheets | `#countdown`, `#zone-banner`, `#pause`, `#gameover`, `#route-map`, `#share-modal`, `#board-modal`, `#exit-screen` | All `.overlay`, toggled via the `hidden` class; `retriggerSheet` replays the `sheet` entrance animation |
| Touch | `#touch`: left / right, accelerate / brake, nitro | Shown only on touch / narrow screens |

### 12.2 CSS Variables, Themes and Components

- `:root` design tokens: `--paper #F3ECD9`, `--paper-hi #FBF7EC`, `--ink #152622`, `--ink-2 #40514A`, `--ink-3 #6E7B73`, `--vermilion #E4572E`, `--amber #F2B134`, `--pine #1D4B42`, `--hud-panel / --hud-text`, `--font-body / --font-num`, etc.
- Day / night theme: `body[data-mode="night"]` switches HUD panels, the zone capsule, the mini map, the speedometer background and gauge outlines to night-blue translucent tones.
- Key animations: score bounce / shake (`scoreUp / scoreDown`), feed slide-in (`feedIn`), zone banner slide-in, sheet entrance, chamfered score card via `clip-path`, stay-warning pulsing outline (`wwPulse`), hover states on cards and buttons.
- Components: segmented controls `.segmented / .seg-btn`, difficulty cards `.diff-btn`, capsules `.map-pill`, icon buttons `.icon-btn(.paper)`, rounded `kbd` keycaps, chamfered paper sheets `.sheet` (paper grain via `::before`, cut top-right corner), medals `.br-medal`, time-of-day chips `.br-chip`, poster preview, common buttons `.btn-primary / .btn-ghost / .btn-text`.

### 12.3 Responsive Breakpoints

| Media query | Main adjustments |
| --- | --- |
| `max-height: 800px` and `min-width: 761px` | Tightens vertical spacing in the main menu and pass |
| `max-width: 1100px` and `min-width: 761px` | Narrower pass; hides the small rule text on the score card |
| `max-width: 900px` and `min-width: 761px` | Hides the lede and footer note; adjusts zone capsule centring; shorter route-map labels |
| `max-width: 760px` | Phone portrait: scrollable main menu; tighter HUD (readouts and nitro tag hidden); 36 px action buttons; 124 px mini map moved below the buttons; stay warning moved to the bottom-left above the touch keys; 122 px speedometer raised to clear the touch area; `#touch` shows 58 px keys; full-width scrollable sheets; leaderboard rows hide time / orb columns; share poster and text stack vertically; route map stacks vertically |
| `max-width: 380px` | Further shrinks the zone capsule, speedometer and touch keys |
| `prefers-reduced-motion: reduce` | Compresses animation and transition durations to 0.01 ms |

### 12.4 Keyboard Dispatch Priority

```text
onKeyDown(e)
  ├ preventDefault (arrows / Space / Enter) → Sound.unlock() → keys[code] = true
  ├ handleExitKey(e)             (exit screen open)
  ├ handleBoardKey(e)            (local leaderboard open)
  ├ handleShareKey(e)            (share panel open)
  ├ handleRouteMapKey(e)         (route planner open)
  ├ e.repeat → return
  ├ KeyM → open the route planner from menu / pause / riding (pausing first)
  ├ KeyQ → open the exit screen from menu / pause / results
  └ Enter / Escape / KeyP → start / resume / pause / back to main menu
```

Sheets are mutually exclusive: `openExitScreen` closes the leaderboard / share sheets first; `openBoardModal` closes the share panel first; the route planner is tracked by `mapState.open` independently and pauses the game before opening from riding.

### 12.5 Site Icon

`favicon.ico` is painted procedurally on Canvas and packed as PNG-in-ICO (16, 32, 48, 256 entries): a rounded-square badge with a teal sky and warm sun, two layers of green hills, a perspective road with vermilion shoulders, cream edge lines and double yellow, and a little rider with a white helmet on a red bike, outlined in deep ink green; the 16 / 32 sizes use a bolder simplified variant (thicker markings, larger sun and rider, fewer ridge vertices) so they stay crisp. `<head>` references it with `<link rel="icon" type="image/x-icon" href="./favicon.ico">` and `<link rel="shortcut icon" href="./favicon.ico">`.

---

## 13. Testing Strategy and Acceptance

The game itself does not need Node.js; during development, verification drove a local headless Edge through **Node.js 22+ built-in `WebSocket`** over the DevTools protocol (`Runtime.evaluate`, `Input.dispatchKeyEvent`, `Page.captureScreenshot`, `Page.addScriptToEvaluateOnNewDocument`, `Emulation.setDeviceMetricsOverride`). Test scripts are not committed to the repository.

| Group | Coverage | How it was judged |
| --- | --- | --- |
| Load and offline | `file://` opens without errors, zero external requests, initial menu, `window.__cangling` and sub-interfaces ready | Empty page-exception / console-error collection |
| Navigation and difficulty | Traffic counts per difficulty (oncoming 3 / 5 / 7, same-direction 2 / 3 / 5), lane positions (oncoming −0.705, same-direction 0.555–0.66, orbs [0.45, 0.87]) | Reading `cars / sameCars / boxes` |
| Driving and penalties | Accelerate / brake / nitro; edge −10, off-road −20 (forest), oncoming lane −20 (once per entry, then re-armed), same-direction vehicle −20, oncoming vehicle −30 | Score and `counts` deltas |
| Dangerous sections and stay limits | Immediate `fall_cliff / fall_bridge` on Cliff Walkway / Cloudspine Bridge / Eagle's Beak Climb / Echo Crag; forest off-road warning countdown then `offroad_timeout`; 5 s oncoming `wrongway` and reset on return; results title text | `finishReason`, `#over-kicker`, HUD warning state |
| Crash tumble | After rear-end / head-on: `tumbleT > 0 && tumbleDur ≈ 0.95 / 1.15`; time-series screenshots show the airborne rotation, landing and dust; resets to 0 afterwards | `state` sampling + time-series screenshots |
| Energy orbs | Touching below 60 km/h dissipates (`counts.box = 0`, no score); ≥60 km/h hit scores `100 + round(speed − 60)`; at most 2 per 60 s, minimum gap 25 s, spawn avoidance, own lane only | `orbInfo() / advanceOrbClock()` + live collision sampling |
| Doubled track | `TOTAL_SEGS = 1708`, `TRACK_LEN = 341600`, `ROUTE_KM ≈ 3.95`, segment counts of all six zones doubled; route map stats 3.95 km / 66 s; mini map and poster distances update live; per-zone teleport screenshots normal | Constant reads, route-map DOM, screenshots |
| Visual details | Turn-signal state (press → matching side; resets about 0.42 s after release), brake light, acceleration flames, nitro flames, Cloudspine Bridge first-tower banner (none on the second tower) | State reads + zoomed screenshots |
| Render stability | Rendered position advances evenly every frame under a 120 Hz pseudo clock; lateral curve offsets continuous across segments (7231 samples, 0 reversals); segment visibility never toggles twice | `traceRoad` sample analysis |
| Route planner | `M` open / close, zone highlight, difficulty plan refresh, 「当前位置」 from pause | DOM and `map.state` |
| Share | Poster PNG Blob (about 0.38–0.4 MB, `720×1000`), mocked `navigator.share` receives a payload with `files`, Web Share absent → falls back to copying text, copy-text / copy-link Toasts, `Esc` closes | Mocks + state reads |
| Leaderboard and exit | Empty board / injected records / persistence across reloads, page switching, two-step clear, exit screen (menu / pause / results) text and 「本局」 highlight, `tryClosePage` hint | DOM and `board / exitUI.state` |
| Layout | 1440×900, 1280×720, phone 390×844 (HUD element rectangles non-overlapping, no horizontal overflow) | Screenshots + `getBoundingClientRect` checks |

---

## 14. Known Constraints and Future Directions

### 14.1 Current Constraints

- All graphics and audio are drawn / synthesized live on the main thread every frame; low-end mobile devices or software rasterizers will see lower frame rates (render interpolation keeps slow frames smooth, but the 6-steps-per-frame cap slightly slows game time at extremely low frame rates).
- Pseudo-3D rendering only expresses lateral offset and slope, not true bike pitch; the crash tumble is presented as a full in-plane flip.
- Current position, leaderboard and settings all live in local `localStorage` and do not sync across devices; when a browser blocks `localStorage` under `file://` the game falls back to non-persistent mode.
- Closing the tab can only be attempted via `window.close()`; ordinary tabs are blocked by browsers, so the exit screen offers a manual-close hint.
- System sharing depends on `navigator.share` (support varies between desktop Chrome / Edge / Safari and mobile browsers); without it the game falls back to copying the text.

### 14.2 Future Directions

- Split the single file into development sources mirroring the modules plus a zero-dependency merge script (like the sibling `shooting` project's `src/` + `tools/build.mjs`).
- Add a committable zero-dependency end-to-end test file (`tests/`) covering the items in section 13.
- Add more section types (tunnels, scenic hairpin platforms) and dynamic weather (rain / fog), and let slopes genuinely affect speed.
- Support gamepad input and rumble feedback; add optional Web Audio cues for visually impaired players.
