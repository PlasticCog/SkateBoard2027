# Handoff: a new game built on the 720 Degrees port's engine and physics

Written 2026-11-30 at the end of the 720 Degrees port project, for whoever starts this
project (SkateBoard2027): a new, original game that reuses the port's engine work and the skater
physics. It assumes you have not seen the port's repository (below). File paths in this
document are in that repository. Everything here was checked against its code at commit
01f9081 (release v0.3.0); places that are uncertain say so.

## 1. What the old project is

- A native C++20 / SDL3 port of Atari Games' arcade game **720 Degrees** (1986, Atari System 2
  board, rev 4 ROMs), plus a level editor (`editor720`).
- Repository: https://github.com/PlasticCog/720_Degrees-PC_Port (public). Local copy:
  `C:\Users\Plastik2024\Downloads\720-Degrees-Thrashed`.
- Released through v0.3.0 for Windows x64, Linux x64/ARM64, macOS (Apple Silicon, Intel) and
  Android (APK, touch controls). The player supplies the ROMs (MAME set `720`); the game reads
  graphics, sound and level data from them at run time.
- How it was made: both arcade programs (the T-11 main CPU program and the 6502 sound program)
  were disassembled, first translated mechanically to C++, then **rewritten routine by routine
  in C++ and checked instruction by instruction** against the translation until whole runs were
  byte-identical (RAM, screens, sound). The shipped game contains no translated code, but the
  rewrite follows the original program step for step.
- The port's `docs/programming-tricks.md` (545 lines) explains how the original game works:
  the fake 3D, the physics tables, the rendering tricks, the level compression. Read it first;
  this handoff builds on it.

## 2. The most important fact: there is no reusable "engine" in the game logic

The physics and gameplay live in `port/src/logic` (about 54,000 lines, 317 routines). That code
is **the original Atari program re-expressed in C++**, not an engine:

- Every routine works on an emulated T-11 CPU: registers `T.r[0..7]`, condition codes via
  `fl::` helpers, and a `tick(next_pc, cycles)` call after every original instruction so that
  interrupts land exactly where they did on the arcade board.
- State lives at hard-coded RAM addresses (`peek(0x01B4)`, `poke(0x04F0 + ...)`), and the
  physics tables are read from the Atari ROM through emulated bank windows.
- It is derived from Atari's copyrighted program. It is fine for a fan port that needs the
  original ROMs anyway, but it should **not** be copied into an original game.

So the plan for the new game is: **re-implement the physics cleanly from the specification in
section 4**, in ordinary C++ with named variables and your own data files, and use the old port
as a reference to compare against (section 6). Reuse the platform layer files directly
(section 3).

Also note: the port's repository has **no licence file** for its own code. Before copying
files into this project, decide the licence you want for both projects.

## 3. What can be carried over

### 3.1 Copy as-is (no ROM data, no Atari logic)

| File(s) | What it is |
|---|---|
| `port/src/app/audioout.h` | SDL3 audio stream with a 60 ms cushion and gentle rate steering (±0.5 %) so emulated-rate audio never drifts or underruns |
| `port/src/app/uiscale.h/.cpp` | Dear ImGui font/style scaling 100-250 % with crisp fonts, plus a base factor for phones |
| `port/src/app/docview.h/.cpp` | Small Markdown viewer inside ImGui |
| `port/src/board/controls.h` | `RotaryController`: turns a target angle or rotation into spinner counts (144 per turn) |
| `port/src/board/inputscript.h` | Scripted and random ("monkey") input playback for headless runs |
| `port/src/board/romzip.h/.cpp` | Zip directory reader + inflate (no zlib needed); change the file-name filter |
| `write_png` in `port/src/board/board.cpp` | Minimal PNG writer (stored deflate) for screenshots |
| `port/src/native/coro*.cpp` | Fast coroutines (Win32 fibers, x86-64/ARM64 asm). Only needed if you want script-style coroutines; the new game probably does not |
| `third_party/ymfm`, `soundchips.cpp` POKEY, `tms5220.cpp` | YM2151 FM synth (BSD-3), POKEY and TMS5220 speech cores (ported from MAME, BSD-3). Only useful if you want chip-style sound; you would need your own music driver and data |

