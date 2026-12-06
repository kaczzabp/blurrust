# UI inventory

**SOURCED (official PC manual, S09).** The manual identifies the race HUD components and default PC controls. The Barcelona comparisons below measure the implemented race HUD. Menu transitions, other aspect ratios and many active HUD states still require individual captures.

## Barcelona race HUD comparison

**VERIFIED (original and remake at native 1920 x 1080).** The parked Focus, three pre-Shock tray states and the 52 mph Shock shot each use a full-frame tolerance of 5/255 mean absolute RGB error, including the HUD. Other UI screens and timings retain their individual comparison gates. [Rendered frames and measurements](PHASE2_VIEWER.md#phase-3-barcelona-renderer-gate).

## Per-screen record template

- ID / purpose / entry / exits
- Evidence and capture filenames
- Elements: x, y, width, height at 1280x720 and 1920x1080; anchor/safe-area behavior at 4:3 and 21:9
- Typography: install font asset, size, weight, color, outline, shadow
- Motion: duration in frames/ms, easing, delay, focus pulse, transition order
- States: default, focused, pressed, disabled, loading, error
- Audio cue and trigger frame
- Keyboard, mouse, XInput mapping and focus traversal
- Diff mask and acceptance tolerance (initially **UNKNOWN**)

## Screen flow skeleton

`boot/legal -> intro/attract -> profile/storage -> main`

From `main`: `single player -> career/group -> event -> car/loadout -> loading -> race HUD -> pause/results`; `multiplayer -> playlist/custom/lobby -> car/mods -> loading -> race/results`; `friend challenges`; `stickers/extras`; `options`; `credits`.

This graph is **HYPOTHESIS** assembled from manuals/screenshots and exists to drive capture coverage. Captures must correct it before UI code.

## Inventory

| ID | Screen/state | Source-backed existence | Capture status |
| --- | --- | --- | --- |
| boot.publisher | Activision splash | **VERIFIED (install):** `UI/movies/atvi.bik` | missing |
| boot.developer | Bizarre splash | **VERIFIED (install):** `UI/movies/BizarreSplash.bik` | missing |
| boot.legal-profile | legal, profile, storage, autosave prompts | **UNKNOWN** details | missing |
| boot.attract | attract/intro loop | **VERIFIED (install):** `BlurAttract.bik` | missing |
| main.root | root navigation and focus variants | **SOURCED [S13]** Windows screenshot | missing |
| sp.root | single-player destinations | **SOURCED [S09]** | missing |
| career.map | nine-group map, locks/completion | **SOURCED [S09][S10]** | missing |
| career.event-grid | seven events and boss demands | **SOURCED [S10][S14]** | missing |
| career.event-detail | race/checkpoint/destruction/one-on-one setup | **SOURCED [S10]** | missing |
| garage.showroom | car select/details/upgrades | **SOURCED [S09]** multiplayer showroom named | missing |
| garage.mods | three-slot mod/loadout selection | **SOURCED [S09]** | missing |
| mp.mod-shop | Mod Shop screen, available/locked mods, selection and return flow | **SOURCED [S09]** existence; detailed behavior **UNKNOWN** | missing |
| race.loading | event loading/tutorial hints | **UNKNOWN** variants | missing |
| hud.race | rear-view mirror, position, health, minimap, lap, fans/combo, scoring, warning, three power-up slots, sticker, lights, next target | **SOURCED [S09]**. **VERIFIED (original Barcelona race capture)** for the upper-left position, upper-center health, upper-right radar and lap, and lower-center inventory. **VERIFIED (paired 1920 × 1080 parked Focus captures)** for side-panel placement, installed heavy labels and outline numerals, placing lights, next target, idle fan badge and radar route artwork. The remake draws these alongside the rear camera, segmented health and inventory. Fan awards, combo animations and other moving-state transitions remain **UNKNOWN**. | `reference/captures/barcelona-followup-hud-1795896019450.jpg` |
| hud.special | countdown, Fan Demand/Run, wrong way, wreck, boss, checkpoint/destruction | partly **SOURCED [S09]**, details **UNKNOWN** | missing |
| pause.root | pause navigation and confirmation | **UNKNOWN** details | missing |
| results.event | placement, lights, fans, unlocks | **VERIFIED** for the Barcelona Speedway losing result. The page shows three columns for the primary goal, Fan Target and Fan Run, with the event outcome below and Next at bottom left. Other outcomes remain **UNKNOWN**. | private Barcelona Speedway results capture, 2026-11-28 |
| results.boss | boss defeat/reward | **SOURCED [S09]** | missing |
| mp.root | online/local/split-screen destinations | **SOURCED [S09][S12]** | missing |
| mp.playlists | Power-up Racing, Hardcore, Motor Mash, World Tour, Team Racing | **SOURCED [S12]** and secondary manual mirror | missing |
| mp.custom | rules, track/car/power-up/lap choices | **SOURCED [S12]** overview | missing |
| mp.lobby | players, teams, ready, matchmaking/search/errors | **UNKNOWN** details | missing |
| mp.progression | rank, challenges, upgrades, Mod Shop, Legend | **SOURCED [S09]** | missing |
| options.controls | keyboard/controller mapping | **SOURCED [S09]** defaults | missing |
| options.video | resolution/display/graphics | **UNKNOWN** complete list | missing |
| options.audio | mix settings | **UNKNOWN** complete list | missing |
| social.friend-challenge | create/receive/rechallenge | **SOURCED [S09]** | missing |
| extras.stickers | sticker tracker/gallery | **SOURCED [S09]** | missing |
| dialogs.all | confirmation, loading, controller, save, network, share, errors | **UNKNOWN** complete set | missing |

## Verified default PC controls

**SOURCED [S09]:** menu arrows navigate, Space confirms, Escape backs out; race bindings include Q accelerate, A brake/reverse, arrows for steering/handbrake/power-up toggle, Ctrl/Shift power-up actions, P pause, V camera, Delete minimap zoom, and Tab look-back. Exact remapping behavior and displayed glyphs remain **UNKNOWN**.



### Barcelona Speedway lap display

**VERIFIED (original HUD capture and installed event).** A later observation of the running Barcelona game showed position 20/20, lap 1/3, 0 mph and zero fans. The earlier failed-event results page was no longer visible. The transition between the two observations remains **UNKNOWN**. The capture is private. The installed Barcelona race preview now includes the current lap and target in its diagnostic window title and in headless driving output. Its viewer regression checks the opening lap and the three-lap completion message. Original HUD rendering remains open.

### Parked Barcelona comparison target

For the registered 1920 × 1080 Focus RS chase view, use an unmasked, full-frame mean absolute sRGB error of at most 5/255 (0.0196078431). Record the car, road and side-panel crops separately so the full-frame mean cannot conceal a conspicuous local regression. This tolerance applies to this stationary comparison. Moving shots and other courses need their own aligned reference.

### Moving Barcelona comparison target

For the aligned 1920 x 1080 Barcelona Oval chase frame at 52 mph during Shock, apply the 5/255 mean absolute sRGB error limit independently to the full frame, the Beetle rear and the right-hand asphalt. The Beetle mask covers x=1080 through 1189 and y=533 through 639. The asphalt mask covers x=1300 through 1909 and y=620 through 929. Both use image coordinates from the upper left and include all pixels in the rectangle. [Replay conditions and measured errors](PHASE2_VIEWER.md#barcelona-rear-lighting-and-temporal-verification).