### 3.2 Reuse with changes

| File(s) | Change needed |
|---|---|
| `port/src/app/input_config.h/.cpp` | Remappable keys and gamepads (two keys + two pad inputs per action, F4 window, hotplug). Replace the `Action` list with the new game's actions |
| `port/src/app/touch.h/.cpp` | On-screen touch controls: floating stick on the left half, round buttons, pill buttons, safe-area aware layout, hides while a gamepad is used, forwards touches on ImGui windows to ImGui. Rename buttons |
| `port/src/app/romsetup.h/.cpp` | "Choose files" screen using SDL's file dialog (Android document picker included), copies picked files into the app's storage. Reuse the flow for importing user content; drop the ROM CRC table |
| `port/src/app/main.cpp` | Main loop pattern: fixed-step frames with catch-up (max 8) and stall resync, ImGui overlay, Android lifecycle (EEPROM saved from an SDL event watcher, because SDL 3.2 only delivers background events to watchers), back button, fullscreen toggles, quit robustness. Remove the arcade machine |
| `port/src/board/board.cpp` renderer | If you like the "fantasy console" look: 512x384 screen, 8x8 tile playfield 128x64 wrapping, 16x16 sprite columns from a linked list, 4-bit pens, 16-colour palettes with intensity, a text layer. Replace `RomSet`/`GfxSet` loading with your own art |
| `port/src/editor/editor.cpp` | ImGui editor scaffolding: docked panels, map view with zoom, tools (select, paint, stamp, objects), undo/redo, library tabs with previews, play-test launch (F5). The data model is 720's and must be replaced |
| `port/CMakeLists.txt` | SDL3 3.2.28: Windows downloads the devel package, Linux/macOS build it statically with FetchContent, Android builds it shared. MinGW static linking. Strip the translation machinery |
| `port/android/` | Gradle project (SDL's Java glue, NDK 27.2, minSdk 24, arm64 + x86_64, signing from `~/.gradle/gradle.properties`, licence notices generated into the APK). Change the application ID `com.plasticcog.degrees720`, the name and the icons, and make a **new signing key** for the new game |
| `.github/workflows/ci.yml`, `release.yml` | CI on 5 desktop platforms + Android; tag-triggered release builds that upload zips to a draft release |
| `tools/package.py`, `tools/make_icon.py` | Release zips with licence notices; icon drawn in code (original art) |

### 3.3 Not reusable

`port/src/logic`, `port/src/sound` (the rewritten Atari programs), `port/src/native` runtimes
(`t11rt`, `s65rt`, dispatch), `port/src/ref` (CPU interpreters), `port/src/game` (generated from
ROMs, never committed), `port/src/level` decoders (720's ROM formats; the data model and the RLE
and prefab ideas are worth reading), `debugui.cpp`/`extras.cpp` (hard-coded RAM addresses; the
ImGui patterns are fine), and the verification tools (`difftest_all.py`, `compare_runs.py`,
`verify720`, translators).

## 4. The physics, as a specification

Numbers are the original game's. All values are integers; one frame is 1/60.096 s.
Equipment levels 0-3 (board, helmet, pads, shoes) select values from small tables.
"Every 16th frame" means the original applied some things only then, which is part of the feel.

### 4.1 World and units

- **No 3D math.** Positions are x (screen right), y (screen up) and z (height). The screen
  position is `screen_x = x - scroll_x`, `screen_y = y + scroll_y + z` (y counts upward).
  Height adds 1:1 to screen y. The isometric look is entirely in the art and in the direction
  table below.
- **Units:** 64 units = 1 pixel. One height level = 512 units = 8 px = one tile row.
- **Directions:** 16, with 0 = right, 4 = up, counting counter-clockwise; +8 = opposite.
  Movement vectors lie on a 2:1 ellipse (so the diagonal is the classic 2:1 pixel slope):

  | dir | x | y |
  |---|---|---|
  | 0 | 20724 | 0 |
  | 1 | 18752 | 4412 |
  | 2 | 14654 | 7327 |
  | 3 | 7088 (mirrors: 7292) | 9737 (mirrors: 9700) |
  | 4 | 0 | 10362 |

  The other directions mirror these. Direction 3 differs slightly from its mirrors; it looks
  like a typo in the original table, so use the mirror values in a new game.
- **Velocity from speed:** `vx = speed * dir_x / 65536`, `vy = speed * dir_y / 65536`.
  Speed is signed (negative = rolling backwards, "fakie"). Example: speed 900 heading right
  gives 284 units per frame, about 4.4 px per frame.
- **Original quirks you may or may not want:** position fractions never carry into the
  position, so everything moves in whole units; on flat ground vx/vy are rounded to multiples
  of 16. A clean engine can use proper fixed point and still feel the same.

### 4.2 Controller

- The arcade stick spins freely: 144 counts per turn (2.5° per count), angle 0-143, 36 = up,
  self-calibrated by a centre sensor. A 72-entry table maps the angle to the 16 directions with
  unequal sectors: left/right 25°, diagonals 20°, up/down 15°.
- The port maps keys, sticks and touch to a *target angle*; `RotaryController` turns the
  stick toward it. A new game can skip the counts and use the target angle directly, but keep
  the "turn rate per frame" input, because spins (4.5) depend on how fast the stick turns.
- Two buttons: **Kick** (push off) and **Jump**.

### 4.3 State and per-frame order

- Ground/air state: 0 = airborne, 1 = rolling, 2 = skidding. Two headings: **board facing**
  (follows the stick at once) and **rolling direction** (turns toward the facing over time).
- The skater in the air is two objects: a **ground point** (shadow, object 0) that follows the
  terrain, and the **body** (object 1) that flies. Speed class = min(15, |speed| / 128).
- Order each frame: read input → probe terrain (3 tiles along the heading, starting at the
  feet as drawn on screen) → edge handling → wall check → launch/landing check → record the
  rescue trail → skater physics (below) → move objects (position += velocity).

### 4.4 On the ground

**Kicking (push).** Every press *and* every release of Kick adds to a boost value:
`kick[shoes] + slow_bonus[speed class]`, with kick = 400/450/500/550 and slow bonus
120, 112, 104, 96, 88, 88, 48, 24, then 0. Every 16th frame:
- the boost halves (floor 384);
- target = clamp(max(min(speed, top), boost), at most top + 128), with top[shoes] =
  900/960/1030/1100;
- the push value moves halfway to the target; if already there, +6 while Kick is held and
  push ≤ top, otherwise −24.

A push starts only when allowed (not jumping, not sliding, slope type < 4). It begins with a
short wind-up; if the skater was stopped or rolling backwards, speed becomes **384**. While
pushing, `speed += clamp(push − speed, 0, 80)` per frame.

**Slope gravity.** Each frame `speed += slope_gravity[surface][direction]`. Worst case per slope
type 1-6, uphill/downhill: −5/+6, −14/+16, −21/+23, −28/+31, −33/+37, −34/+38. Flat = 0.
(Downhill gains about 10 % more than uphill loses.)

**Friction and caps.**
- Every 16th frame speed loses friction[board] = 10/8/7/5 toward zero.
- Above a speed limit that depends on slope and board (flat: 940/959/1019/1058, steepest:
  about 1376-1548), downhill gravity is cancelled by drag instead of adding speed.
- Below 128 on flat ground, speed snaps to 0; on a slope, speed that crosses zero stops at 0.

**Turning and carving.** Let d = angle between facing and rolling direction (0-8 notches).
- d > 4 (more than 90°): speed is negated and the rolling direction flipped: instant fakie.
- If the stick turns ≥ 8 counts in one frame, nothing else happens that frame.
- If the (facing, rolling) pair is marked in a 16×16 skid bitmap (turns of about 67-112°),
  the skater **skids**: ±16 speed per frame toward zero until |speed| < 128 or the board is
  aligned again. Skids longer than 30 frames score 100·(n+1), n = (frames − 30) / 8.
- Otherwise a counter grows by turn_rate[speed class] = 128, 104, 88, 72, 64, 56, 48, 40, 36,
  then 32; each overflow past 127 turns the rolling direction one notch toward the board.
  So slow skaters turn at once and fast ones carve wide arcs.
- After a wall bounce, a slide state keeps |speed| ≥ 352 for a few frames and limits the
  facing to one notch per frame.

**Height.** On a slope, `vz = speed * dz / 65536`, where (dx, dy, dz) is the surface's
direction vector (length 16384 along the fall line, so speed is preserved when the surface
tilts). On flat tiles the height eases toward the tile's level by at most 96 per frame. Height
is integrated, never looked up.

### 4.5 In the air

**Ramp launch.** When the tile under the skater changes, compute the change of slope
Δ = current dz − new surface's dz (sign follows speed). If `(Δ >> 8) * (speed / 4) − 0x1200 > 0`,
the skater launches. (A 24° ramp onto flat launches above a speed of about 708.)

**Jump button.** Only when rolling on slope types 0-2. A crouch first parks the speed (its
animation steps every 2 frames when |speed| ≥ 448, every 8 frames when slower), then the speed
comes back and the skater takes off with `vz = jump[shoes]` = 170/208/220/242.

**Take-off.** Horizontal speed is multiplied by a cos-like factor for the surface; the ground
point gets the surface's vz. Then each frame `vz -= 12` (gravity), terminal −512. A flat jump
with basic shoes lasts about 28 frames and rises about 1120 units (just over two levels).

**Spins (the "720").** While not spinning, the board facing follows the stick. If the stick
turns faster than spin_threshold[helmet] in one frame (12/13/16/19 half-counts, that is
6-9.5 counts or 15-24° per frame), an automatic spin starts at that rate and continues until
the skater's total rotation catches up with how far the stick actually turned (momentum).
With starting equipment a flat jump allows about 425° of spin; 720° needs a ramp or better gear.

**Landing.** The body lands when it is falling relative to the ground point and within 64 units
of it. Judgement:
- still spinning → crash;
- board within about 45° of the travel direction, forwards or backwards → clean landing;
- sideways with speed ≥ 895/1015/1135/1255 and falling faster than −192/−250/−307/−365
  (by helmet) → crash;
- otherwise → skid.

### 4.6 Terrain and collision

- **The collision map is the art.** Every tile graphic has a terrain byte:
  bits 0-2 type (0 flat, 1-6 slopes of 8.4/24.1/36.7/53.3/72.3/81.6°, 7 wall);
  for flat tiles bits 3-6 = height level (levels: −1536, −1024, −512, 0, 512, … 5120, 6144,
  7680); for slopes bits 3-6 pick the facing; for walls one of 8 wall facings.
  Draw a ramp tile and you get a ramp. A second per-tile byte gives an **event**
  (water, bushes, park entrance, …) or a replacement terrain.
- **Probe:** the physics reads the three tiles drawn under, behind and ahead of the feet *as
  they appear on screen* (height added to screen y), so what you see is what you hit.
- **Walls:** a table (8 wall facings × 16 directions) gives no hit, straight back, or a
  mirrored direction (glancing hits pushed one extra step away). Whether you bounce or step up
  is decided by counting tile rows up the wall (+512 per row): too tall → bounce at speed 352
  with a short slide state; otherwise you end up on top. The same wall is ignored briefly after
  a hit.
- **Hazards:** on water or bushes the skater lies down 30 frames, then flies back to a safe
  spot from an 8-entry breadcrumb trail (recorded only on safe tiles, using the entry two back).
  In the air above a hazard nothing happens except a counter (used for bonus scoring).

### 4.7 Crashes and getting up

- Get-up time by pads: 120/80/50/40 frames; it runs twice as fast while the push value is high
  (hammering Kick helps).
- While down, speed falls by 20 per frame on flat ground; on a slope the skater turns to face
  downhill.

### 4.8 Equipment tables (all by level 0-3)

| Slot | Affects | Values |
|---|---|---|
| Board | friction every 16th frame | 10 / 8 / 7 / 5 |
| Shoes | kick power | 400 / 450 / 500 / 550 |
| Shoes | top speed | 900 / 960 / 1030 / 1100 |
| Shoes | jump | 170 / 208 / 220 / 242 |
| Helmet | spin threshold (half-counts) | 12 / 13 / 16 / 19 |
| Helmet | sideways-landing crash speed / fall speed | 895/1015/1135/1255, −192/−250/−307/−365 |
| Pads | get-up time (frames) | 120 / 80 / 50 / 40 |

The surface tables (direction vectors per surface, slope gravity, take-off factors, speed
limits, skid bitmap, wall table) are larger; their meaning is described above and in
`docs/programming-tricks.md`. For a new game, design your own surfaces and tune by feel,
using the numbers here as the starting point.

### 4.9 Not fully understood

- The automatic turn sequence on steep slopes (type ≥ 5) and going backwards up them.
- The table 0x7CA4 = 320/330/360/400 (by equipment); purpose unknown.
- Which park event (jump, ramp, slalom, downhill) each park number is.
- The shop's price index counter.

## 5. Gameplay systems worth borrowing as ideas

- **Skate or Die:** a countdown (127 steps of 9-16 frames each, about 20-34 s depending on
  difficulty); at zero a swarm of bees chases you, speeds up in tiers about every 250 frames and
  re-aims at your velocity every frame, so you cannot outrun it. Contact ends the game.
- **Parks:** four event types, each judged against three medal thresholds, paying cash and
  turning remaining time into score; difficulty rises with medals. Park tickets are earned at
  score thresholds (up to 4).
- **Shop:** cash buys one level of one equipment slot at a time; each slot changes physics
  tables (4.8), so upgrades are felt, not just numbers.
- **Trick scoring wears out:** each trick has a counter, and repeating it scores less. Score
  comes from air time, height, quarter turns and level, mapped to 100-1000 points.
- **Breadcrumb rescue** (4.6) instead of death for small mistakes.
- **One world, many tricks:** an endless town on a small wrapping playfield, the camera following
  the isometric diagonals, depth sorting by the sprite list. See `docs/programming-tricks.md`
  sections "World", "Graphics" and "Levels".

## 6. Using the old port as a physics reference

The old repository can produce exact trajectories of the original physics for any input, which
makes it a test oracle for the new engine (on your own machine only, since it needs the ROMs):

1. Build it (MSYS2 UCRT64 on Windows):
   `export PATH=/c/msys64/ucrt64/bin:$PATH; cmake -S port -B port/build -G Ninja; cmake --build port/build`.
2. Write an input script: one event per line, `FRAME WHAT VALUE`, with WHAT = `coin1`, `b1`
   (Kick), `b2` (Jump), `aim` (target angle for the simulated spinner in degrees, 0 = up,
   90 = right, or `none`), `spin` (counts to turn gradually), `png NAME` (screenshot). A game has
   to be started first, for example:

   ```
   100 coin1 1
   106 coin1 0
   200 b1 1
   210 b1 0
   ```

   (Kick starts a one-player game.) The experience-level screen follows, where the skater
   already rolls, then the town (play starts around frame 1100). Use `png` screenshots to find
   the frame where play starts and script the test moves from there.

   The game only learns where "up" is when the spinner passes its centre sensor while turning
   slowly, so `aim` alone may leave the directions shifted. For exact directions, set the
   game's stick angle every frame instead: `--poke F:01C6:0024` for each frame F of the move
   (0x01C6 = angle 0-143, 36 = up, 0 = right; the facing 0x01F8 then becomes 4 = up).
3. Run headless from the repository root (it reads the ROMs from `Game/`):
   `port/build/render720native --frames N --script FILE --ram-dump OUT.bin`
   (plus `--poke FRAME:ADDR:VALUE` to set RAM, e.g. equipment). Each frame of the dump is the
   main RAM (0x1000 bytes), the sprite RAM (0x400 words) and the two scroll words.
4. Read the skater from the dump: object 0 (ground point) x 0x06F0, y 0x0730, z 0x06B0;
   velocities vx 0x04F0, vy 0x0570, vz 0x05B0 (object 1 = body at +2); speed 0x01B4 (signed);
   state 0x01EA; board facing 0x01F8; rolling direction 0x031D; terrain 0x0327; equipment
   0x025C-0x025F. The RAM map is at the top of `port/src/app/debugui.cpp`.
5. Feed the same inputs to the new engine and compare speed, heights and air times frame by
   frame on flat ground, slopes and ramps.

The interactive game also has a debug menu (Tab): Skater and Physics tabs show these values
live, and the Physics tab changes gravity.

## 7. How the work was done, and lessons for the new project

- **Determinism first.** Fixed-step simulation, recorded inputs and headless runs made it
  possible to compare whole runs byte for byte. Design the new engine the same way: same inputs
  → same frames. It gives replays, regression tests and attract-mode demos for free.
- **A headless runner** (`render720`'s pattern: run N frames, write PNGs every K frames, logs of
  sprites/sound/RAM, pokes, random "monkey" input) found most bugs. Build one early.
- **A live debug menu** (Dear ImGui) with overlays, tuning sliders and cheats paid off
  constantly. Keep tuning values in a data file the menu can save.
- **Cross-platform from the start:** CMake + SDL3 3.2.28, CI on Windows/Linux/macOS/Android,
  tag-triggered release builds. Release steps used: create a draft release, push the tag (CI
  uploads Linux/macOS zips), build the Windows zip and the signed APK locally, check them,
  upload, publish.
- **Android:** SDL 3.2's Java activity loads `libSDL3.so` and `libmain.so`; lifecycle events
  reach only event watchers; trap the back button; save state when going to the background;
  test headless in the emulator (`emulator -avd <name> -no-window -gpu swiftshader_indirect`,
  `adb shell input motionevent DOWN/MOVE/UP x y` for held touches). Keep the signing key
  backed up: updates must use the same key.
- **Testing on this Windows machine:** back up the game's settings folder around test runs (the
  old game writes `%APPDATA%\Atari\720Degrees`); in Git Bash set `MSYS_NO_PATHCONV=1` for adb
  paths; posted mouse messages do not click ImGui buttons (SDL reports the release at the real
  cursor position), so use a real click guarded by a foreground-window check, and never search
  for dialogs system-wide; heredocs mangle `\n` in C string literals, so edit code with the
  file tools.

## 8. Rights and naming

Not legal advice, but the practical rules the old project followed and the new one should
tighten:
- Ship nothing from the Atari ROMs: no graphics, sounds, levels or tables, and not the
  rewritten program code (`port/src/logic`, `port/src/sound`).
- Game mechanics and numbers are ideas; write your own code for them and retune them, and make
  all art, sound and levels new.
- Do not use the name "720 Degrees" or Atari's marks for the new game.
- Third-party licences to carry along: SDL3 (zlib), Dear ImGui (MIT), ymfm and the MAME-derived
  chip cores (BSD-3-Clause) if used.

## 9. Suggested first steps for the new project

1. New repository with the platform layer from 3.1/3.2: window, fixed-step loop, input
   remapping, touch, audio output, ImGui debug menu, CMake, CI.
2. A tile world: isometric-looking tiles with a terrain byte and an event byte per tile, a
   map format of your own, a camera that follows the diagonals, sprites sorted by depth.
3. The skater physics from section 4 in plain C++ (one `Skater` struct, named fields, tables
   in a data file), with debug overlays for speed, state and terrain.
4. A conformance test against the old port (section 6) for a handful of scripted runs: flat
   kicking, slopes up and down, a ramp launch, a jump with a spin, a sideways crash.
5. A level editor for the new map format (reuse the old editor's UI ideas).
6. New art, sound, levels and a name; then the gameplay systems of section 5 in your own form.

## 10. Where to look in the old repository

| Topic | Path |
|---|---|
| How the original works | `docs/programming-tricks.md` |
| Build, controls, tools overview | `README.md` |
| RAM map, live values | `port/src/app/debugui.cpp` (top of file) |
| Skater physics (original structure) | `port/src/logic/routines_banka.cpp` (`skater_physics` A5:4A2A; note its inline comments swap "ground" and "air"), `routines_flow.cpp` (probe, walls, launch, take-off, landing, crash), `routines_fhigh.cpp` (jump button, push) |
| Video model | `port/src/board/board.h/.cpp` |
| Level formats, mods | `port/src/level/leveldata.h/.cpp`, `sprites.h`, `pieces.h` |
| Editor | `port/src/editor/editor.cpp` |
| Android | `port/android/README.md` |
| Release scripts | `tools/package.py`, `.github/workflows/` |
