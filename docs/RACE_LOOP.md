# Race-loop implementation status

**Current playable build.** Launcher option 1 selects the green Focus RS at Barcelona Speedway. Option 5 lists all 63 career events, including the 13 Destruction entries. [Driving controls](DRIVING_CONTROLS.txt) and [current handling and renderer checks](SESSION_REPORT_2026-12-06.md).

## Playable race rendering

**VERIFIED (remake captures with the local PC installation).** Barcelona Speedway and Brighton Destruction now draw nearby named and streamed scenery in the driving view. Source world geometry, UVs and base-color textures supply the track and buildings. The renderer tests foliage alpha and depth against the car. The collision mesh continues to supply surface queries. The local comparison files are `research/private/barca-race-view-revised.png` and `research/private/brighton-race-view-revised.png`.

**HYPOTHESIS (camera framing).** The preview follow distance, pitch and height were chosen from the relative car size and vertical position in the original Barcelona HUD capture. A matched shot of the same vehicle and route position can falsify this framing. The 150-unit region and 512-pixel texture budget are preview settings. **UNKNOWN** how closely those settings, car materials, sky, lighting, post-processing and effects match the original. These were the early preview settings. The five agreed Barcelona captures subsequently passed the [Phase 3 renderer gate](PHASE2_VIEWER.md#phase-3-barcelona-renderer-gate).

## Progress core contract

`blur_sim::step(State, Input) -> State` contains a deterministic, data-driven progress tracker. A caller supplies validated `RaceRules` containing a lap count and the ordered checkpoint IDs for one lap. The caller can send one explicit `RaceEvent` per step (`Start`, the next `Checkpoint`, or `LapLine`). The tracker ignores events that arrive in the wrong phase or out of order, completes a lap only after the configured checkpoint sequence, and enters `Finished` after the configured lap count.

`State::with_course` also accepts explicit planar `CourseGates` whose checkpoint IDs must match the rules in order. A gate is a directed finite segment. `Input.motion` supplies the previous and current vehicle positions for one caller step; `step` detects a forward crossing only for the next expected gate, inside that gate's width. Explicit events take precedence when supplied. The gate geometry is a project-side detector contract, not an observation of Blur's checkpoint shape or coordinate basis. It does not infer gates from installed levels.

`blur_sim::surface::SurfaceMesh` is a generic indexed triangle query. It validates finite source positions and index bounds, builds an XZ spatial tree, and returns the highest triangle hit at or below a supplied Y position. Synthetic tests cover layered and sloped surfaces, off-mesh misses, invalid inputs, and traversal across multiple tree leaves. It does not classify triangles as road/collision or implement a vehicle response. The diagnostic `blur-app --surface-probe <route|stream> <id> <x> <from-y> <z>` or `--surface-probe buffer <id> <x> <from-y> <z> <radius>` runs this query against source candidates; a hit is a candidate geometric intersection only.

This is a project runtime contract tested with synthetic inputs. It is **not** claimed to match Blur's race rules, event timing, checkpoint semantics, or start procedure. It contains no guessed default lap count, map data, physical timestep, handling parameters, collision, or event detector. No local map currently has `RaceRules`, a verified start, or a verified checkpoint sequence, so this change does not make any map playable.

**VERIFIED (installed AID record-flag census, 2026-11-01):** all 33 decoded AID files have a bounded one-name record with raw flag bit `0x02`; 32 also have records with bits `0x08` and `0x10`, while only the Haruna AID has a record with bit `0x04`. The multiplayer figure-of-eight AID has the `0x02` record but neither intermediate bit. This is a file-structure observation, consistent with the fan format description [S46], not proof that these records are runtime start/checkpoint/finish gates or that their coordinates use the `CourseGates` basis. It does not change the requirement for per-configuration original-game verification before creating `RaceRules`.

**VERIFIED (AID list-index order, 2026-11-01):** In all 32 files with `0x02`, `0x08`, and `0x10` records, each marked record is referenced by the terminal table. Taking the first list index for each name and measuring cyclic distance from the `0x02` index, the `0x08` index precedes the `0x10` index in all 32. This supports an ordered candidate route-marker interpretation, but list index order has not been tied to original-game checkpoint events; no project `RaceRules` are inferred from it.

**VERIFIED (raw main-candidate closure, 2026-11-01):** 32 of 33 installed AIDs have a one-name record with raw bit `0x01`, and in all 32 the first and last stored X/Z floats match bit for bit. Haruna lacks a bit-`0x01` record and has a separate `Main` record with flags zero. This structural loop/sprint distinction agrees with [S46]'s description, but no lap count, starting pose, or collision course follows from it.

## Verification

Synthetic unit tests cover invalid rules and gates, crossing direction and span, grid gating, out-of-order events, ordered checkpoint/lap progression, checkpoint-free rule input, finishing, and deterministic replay. Per-map gate coordinates must be added only after course/collision and original-game evidence establish their meanings. Race completion against an original Blur playthrough remains **UNKNOWN**.

## Remaining work for playable maps

**VERIFIED (start-query group-mask predicate, read-only query construction/consumer tracing and installed-file census, 2026-11-16):** The ordinary start-placement mesh query tests the helper group's first word against mask value 2 and skips groups whose intersection is zero. The bounded parser and combined asset geometry now retain that word per triangle as `group_masks`; helper-boundary fixtures verify pairing. Across 23 Main records, 822,231 of 911,273 face rows have this bit. The independent private reader reproduces the count. This is one predicate within a larger object/filter chain, not proof that all matching faces are road or that excluded faces never collide. The routine constructs a finite vertical segment from stored position plus 2 units in Y to stored position; it is not an unbounded downward search. Full live eligibility, filter labels, optional override conditions and contact parity remain UNKNOWN.

**VERIFIED (type-0 leaf query quantization reconstruction, source-led parser work and installed-file census, 2026-11-17):** The type-0 `Main` record now exposes the loader's leaf query representation: decoded node bounds, face ranges, vertex runs and the run vertices after truncating leaf-local quantization. All 23 installed records cover their 1,276,413 stored vertices exactly once with no overlapping run; the maximum per-component source-versus-query change is 0.17053223 source units, matching the independent private reconstruction. This removes the prior source-float-versus-query-geometry approximation for these records. Object/filter eligibility, contact response and road identity remain UNKNOWN; no spawn, ground-snap or collision rule was added, and the playable gate stays **0/18**.

**VERIFIED (retained vehicle-start matrix initialization, read-only executable registration/vtable/decompilation/disassembly, 2026-11-16):** The registered Vehicle actor initializer calls its creation object's matrix getter, copies all 12 words into the retained start transform, then copies them into the current transform. The restart-to-start mode described below reads this same retained transform. The creation object's matrix getter preserves its supplied matrix. This closes the initialization/reset data flow. Later numbered-start collection and placement are traced below; player assignment and placement query/filter semantics remain unknown.

**VERIFIED (ordinary start mesh query, 2026-11-28).** For a vertical downward start probe the packed face normal must face up and the helper mask must intersect 2. Synthetic horizontal faces demonstrate strict segment endpoints and triangle edges, including the shared diagonal. The probe computes the intersection from the reconstructed vertices. Across 5,915 installed positions and controls it reproduced all hit decisions and float32 heights from isolated Main mesh traversal. Scene registration and other object types remain **UNKNOWN**. [Method and command](SESSION_REPORT_2026-11-28-starts.md).

**VERIFIED (numbered start lookup and optional override, isolated original instructions, 2026-11-28).** On the ordinary StartPosition path, record initialization sets the auxiliary word to zero. The placement caller requests zero. Lookup sign-extends the stored low byte and compares it with the entire requested number, then compares the entire auxiliary word. The first matching entry supplies its matrix and cached position. Both an empty list and a nonempty miss produce an identity basis, zero translation and cache, zero auxiliary word, and number -1. A matching negative number still supplies its own transform. The catalog's optional `--lookup EVENT_RECORD_ID REQUESTED_NUMBER` probes the serialized order before contact adjustment.

**VERIFIED (showroom setup writer and placement branch).** Successful ShowRoom lookup sets a race-state byte. When that byte is nonzero and the shared transform source exists, placement replaces the selected transform. It copies XYZ and builds the basis from a heading in degrees. In stored axis order a +90-degree heading maps the first axis to +Z and the third to -X. The branch also works after a lookup miss. Other writers, live conditions by game mode and the final grid assignment remain **UNKNOWN**.

**VERIFIED (numbered start collection and placement, read-only executable decompilation and instruction counterchecks, 2026-11-16):** The actor-message handler recognizes StartPosition actors, reads their StartNumber through the creation payload, stores its low byte, and appends the actor's matrix and cached position to a runtime start array. A lookup matches that number and an additional runtime word whose meaning remains UNKNOWN. A placement routine first runs scene queries over starts and, on a hit, replaces both cached position and matrix translation. It then looks up each active vehicle's requested number, copies the selected matrix into the vehicle's current and retained start transforms, and constructs a targeted placement message containing the same matrix. An optional branch replaces the selected transform from another runtime source. A setup writer copies the first word of its input record into the requested-number field; one caller supplies its entry-loop ordinal, while another supplies its vehicle-index argument. Complete mode-specific assignment, query/filter semantics and optional override conditions remain UNKNOWN. No guessed assignment or ground-snap rule is implemented.

**VERIFIED (restart-to-start message path, read-only executable/script-table and dispatch tracing, 2026-11-16):** The registered RestartCarsToStartPositions script callback broadcasts a reset message with an all-vehicles target value. The vehicle handler accepts its own target or that broadcast value, then either defers the reset under a runtime flag or calls the transform-reset helper in stored-start mode. That mode reads a retained 12-word vehicle transform and resets physics state through the vehicle's runtime interfaces. Initialization and later start placement both populate that retained transform; complete race-state reset and player-to-number assignment remain UNKNOWN.

**VERIFIED (event-linked start data, 2026-11-15):** Serialized event ActorLists now resolve to typed StartPosition matrices and StartNumber values. The runtime StartPosition actor copies the stored WorldMatrix unchanged. All 40 sampled starts across T1E0 and T7E0 have lower source-draw surface hits in their stored basis, but render geometry is not verified collision. Player/grid assignment, heading, clearance, countdown and full start behavior remain unknown. See [MAP_COVERAGE.md](MAP_COVERAGE.md).

1. Decode and validate a complete drivable surface and collision representation per level set. The generic triangle query is implemented, but source triangles are not yet classified as collision.
2. Establish start/grid poses, direction, checkpoint order, lap-line/finish, and respawn behavior for each configuration; handle multiplayer variants individually.
3. Reconstruct deterministic vehicle handling from original-game state traces, keeping the observed timestep **UNKNOWN** until verified.
4. Connect input, physics, the generic gate detector, race progress, camera, and UI through the shared simulation step.
5. Complete a race on every installed race configuration and retain evidence for the coverage gate.

## Configured vehicle motion

`State::with_vehicle` can now attach a generic planar vehicle to the same `blur_sim::step(State, Input) -> State` funnel. The caller must supply every kinematic parameter: seconds per step, acceleration, braking, drag, maximum speed, and turn rate, plus an initial pose and speed. `Input.controls` carries bounded throttle, brake, and steering values. A running step advances the vehicle, uses that exact movement for the existing directed gate detector, and then updates checkpoint/lap state. External `Input.motion` remains available for callers without active vehicle controls; an explicit race event still takes precedence. Grid and finished states do not move the vehicle. Nonfinite, negative, or out-of-range configuration/state/controls are rejected or ignored, and a numerically overflowing step leaves the vehicle stationary.

**VERIFIED (synthetic deterministic tests, 2026-10-30):** fixed caller-provided values produce repeatable vehicle positions and race state, including checkpoint and lap-line crossing, acceleration, braking, speed cap, phase gating, invalid input, and replay. **UNKNOWN:** original Blur timestep, acceleration, steering, tire response, collisions, drift, power-ups, and per-vehicle parameters. The generic vehicle has no verified map spawn or road contact. The later interactive viewer uses arrow-key controls, but this does not make a level playable.

## Interactive generic vehicle preview

`blur-app --level-preview <id> <center-x> <center-z> <radius> --drive <marker-y> <heading> <dt> <accel> <brake> <drag> <max-speed> <turn-rate>` now routes arrow-key controls through `blur_sim::step` and follows a visible direction marker. Every motion parameter, spawn center, and marker height is caller supplied. The preview uses a synthetic one-lap state solely to start the generic vehicle; no level race rules or gates are inferred. The marker is drawn over candidate geometry for visibility and does not collide with it. A headless Tokyo capture and invalid-config rejection were checked on 2026-10-30. This is a control/render integration, not a playable Blur map.

The level preview can also show caller-configured connected, nearly horizontal source components with `--surface-components <min-y> <max-y> <min-up> <max-edge> <weld-grid> <keep-largest>`. The selector uses only source geometry at runtime and can be combined with the generic vehicle marker. Its thresholds are diagnostic choices, not recovered road rules. The resulting surface has no collision response or verified course continuity.

**VERIFIED (optional derived car OBJ drive marker, 2026-11-01):** `blur-app --level-preview` and `--level-draw-preview` accept `--drive-model <car.obj>` when `--drive` is supplied. It loads a derived OBJ, rotates it by the generic vehicle heading plus optional `--car-yaw`, and places it at the caller's XZ and marker Y each frame; the existing direction triangle remains the fallback without an OBJ. Synthetic tests cover the pose transform and missing-`--drive` rejection. A headless Tokyo source-draw capture with a caller-filtered 2,974-face local subset and the derived Audi TT first-range transformed OBJ rendered a visible car at the configured position. The car and level triangles now share one depth buffer, so scene geometry can occlude the car. Its pose, dimensions, handling, and height are diagnostic and not original-game vehicle or collision behavior.

**VERIFIED (installed Tokyo depth/clipping smoke, 2026-11-01):** A 640×360 headless --level-draw-preview capture using the caller-filtered 8,138-face source subset, derived first-range transformed Audi TT OBJ, and shared-depth near-plane-clipping renderer completed and visually showed the car on the selected geometry. The capture is an ignored local artifact. The selected faces and caller-provided pose are diagnostic, not original-game collision, spawn, or playability evidence.

**VERIFIED (viewer fixed-step catch-up, synthetic scheduling test, 2026-11-01):** When rendering takes longer than the caller-configured simulation step, the drive viewer now runs each due blur_sim::step in order, up to eight per frame, and retains fractional leftover time. A longer stall drops excess backlog after eight steps to keep the window responsive. Surface-height queries run after each simulated step. This is viewer scheduling, not recovered Blur timing or handling.

**VERIFIED (surface-follow gap indicator, synthetic regression and installed Tokyo capture, 2026-11-01):** The optional --drive-follow-surface viewer now tracks whether the selected candidate mesh has a vertical hit within the caller's height-step bound. On a miss or excessive jump it retains the last display height and colors a derived car OBJ red. A nearby Tokyo source-subset gap capture visibly shows the red car above empty selected geometry. Synthetic tests separate accepted contact, no face, and height jump. This indicator reports only the chosen render-geometry subset, not original-game collision or road status.

**VERIFIED (initial diagnostic surface pose, synthetic test, 2026-11-01):** The optional surface-follow query now applies an accepted candidate height before the first frame, so the marker and camera target start at the queried height. A synthetic contact case starts at Y=-0.1 from caller Y=0; a gap retains Y=0 and reports no contact. Subsequent steps continue to use the same bounded query. This is a viewer pose correction for selected render geometry, not Blur collision or spawn recovery.

**VERIFIED (caller-defined generic lap-line prototype, synthetic drive test, 2026-11-01):** The level drive viewer accepts --drive-lap-line <laps> <ax> <az> <bx> <bz> with --drive. It validates a directed finite gate and lap count through State::with_course, routes vehicle motion through the existing fixed-step blur_sim::step, and shows lap progress or finished in the window title. A synthetic forward drive crosses the supplied line and finishes one lap; zero laps and use without --drive are rejected. This option is an explicit generic prototype and does not assign gates or a playable race configuration to any installed track.

**VERIFIED (visible caller lap line, synthetic geometry test and installed Tokyo capture, 2026-11-01):** The viewer now draws the explicitly supplied lap segment as a yellow, depth-tested strip at the caller's marker height plus a small display offset. A headless Tokyo capture with a six-unit line placed ahead of the derived car shows the strip on the selected source geometry. The line endpoints are diagnostic user input, not recovered track gates.

**VERIFIED (caller-defined ordered checkpoints, synthetic drive test and installed Tokyo capture, 2026-11-01):** Repeatable --drive-checkpoint <ax> <az> <bx> <bz> options populate ordered CourseGates with sequential synthetic IDs and require --drive-lap-line. The next expected checkpoint is drawn cyan, the lap line yellow, and the title reports checkpoint/lap progress. A synthetic vehicle crosses checkpoint then lap line and reaches Finished; a checkpoint without a lap line is rejected. A headless Tokyo source-draw capture visibly shows both supplied lines ahead of the derived car. These gates are user-chosen diagnostics, not decoded Blur course rules or a verified playable race.

**VERIFIED (headless generic drive completion, app-level Tokyo capture and synthetic tests, 2026-11-01):** --capture-drive-steps <count> <throttle> <brake> <steering> runs bounded caller-controlled steps through the same drive helper as the interactive viewer before capturing. Counts above 10,000 and controls outside their ranges are rejected. A Tokyo diagnostic run with a caller-defined checkpoint then lap line reported phase=Finished, one completed lap, and saved a frame after two throttle steps. The first checkpoint is hidden once finished. This proves the generic app wiring and supplied gate ordering only; it does not verify a Blur race configuration or collision.

**VERIFIED (multiple ordered gate crossings in one motion step, synthetic order controls and Tokyo headless run, 2026-11-01):** The deterministic motion detector now evaluates successive expected gates at their crossing fractions along one movement. A checkpoint followed by a lap line in the same step completes a lap; reversing their geometric order does not. Explicit Input.event retains precedence and its one-event-per-step contract. A Tokyo diagnostic with two caller-supplied lines inside one configured vehicle step reported phase=Finished after one headless step. This is project-side gate detection, not evidence of Blur's checkpoint behavior.

**VERIFIED (deterministic collision-surface response, synthetic tests, 2026-11-01):** `blur-sim::collision::CollisionSurface` builds a ground query surface and wall barriers from validated indexed triangles. Faces with `|normal.y|/length > 0.3` are ground-like; the remainder become planar wall triangles. `resolve_move(from, to, radius)` accepts the full move when it clears every barrier radius and segment crossing, otherwise tries X-only then Z-only motion and keeps the longer accepted slide, or stays put when both fail. Synthetic tests cover ground height, wall blocking, radius clearance, sliding, a blocked corner, determinism, and invalid geometry. `step_colliding` applies the resolution before gate detection and reduces vehicle speed by the accepted fraction of the intended distance, so a blocked vehicle cannot cross a gate beyond a wall. The 0.3 threshold and slide rules are project-side diagnostics, not recovered Blur collision behavior.

**VERIFIED (collision-enabled level drive preview, installed LA River smoke, 2026-11-01):** `blur-app --drive-collision <max-height-step> <vehicle-radius>` requires `--drive`, is rejected with `--drive-follow-surface`, and loads the bounded Main type-0 records for the selected installed level. Ground faces supply the existing height-follow query and wall faces supply collision response. A headless LA River preview reported 2 records, 62,641 vertices, 44,244 triangles, 29,946 ground faces, and 14,298 barrier faces; it completed 120 caller-configured steps and saved a 320x240 capture. This verifies loading, classification, and deterministic stepping on real data, not original-game collision. **UNKNOWN:** whether these Main records are collision objects at all, the original coordinate basis, the game's contact/impact response, and the correct drivable course. No map is thereby made playable.

**VERIFIED (collision drive contact telemetry, installed LA River headless run, 2026-11-01):** Headless drive output now includes accepted ground-contact steps, ground-gap steps, and final marker XYZ. With a caller-defined straight-line drive from `(852.266, 0, 2567.620)` at 0.016 s/step, acceleration 1, drag 0.1, maximum speed 10, max height step 1, and diagnostic radius 0.5, the 120-step run reports 120 contacts and zero gaps, ending at Z=2569.3674. Extending the same input to 1,000 steps reports 595 contacts and 405 gaps, ending at Z=2647.9119. These numbers describe this arbitrary input and Main candidate mesh only; the preview keeps the previous marker height through gaps, and no route or race completion is established.

**VERIFIED (explicit render-height fallback in diagnostic collision drive, synthetic test and installed Tokyo headless control, 2026-11-01):** `--drive-collision-render-fallback` requires `--drive-collision`. It queries the selected render-preview mesh for height only when the Main ground query fails; Main steep faces still provide provisional wall blocking. At Tokyo XZ `(400.292, -284.815)`, Main has no hit from Y=10 while a 120-unit, 20,000-draw source region hits Y=-0.086021. A one-step stationary headless capture reports 0 contacts/1 gap and marker Y=0 without fallback, versus 1 contact/0 gaps and marker Y=-0.086021 with fallback. A 1,000-step straight LA River drive and two Tokyo straight drives showed no contact-count change with this fallback, so it is an explicit diagnostic for local gaps, not a verified continuous road or a game collision rule.

**VERIFIED (diagnostic wall-block telemetry, synthetic app test and installed headless runs, 2026-11-01):** The collision step now reports whether its provisional wall response rejected the intended movement, through the same `step_inner` funnel; headless drive output counts such steps. A 1,000-step LA River straight drive reports zero wall blocks, 595 ground contacts, and 405 gaps. At the captured Tokyo player XZ with the same caller movement setup and radius 0.5, heading 0 (+Z) reports 696 wall-blocked steps and ends about 9.10 Z units forward, while heading π (-Z) reports 339 blocked steps and ends about 38.03 Z units backward; both retain 1,000 ground contacts. These are project-side wall-candidate responses, not evidence of original-game barriers. They explain why those straight diagnostic drives stop early despite continuous height contact.

**VERIFIED (Tokyo first-blocking-face diagnostic and caller wall-span control, installed file plus synthetic tests, 2026-11-01):** The collision step now carries the first rejected source-face index, and `physics-main-type0-face` prints that merged face's vertices, normal ratio, and preserved opaque words. Tokyo +Z with caller radius 0.01 or 0.5 first blocks at merged Main face 33,098. Its vertices occupy X 459.750–461.410, Z -215.280–-215.064, and Y -0.172–-0.072, giving vertical span 0.100 and `|normal.y|/length=0`. The new optional `--drive-wall-min-span <units>` filters steep faces with vertical span at or below that caller value; default zero preserves prior behavior. At 0.12, active candidate barriers fall from 10,839 to 6,046 and the 1,000-step +Z diagnostic reports zero wall blocks, 1,000 ground contacts, and end Z=-144.52379 instead of a stop near -215.7. This demonstrates sensitivity to low vertical-span faces, not that they are curbs, seams, or non-colliding in Blur. Original contact semantics and safe threshold remain **UNKNOWN**.

**VERIFIED (wall-span diagnostic crosscheck, installed Tokyo and LA River headless runs, 2026-11-01):** With the caller's minimum barrier span set to 0.12, the 1,000-step Tokyo -Z straight drive has zero wall blocks, 1,000 ground contacts, and end Z=-305.10608, compared with 339 wall-blocked steps and end Z=-262.8443 at the default zero span. At LA River, 0.12 leaves the 1,000-step straight drive's 595 contacts, 405 gaps, zero wall blocks, and end Z=2647.9119 unchanged; active candidate barrier faces decrease from 14,298 to 13,548. This supports the finding that short steep faces drive the Tokyo stops in both straight directions, while LA River's observed limitation is ground coverage on this path. It does not validate 0.12 as an original-game curb or collision threshold.

**VERIFIED (Tokyo longer straight diagnostic, installed file, 2026-11-01):** With caller wall minimum span 0.12 and otherwise the same diagnostic settings, 3,000 +Z steps produce 1,439 ground contacts, 1,561 gaps, four wall-blocked steps, and end Z=154.10396. The 3,000 -Z run produces 1,584 contacts, 1,416 gaps, 365 wall-blocked steps, and end Z=-541.87024. The first new blocking faces have provisional vertical spans about 0.244 and 0.176 units, respectively. The 1,000-step local continuity therefore does not extend to these longer straight paths; the fixed headings also do not follow a verified route. No race configuration becomes playable on this evidence.


**HYPOTHESIS probe (Tokyo AID midpoint against decoded draw surface, installed source, corrected 2026-11-13):** The previous local height probe accidentally averaged array indices 8 and 9, including a side-vector component, instead of the stored float-9/10 pair at indices 9 and 10. The corrected query in a 200-unit neighborhood finds midpoint-consistent source-draw hits at 35/102 `_2 MainLoop` points in stored Z (4/102 at +100 X), and 120/152 `_4 MainLoop` points in reversed Z (1/152 at +100 X). Longest consecutive mismatches are 39 and 32. This is strong local alignment evidence for the latter mapping, but not a complete route, live-menu eligibility, or original collision.


**VERIFIED (AID field-index correction, installed source, 2026-11-13):** Array index 8 is a side-vector component, not the lower height. Rerunning the local query with the actual lower/upper fields at indices 9/10 finds zero lower-height matches in all locally tested mappings and 17/102 and 9/152 upper-height matches for stored `_2` and reversed `_4`. The earlier 73/102 and 121/152 figures measured index 8 and must not be used as road-height evidence. The corrected midpoint result above supersedes that conclusion.

**HYPOTHESIS route-wide Tokyo AID/source alignment (installed source, 2026-11-13):** Bounded decoded draw regions cover all 1,035 reversed-Z `_4 MainLoop` points. The float-9/10 midpoint has 942 render-surface hits within one Y unit; a +100 X control has 195. The 93 mismatches form nine runs; both longest runs still have surface hits at every XZ, but at different heights. This supports a course-height candidate while leaving the drivable layer, live-menu eligibility, original collision, and race gates unresolved. No playable-race count changes.

**VERIFIED (whole candidate corridor generic drive smoke, installed Tokyo run, 2026-11-14):** The opt-in `--aid-corridor` preview loaded decoded draw geometry along all of a caller-specified `_4 MainLoop` and completed 120 generic headless drive steps with a capture. Ground contact, collision, and race gates were not enabled in that run. It proves app wiring for broad geometry plus the existing generic drive loop, not an original playable Tokyo event.

**VERIFIED (Brighton generic corridor drive and AID center census, installed source, 2026-11-14):** The same opt-in path loads a Brighton `_1 mainLoop` candidate corridor and completes 120 generic drive steps. All 33 decoded AID files have a main candidate that yields bounded corridor centers at radius 220. No original event selection, collision contact, checkpoint sequence, or full lap was verified; the playable-race count remains zero.

**VERIFIED (Tokyo whole-corridor surface-follow smoke and index speedup, installed source, 2026-11-14):** A radius-80 Tokyo `_4 MainLoop` corridor supplies 3,813,549 candidate draw triangles to the generic surface query. A 120-step headless drive reports 120 contacts, zero gaps, and the same final XYZ before and after center caching and median partitioning. The latter whole command took 34.70 seconds versus 60.02 seconds for cached centers with full sorting; the captures are pixel-identical. This tests local source-surface following, not a full-lap route, original collision, or race completion.

**VERIFIED (all decoded AID geometry corridors, installed corpus, 2026-11-14):** A bounded end-to-end loader test emitted nonempty source-draw geometry for main candidates in all 33 decoded AID files across 15 race directories. Later schema/executable work linked serialized event Route references to AID names and verified active-event assignment. The test did not drive those routes or establish road collision, start positions, or gate order. The three multiplayer race directories without AIDs and all playable-race verification remain open.


**VERIFIED (diagnostic overlap escape, synthetic collision regression, 2026-11-13):** The project-side `CollisionSurface` now lets a vehicle exit a wall face when it starts inside that face's clearance radius and ends outside it. An outside-to-inside move remains blocked. This prevents a diagnostic vehicle from becoming permanently stuck after an overlapping spawn or geometry update; it does not claim original Blur contact behavior.

## Trigger regions and rule state

**VERIFIED (read-only schema metadata, actor registration/factory, virtual-method and message-consumer tracing, 2026-11-16):** TriggerRegion has a registered runtime actor. Initialization copies its creation matrix; activation registers a physics volume using its Box data. The contact handler resolves a Vehicle actor, then routes contact status 1/2 to the triggered/exited branches. While enabled, each branch first sends Type and RefNumber to that vehicle. The triggered branch subsequently checks controller and lap eligibility before OnTriggered, an optional VehicleMessage and DestroyWhenTriggered. The exited branch invokes OnExited and an optional VehicleMessageOnExit without that same eligibility check. Notification-before-filter ordering is therefore significant; the flags must not be assumed to gate every notification.

**VERIFIED (field metadata plus predicate instruction/decompilation counterchecks):** PlayerControlled and AiControlled are checked against runtime control values 0/1. The inclusive MinLap/MaxLap range is applied only when both limits are nonzero. The lap counter's indexing and every control-mode meaning remain **UNKNOWN**. These findings describe the original predicate, not a new project-side trigger implementation.

**VERIFIED (explicit executable enum name/value pairs and bounded installed actor-pack census):**

| Raw Type | Registered name | Stored instances in level actor packs |
| --- | --- | ---: |
| 0 | Normal | 3,947 |
| 1 | GameLogic | 1 |
| 2 | RaceRules | 88 |
| 3 | HandOfGodEntry | 17 |
| 4 | HandOfGodExit | 17 |
| 5 | HandOfGodTwoWay | 85 |
| 6 | HandOfGodCamera | 74 |
| 7 | IconLeft | 8 |
| 8 | IconRight | 1 |
| 9 | IconFork | 5 |
| 10 | TunnelEnter | 0 |
| 11 | TunnelExit | 0 |

Counts cover 4,243 stored objects across decoded level actor packs before comment/activation filtering. Names are verified metadata labels; recovery, arrow and tunnel behavior is not established by the labels alone.

**VERIFIED (vehicle notification receiver and rule factory/evaluator tracing):** For Type RaceRules, the triggered notification writes RefNumber into current and remembered region fields of the associated driver state. The exited notification clears the current field to -1 without matching its RefNumber first. A registered drifting-in-region rule checks that current region against its configured number and checks a separate driver-state flag. This closes one region-to-rule evaluation path. The 88 stored RaceRules regions occur in 12 actor packs, with none in Tokyo's pack; they are not established as universal checkpoint or lap gates. Region overlap behavior, live activation, checkpoint ordering and complete race progression remain **UNKNOWN**.

## Route markers and lap tracking

**SOURCED (S46, pinned local checkout inspected 2026-11-16):** The fan project's lap-line and lap-watch tools provided a lead to a route-based lap tracker. Only source was inspected; the memory-writing tools were not run.

**VERIFIED (read-only analysis-image virtual methods, route-marker setup/dispatch and lap-counter consumers):** The route tracker keeps separate records selected by runtime flag values 0x20 (Logic), 0x02 (start), 0x04 (separate finish), 0x08 (first split) and 0x10 (second split). Changes in a marker record's active state produce distinct entry/exit events. The lap tracker consumes those events and the selected marker records. Split handling uses a horizontal side-of-line predicate derived from the marker's first segment, in addition to active-record membership; it is not just an arbitrary ordered list of planar crossings.

**VERIFIED (bounded CLI census of all 33 decoded AIDs):** Every file contains exactly one one-name record carrying bit value 0x20. Its point count equals the terminal link-table list count in every file. This identifies the Logic candidate for progress/link work separately from an AI racing line selected only by bit value 1. The version-6 field transfer is documented below.

**VERIFIED (lap tracker handlers, side predicate and counter stores):**

| Runtime case | Observed state effect |
| --- | --- |
| First split entry/exit | Sets split state 0 or 1 according to side of the marker line; eligible entry also records first-sector timing. |
| Second split entry/exit | Sets split state 1 or 2 according to side; eligible entry also records second-sector timing. |
| Start entry, loop branch, split state 2 | Increments the counter, clears split state/progress and updates current/previous/best timing data. |
| Separate finish entry, sprint branch, split state 2 | Uses a separate completion branch with counter and timing updates. |
| Reverse start/finish exit path | Can reduce the counter and clamp it at zero. |

Initialization derives split state from route-relative progress and has different loop/sprint counter initialization. The stored counter is not yet mapped to the rebuild's `completed_laps` meaning. The tracker also carries previous-state snapshots, sector/lap timing and per-update transition flags. The current project tracker accepts forward progress only and is not equivalent to this original state machine.

## Version-6 marker geometry and activation

**VERIFIED (2026-11-28, original reader instructions, endpoint helper and archive comparison).** The loader checks the version float against 6, then passes the stream and the TrackData record collection to the record reader. Each point supplies eleven prefix floats, a sample count and a sample array. The local files use eleven 25-byte samples. The reader builds a 44-byte runtime point with a separate array of 16-byte samples. The following indices are zero-based.

| Stored input | Use in the marker path |
| --- | --- |
| Prefix floats 0 and 2 | Horizontal origin is `(p[0], -p[2])`. |
| Prefix floats 3, 4 and 5 | Horizontal offset is `(p[3] * p[4], -p[5] * p[3])`. |
| Prefix floats 9 and 10 | Copied to two bounds in the point. Both endpoint heights come from the sample array. |
| Sample floats 0, 1, 3 and 4 | Copied into runtime sample float slots 0, 2, 3 and 1 respectively. The reader also consumes sample float 2, the following byte and the final word. |
| Sample 5, float 3 | Supplies Y for both special endpoint selectors. Their horizontal factors are zero and one. |

For each endpoint the helper multiplies the offset by the selected factor, then adds the origin. Consecutive cross-sections bound a search segment. The two split handlers request segment 1 for their side test. That predicate uses the transverse line of point 0 and includes equality on one side. This matters for a car already inside the marker strip.

**VERIFIED (instruction-level countercheck).** The reader takes three stack arguments and returns with callee cleanup. The point and cross-section helpers take their object in ECX and clean two and five stack arguments respectively. The read-only analysis image and the installed image match over the point reader, individual endpoint evaluator, active-state update and search routines inspected here. The four-endpoint wrapper differs on disk. The instruction comparison used the analysis image named by the private decompiler's SHA-256 header. Its identity and the installed image identity are recorded with the private evidence.

**VERIFIED (Logic links and marker search, disassembly and isolated x86 execution).**

1. The version-6 reader selects the first record carrying bit 0x20 for the terminal lists. Within each list it resolves names to record pointers. For consecutive links to the same resolved record, it retains a new index when the signed difference from the last retained index is at least eight. Changing records retains the new entry. The state resets at each list. Applying this rule by stored name to the 137,032 local links yields 65,464 seeds. The public raw link table preserves every serialized entry.
2. Each tracker update locates the driver on Logic first. With inactive Logic it applies strict outer X/Z bounds. Ordinary Logic (flags 32 or 33 locally) uses coarse groups with step three, then refines the first matching group. The marker search tests the four oriented edges of each candidate strip in X/Z, accepts equality, and returns the first match in the inclusive scan range. The Logic/marker path skips the ordinary racing-line height bracket. A Logic miss clears its active bit and returns before recomputing other markers.
3. An inactive marker searches only matching links in the current Logic list. Each matching index is clamped to the record, then used to seed a local search. A miss can try the next matching link. An already active marker instead searches around its saved index even if the current list has no matching link. The local interval starts from the saved index minus two and ends at the saved index plus eight. Non-loop endpoints clamp into indices 1 through the last point. Mask value 1 selects single-wrap adjustment with zero mapped to one. If the resulting interval wraps, search the high range first and the low range on a miss. Otherwise the lower endpoint moves back one further segment with a floor of one.
4. For start, finish and split markers the update clears a hit whose segment index exceeds the smaller of eight and the point count. Segment eight survives this test. A separate near-marker consumer uses a strict less-than comparison. Changes in the resulting active bits feed the entry/exit dispatch described above.

**VERIFIED (synthetic tracker inputs).** The original update and search instructions ran with a 24-point strip, stubbed position and track-data getters, and a stop before notification dispatch. Observed cases include active tracking without a link, inactive misses without a link, fallback to a second seed, an out-of-range seed, segment eight versus nine, both ends of the local interval, loop wrap, boundary equality, reversed winding and a Logic miss with a previously active marker. Raising driver Y from 5 to 500 preserved the marker hit in this fixture.

**UNKNOWN.** Live frame ordering, the wrapped helper in memory, restart/teleport transitions, counter initialization as observed by the player and full race timing still require original-game measurements. The project simulation remains forward-only. For the archive-backed endpoint check and the command that prints marker sections, see [the session report](SESSION_REPORT_2026-11-28.md).

### Barcelona Oval 2 centreline replay

**VERIFIED (installed T1E0 route, isolated original marker update).** The event record specifies three laps. A replay supplied the centre of each of the 684 consecutive Logic strips to the original marker-update instructions, in increasing source order, for three circuits. The fixture used endpoint-derived bounds, the route's terminal links and stubbed driver and track-data getters. It stopped each update before notification dispatch. Logic was active on 2,051 of 2,052 samples. Only the initial sample at strip zero missed. Starting at the Start marker, each circuit produced the same transitions (zero-based Logic strip indices).

| Marker | Entry | Exit |
| --- | ---: | ---: |
| Start | 413 | 421 |
| InterOne | 588 | 596 |
| InterTwo | 134 | 142 |

**VERIFIED (remake progress regression).** The install-backed test decodes the route from the user's archive and uses the first cross-section of each marker as a directed planar gate. Starting just beyond Start, movement alone crosses both splits and the lap line at the three observed entry indices on every circuit. The generic simulator reaches Finished on lap three. This checks forward crossing order on this path. Original lap initialization, dispatch, split times, grid placement and a live finish remain **UNKNOWN**.

### Original loop counter and sector timing

**VERIFIED (Barcelona Oval 2, original instructions in isolation).** Starting at Logic strip 412, the replay ran the route update including its notification producer. A stand-in for the message bus recorded each notification and delivered it to the original lap receiver at the same position. Setup used supplied route-relative marker indices, a loop-mode flag, a synthetic clock and a fresh timing state. The original setup selected sector three and counter zero. Entering Start on the next sample set the counter to one. Crossing Start after three more full circuits produced counters two, three and four. Backing out of Start immediately lowered four to three. Repeated reverse crossings eventually held the counter at zero.

| Circuit | First sector | Second sector | Third sector | Previous total | Best total |
| --- | ---: | ---: | ---: | ---: | ---: |
| 1 | 175 | 230 | 279 | 684 | 684 |
| 2 | 350 | 460 | 558 | 1,368 | 684 |
| 3 | 87.5 | 115 | 139.5 | 342 | 342 |

Values are fixture clock units. The fixture doubled the time per sample on circuit two and halved it on circuit three. The wrapped and analysis images matched at the sampled producer, receiver, side-test and counter-handler instruction spans. The cross-section wrapper still has the on-disk variant difference documented below.

**VERIFIED (Rust).** An optional loop receiver in `blur_sim::step` consumes marker changes, sampled positions classified against the installed marker sections, and a caller clock. The install-backed regression detects notification bands from the route links and X/Z samples and compares sector, counter, and all twelve current/previous/best timing fields after all 50 transitions over forward and reverse travel. Generic race completion is independent of this receiver. Live notification order, race-grid setup, HUD timing, and the original finish screen remain **UNKNOWN**.

### Route-marker search across the installation

**VERIFIED (33 decoded version-6 routes, Rust compared to isolated original marker updates).** Each route received its Logic strip centres in forward and reverse order, followed by 40 pairs of outside and on-route positions that forced loss of Logic and tested reacquisition. The comparison covered 71,520 position samples and 291,410 individual record states. Every active strip index and inactive state agreed. The original comparison used unpadded endpoint bounds in both fixtures. The live setup check below establishes the original padding. The sampled centreline and reacquisition regression still passes with the corrected bounds. Race eligibility remains **UNKNOWN**.

On Barcelona Oval 2, position-driven detection also reproduces all four marker states across 5,475 samples in the variable-clock lap replay. The lap receiver agrees at all 50 notifications without hard-coded event locations. The command below prints records in column order, then each sample's active indices, entries and exits. For a custom path omit `--centreline` and pipe one runtime X/Z pair per line on stdin.

```powershell
cargo run -p blur-assets -- aid-marker-trace <decoded-route.aid> --centreline
cargo test -p blur-assets --test aid_marker_search -- --ignored
```

### Driving with installed loop markers

**VERIFIED (remake level viewer and installed Barcelona Oval 2).** Add `--drive-loop-aid <decoded-route.aid> <initial-sector>` to a level preview with `--drive`. Use 1, 2 or 3 for the initial sector. The viewer samples runtime X/Z at the initial pose and after each fixed-step vehicle move, including wall resolution when enabled. All transitions from a sample reach the loop receiver in record order within the same tick. The window title and headless capture output report the counter, sector, number of marker changes, previous lap time and best time. The simulation clock uses the configured timestep.

An install-backed test steered a kinematic vehicle from just before Start through three Barcelona Oval 2 circuits using throttle and steering. The generic finite-gate race finished with three completed laps. The independently observed loop receiver processed 19 entry/exit events and reached counter four. A separate 55-step headless render crossed the first Start marker and reported counter one. The driving test supplies controller settings, a centreline target and generic finish gates for this route. Original vehicle handling, contact and player finish behavior remain **UNKNOWN**.

```powershell
cargo test -p blur-app drives_three_barcelona_laps -- --ignored --nocapture
```

### Live Barcelona grid and pre-line counters

**VERIFIED (read-only sample of the running original offline race).** The active route matched Barcelona Oval 2. Among catalog events on this route with 20 start rows, T1E0 was the only match. All 20 numbered start matrices matched the installed event data bit for bit. In every live slot, requested number equalled the slot index (0 through 19) and the vehicle's retained 12-float matrix matched that numbered start. This confirms the assignment in this run. The vehicles' sampled current poses had already advanced from the retained poses.

Each of the 20 lap receivers had the same track data as its route observer and a unique exact XYZ match to a current vehicle pose. Every receiver reported pre-line sector three and counter zero. The Rust search at those 20 distinct paused positions agreed with all 80 original Logic/start/split segment states. Other modes, live finish behavior, and the earliest frame at which placement occurs remain **UNKNOWN**.

### Live search bounds and route setup anchors

**VERIFIED (original setup routine, installed routes, live Barcelona race).** Setup computes the minimum and maximum of both recovered endpoints on each axis, then subtracts five units from each minimum and adds five units to each maximum. Across all 131 marker records from 33 routes, all 786 floating-point bounds matched the isolated original setup bit for bit. All 24 bounds in the four live Barcelona records also matched. The Rust detector uses these padded X/Z bounds before strip containment. A position on an outermost strip edge can now reach the inclusive polygon test.

For each start, separate finish or split, setup computes the factor-half point of the third cross-section in source order. It searches the full Logic strip list for the first match. The Barcelona starting line and two splits resolve to Logic segments 415, 591 and 136 respectively (one-based segment indices). The separate finish field is unset. All four values agree with the live track-data service. These setup indices differ from the first sample at which a driver enters a marker. An archive-backed regression compares all four setup fields for all 33 routes, including absent markers. `blur-assets aid-marker-trace <decoded-route.aid> --setup` prints the recovered anchors.

## Automatic loop-sector initialization

**VERIFIED (original setup in isolation, installed routes and live Barcelona, 2026-11-28).** The fraction inside a Logic segment comes from perpendicular X/Z distances to its two cross-sections. The numerator is the signed distance to the previous section. The denominator adds that distance to the absolute distance to the current section. The original multiplies by the reciprocal and uses a zero reciprocal for a denominator at or below the minimum normal magnitude.

The starting sector uses progress relative to the start anchor, scaled by the number of Logic sections. Setup wraps a negative segment offset once and adds the fraction divided by the section count. Active Start membership sets progress to zero. Each split belongs to the sector that begins there. The receiver starts at counter zero in sector three and counter one in either earlier sector. Initial membership lets it process the first real exit without inventing a crossing at startup.

Across 71,520 samples on 33 routes, the archive regression matches all 70,166 active fractions bit for bit and compares the sector wherever the route has a start and two splits without a separate finish. In the paused Barcelona race all 20 observed fractions matched the remake bit for bit and all 20 cars matched sector three and counter zero. The later moving capture is described below.

Use `--drive-loop-aid <decoded-route.aid> auto` to initialize the viewer from its drive origin. The explicit sector choices remain available for a diagnostic origin outside the route. `blur-assets aid-marker-trace <decoded-route.aid> --progress` prints fractions, normalized loop positions and split thresholds for runtime X/Z samples.

## Live Barcelona moving-lap replay

**VERIFIED (Barcelona Oval 2 single-player T1E0, 2026-11-28).** One uninterrupted moving capture sampled all 20 cars 1,842 times over 187.7 seconds. The capture began during the AI drivers' first lap. All 19 AI receivers advanced from counter one through counter four and reported a best lap. The player receiver advanced from zero to one during the capture. A later read-only sample from the same process and route found the 19 AI counters at 30–38 and the player counter at zero. Counter four marked three circuits in the capture. The independent race-results transition and any per-car finish classification remain **UNKNOWN**.

The regression initializes each Rust receiver from its first position and feeds successive sampled X/Z positions through the route detector and loop receiver. Each of the 36,840 sector and counter pairs matched the original. All 147,360 active/inactive marker states matched. Exact strip indices agreed in 147,338 comparisons. Twenty-one discrepancies involved Logic and one involved the first split. The read-only observer sampled at approximately 10 Hz and did not synchronize to game frames. The cause of the index differences remains **UNKNOWN**.

The trace contains two complete start-to-start timing intervals for each AI car. For those 38 laps the largest absolute difference in total time was 0.0834 seconds rounded up. The replay clock came from the sampled original lap-start time plus elapsed time. This check covers the receiver's timing between sampled crossings. Independent race-clock accuracy, AI driving, player results and vehicle physics remain open.

To repeat the regression, set `BLUR_INSTALL_PATH` to the game installation and `BLUR_BARCELONA_RACE_TRACE` to the local private moving capture. Run `cargo test -p blur-assets --test barcelona_live_race -- --ignored`.

## Installation-backed event preview

**VERIFIED (installed archive, independent KSLF catalog and Rust drive tests).** The native reader resolves the single-player event, its Route and City, and the event's actor-list references across level folders. An archive regression covers the names, IDs, lap targets, city/route names and 12 matrix components of all 1,183 starts across 86 definitions. The selected numbered start and AID feed the same interactive and headless drive entry point. Only the horizontal projection of the stored forward axis is used by the generic vehicle. On the original Barcelona grid its normalized dot product with initial displacement was 0.947–0.999 across 20 cars. Original banking and pitch remain open.

`blur-app --race-preview T1E0 0` drives from Barcelona's numbered start zero and `--race-preview T7E0 19` selects Tokyo's start 19. Both installed tests steer from that grid to the stored three-lap target. The two receivers reach counter four with 19 marker changes each. The tests steer toward midpoints of the installed MainLoop cross-sections. The much wider Logic strip centers used in an earlier marker-only test can leave the Main mesh. The project vehicle registered a surface hit on every moving step on both MainLoop paths. Continuous contact and AI driving by the original game remain unverified.

**VERIFIED (Barcelona live position comparison).** All 36,840 captured vehicle positions have a Main mesh hit below the original Y at unmodified runtime X/Z. At 36,674 positions the hit was within two units. Median clearance was 0.333 units. Reversing runtime Z gave only 3,242 positions within two units. The preview uses upward-facing query-mask-2 triangles and selects the nearest height to its previous height. That selection is a display rule. Terrain contact response and untested stacked roads remain open.

## Mount Haruna point-to-point finish

**VERIFIED (original instructions in isolation, installed track data, 2026-11-28).** Mount Haruna's separate finish anchors the normalized progress calculation. Initialization adds the within-strip fraction before wrapping a negative result. Finish membership sets progress to zero. Setup starts the clock immediately and sets counter one. Physical Start entry leaves that counter and clock unchanged. Finish entry from sector three increments the counter, stores the three split times and total, and updates the best lap. Exiting back through Finish on the reverse side returns the receiver to sector three and reduces the counter.

The native regression matches the original progress bits and sector for all 6,977 active setup samples across a forward and reverse pass. A separate replay compares the counter, sector and all twelve timing fields at 16 marker entries/exits. With a fixture clock beginning at 7, the first finish at 3,355 saved split times of 1,549, 980 and 819. The original setup, finish and exit instruction spans agreed between the installed and analysis executables. The harness supplied a clock and delivered membership changes directly to the isolated receiver. No original player finish screen was observed.

**VERIFIED (remake entry point).** Native event T9E3 loads the Mount Haruna grid, its stored one-lap target, and a separate finish gate. A test driver followed the installed Main path from start zero, reached the finish at tick 36,733 and recorded counter two. Ground queries succeeded on all 36,732 movement steps. Run `cargo test -p blur-assets --test mharuna_sprint -- --ignored` with the installation available.

## Single-player course sweep

The native entry point and test driver covered all 68 positive-lap definitions with numbered starts. This set spans all 30 distinct route names referenced by the 86 stored single-player definitions. It includes development-only names and does not establish menu availability. The driver begins at an actual numbered start, follows the installed MainLoop or Main cross-sections and advances only through ordinary steering, throttle and brake controls. Every run reached its configured lap target and matching receiver counter. The sweep covered 2,180,707 ticks and 179 completed circuits or sprint runs. The remaining 13 zero-lap definitions and five definitions without serialized starts require different setup or rules.

The display surface supplied 2,175,816 hits in 2,180,639 movement steps. Thirty-eight runs had no gaps. The other 30 had 4,823 misses in total. Missing ground leaves the displayed height unchanged. Completing a course this way does not establish original collision or continuous road support.

## Single-player mode and difficulty definitions

**VERIFIED (installed KSLF schemas and native reader).** Of 86 definitions, 32 link a Street Race mode object, nine link Boss Battle, ten link Checkpoint and 13 link Destruction. The other 22 have an explicit null mode link. All 13 zero-lap definitions are Destruction. Native reads preserve the stored difficulty order and null links. The mode pointer selects a record-local object of a compatible derived type by group and element. Difficulty pass-rule arrays select typed object links from a separate group.

The installation contains 932 opponent setup entries and 92 destruction wave entries. The 30 checkpoint difficulty configurations contain 300 individual checkpoint time awards. Across the 258 difficulty records, 177 pass-rule links select a finish position, six select a driver health condition, three select a driver to beat and one slot is null. All fail-rule arrays are empty in this file. The native integration regression compares every checkpoint time and award in order with an independent byte-level read, along with mode/rule counts and finish-position distributions.

`blur-app --race-event T1E0` reports a stored position requirement of five on Easy and one on Medium and Hard. The Tokyo T7E0 and Mount Haruna T9E3 events specify five on all three difficulties. These settings provide the configured inputs. The original game's player-finish evaluation order, classification if another racer finishes first, and results-to-career writes remain open.

## Finish-position rule

The original position rule accepts a placing equal to or better than its configured target. Its caller supplies a driver. A nonzero character override selects the first matching active entry in setup order, and an absent match falls back to the caller. The runtime compares the selected driver's signed position byte to the target. A stored target of -1 instead reads a default during setup. All 177 installed position rules supply explicit targets.

The original predicate, driver lookup and position getter matched between the installed and analysis binaries. Isolated execution produced the expected boolean in 960 comparisons covering twenty placings, the four installed thresholds, default and unmatched overrides, and ten duplicated character identifiers. In 1,751 snapshots of the running Barcelona race, all twenty positions formed a permutation of 1 through 20. Of 33,269 adjacent pairs in rank order, nine disagreed with descending accumulated progress. The live reads were sequential and do not establish the game's exact ranking or tie-break algorithm.

Run `blur-app --race-event T1E0 --placing 5` to compare a supplied placing with each difficulty's explicit caller-position pass rule. Fifth meets Barcelona's Easy threshold. Medium and Hard require first. This check accepts a supplied rank. The Barcelona player comparison below covers one losing result. The exact time of evaluation and career writes remain open.

## Barcelona player finish and career objectives

**VERIFIED (original player results, 2026-11-28).** The Barcelona Oval Speedway debrief showed 20th place, 596 fans earned against a 900-fan target, a 12-gate Fan Run and Event Failed. It showed no number of gates actually passed. A read-only sample while the debrief was open found player slot zero in 20th, lap counter four for the stored three-lap race. The previous and best lap were both 45.43848 seconds. The continuous recorder expired during the player's run. The snapshot establishes the eventual state and leaves the exact frame of classification unknown. The original screenshot is stored privately in `reference/captures/barcelona-speedway-result-20261128.jpg`.

**VERIFIED (installed definitions and independent traversal).** The career tier root reaches nine tiers of seven events each. Fifty-four have a positive fan target and one uncommented gold demand with gates. Nine boss entries have a stored fan target of zero and no gold gate list. The other 23 race definitions do not appear in the tier root. Of the 54 gold gate lists, 53 contain twelve entries and one contains eleven. Menu unlock state, gate activation and awarded fans remain separate runtime questions.

The Rust event reader follows the tier root, ordered tier and event links, then the external event reference. It joins the event's actor lists to its gold demand and reads the bounded gate array. A separate Python traversal checked the same ordered tier, ordinal, unlock requirement, fan target and gate counts for all 86 definitions, including entries outside the career. Run `blur-app --race-event T1E0 --placing 20` to see both original targets and all three difficulty-specific placing comparisons. The supplied 20th place fails all three. The active difficulty and the calculation producing 596 fans remain **UNKNOWN**.

## Analysis image provenance

**VERIFIED (Ghidra program identity and local PE byte comparisons, 2026-11-16):** The saved analysis database uses the existing private analysis executable. The installed executable is a different wrapped variant. Sampled start placement, type-0 reader/normal query, trigger notification/filter, lap split/completion and marker-setup spans match byte for byte; a protected geometry helper differs. That helper was rechecked against the exact analysis image. Decompilers now include the executable path and SHA-256 in private output. Calling-convention correction restored the helper's hidden object parameter in a temporary read-only analysis run. These static findings do not establish wrapped-runtime parity for that helper; raw bytes, addresses, hashes and decompilation remain private.


## Ordinary start-placement object filter

**VERIFIED (2026-11-28, static disassembly and isolated x86 execution).** The scene manager visits its registered object list. Each query and each candidate object provide seven 32-bit words and a trailing byte. Number the words 0 through 6 in memory order. Before either mesh traversal the candidate must pass this computation.

- Intersect query/object word pairs (0,1), (1,0), (5,6) and (6,5). All four intersections must be nonzero.
- When the two word-2 values are equal and nonzero, additionally require nonzero intersections for (3,4) and (4,3).
- Convert that combined result to byte 0 or 1, XOR with the bitwise OR of the two trailing bytes, and enter the mesh traversal if the result is nonzero.

The ordinary start constructor sets the query words to all bits, 2, 0, 0, 0, all bits, all bits, and clears its trailing byte. With a zero trailing byte on the object, the predicate therefore requires bit value 2 in object word 0 and nonzero object words 1, 5 and 6. The per-group value-2 test happens later inside the mesh. The caller supplies stored Y+2 and stored Y as the two segment endpoints.

**VERIFIED (method).** The constructor produced identical words from two independently initialized stacks. The two mesh-dispatch branches agreed with the predicate on 3,072 synthetic combinations, including matching nonzero IDs, zero IDs and a non-boolean trailing byte. The loader and filter instruction spans matched in both executable images. Actual per-event registration, object field meanings and live hits remain **UNKNOWN**.

## Installed career course selection

**VERIFIED (archive joins, cross-decoder census and original Barcelona result).** All 22 city and 70 route localization IDs resolve in English, French, German, Italian and Spanish. The picker lists 63 career entries in tier order. Fifty have numbered grids and positive lap counts. The other thirteen use Destruction’s score and timer. Selection starts the installed race preview. Career unlock progression remains open. [Destruction rules](#destruction-score-attacks).

Run `blur-app --choose-course en`, select a number, or press Enter for the first course. Q returns to the launcher. Course and city names come from the player's archive. Five language tables across every installed localization file provided 50,960 decoded entries in 220 blocks and 1,540,417 UTF-8 bytes. Independent direct decoding and the native archive reader agreed. An installed entry-point test selects Barcelona Oval / Speedway and checks invalid choices, cancellation and a second language.

## Driver-relative steering and chase view

**VERIFIED (remake, installed Barcelona grid).** In the renderer, the chase-camera right vector is forward crossed with world up. Positive vehicle yaw rotates toward the opposite side. The installed race preview converts rightward player input to negative simulation yaw, and turns the camera by the vehicle's heading change at each step. User-supplied orbit offsets are preserved. The generic free-camera diagnostic keeps its original convention.

An installed regression measures actual movement against the initial screen-right vector for both steering directions. It also checks a manually offset chase camera and a complete stop. A separate calibrated-input test completes all three Barcelona laps in 22,807 ticks. These are remake controls and camera behavior. Original camera tuning and physical wheel response remain open.

## Installed preview car

The following Skyline measurement records the first installed-body diagnostic. For the current race build, see [roster models and materials](PHASE2_VIEWER.md#close-car-detail-and-uncapped-native-presentation).

**VERIFIED (private archive, export and frame comparison).** Native race starts load the Nissan Skyline R34 Z-Tune body from the installed vehicle archive. The runtime and diagnostic OBJ exporter share the same candidate element transforms. The installed entry produces 406,507 transformed vertices and 130,801 triangles, with 14 skipped meshes. Its OBJ export matched the previously validated private export byte for byte. At the Barcelona starting grid, the 640 × 400 native frame and the OBJ-based frame were also byte-identical.

That diagnostic used an untextured blue body and generic handling. The current launcher selects a stock Focus RS and the race accepts a vehicle through `--race-car`.

## Timed Checkpoint preview

**VERIFIED (installed event tables and remake tests).** The ten Checkpoint definitions supply separate Easy, Medium and Hard starting times, Stopwatch increments, numbered awards and medal thresholds. In the race preview the clock runs while driving, freezes on pause or finish, and ends the event at zero. A Stopwatch extends the race clock immediately and leaves all three combat slots free. The HUD shows the remaining seconds. Practice disables the deadline.

**VERIFIED (original volume builder and installed event arrays).** The original builder composes the actor and box transforms, halves each stored size and adds the three transformed half-axes to the translation. The source translation is a corner. In the nine multi-lap Checkpoint definitions, the number of time awards equals the number of timing regions multiplied by the lap count. The preview cycles the ordered regions against the complete award list, including start-area bonuses on later laps. Mount Haruna is a sprint with thirteen regions and thirteen entries, including a gap in the serialized region numbers.

**VERIFIED (Observatory timing regions).** The second Observatory layout's grid faces the increasing Logic strip (horizontal direction dot product 0.99). From the grid, the four authored regions are named Zone0, Zone1, Zone2 and Zone3 in travel order, but their stored reference numbers are 0, 3, 2 and 1. Sorting by reference number withheld the first driven bonus. The preview orders regions by forward route geometry from the start region. A normal Easy drive now collects its first two-second gate award. With pickup-lane steering, the driver now finishes this event with 11.1 seconds left. The original runtime dispatch order has not been measured.

**VERIFIED (all ten Easy deadlines).** The software driver starts at each event's stored grid, steers into the pickup lanes and timing gates, and fires collected Nitro on straights. It finished all ten installed Checkpoint events before time expired with five golds, two silvers and three bronzes. The same driver also completed six of ten Medium events and five of ten Hard events. The remaining attempts expired on the installed clocks. All runs used the original award tables and deadlines. Mount Haruna finished with 3.7 seconds left, and Long Beach Docks T3E5 finished with 5.8 seconds left after the driver steered into its offset first gate.

**VERIFIED (Observatory driving-line control).** In T6E0 the Logic strip guides the car into a gap in the decoded ground near the second timed gate. The same vehicle and clock finished from the grid on the original MainLoop driving line, collecting 61 Stopwatches over two laps and finishing with 6.4 seconds left. The second attempt uses the nearest decoded ground to the Main height bracket midpoint for route planning. Actual player motion and contacts still run through the normal simulation. This establishes a drivable path through this event. Road mesh coverage and original handling remain open.

**HYPOTHESIS (handling and original parity).** The solo Checkpoint preview speed ceiling is 49.8 course units per second. In the original Barcelona capture, 34,922 moving opponent sample intervals gave a median of 42.44 and a 90th percentile of 49.8. These use horizontal and vertical displacement divided by sample wall time and exclude nonmoving, cross-lap and discontinuous samples. This supplies a measured road-racing pace for the generic preview car. The original Checkpoint car's performance, body-volume contact, tie resolution and medal presentation remain open.

## Street Race placing preview

**VERIFIED (remake).** Relative position uses the grid and signed progress along the grounded route strip. Moving backwards reduces progress. On a loop the grid can straddle the strip seam. The window title reports the player's position in a field of two or more. At finish, Street Race events with one unconditional placing target use the installed evaluator for the selected difficulty and report whether the player met it. Practice omits the difficulty objective. Complex rules and career rewards remain open.

**HYPOTHESIS.** Nearest-segment progress and tie handling are preview rules. The original game's live classification, shortcut recovery and finish-line tie-breaks still require comparison. The installed three-lap Barcelona combat test checks agreement between the reported position and the Medium objective.

## Destruction score attacks

**VERIFIED (PC installation, independent schema reader and native tests).** Thirteen zero-lap career events reference 92 ordered waves. The four target slots per wave include 235 cars and 133 empty slots. All seven formation types are present. The game-mode database supplies hit points for scoring (one per hit), wreck rewards by target tier (2, 5, 9 and 2), and caps of two simultaneous waves and 19 active targets. The events themselves supply wave separation, removal distance behind the player, time per wreck, starting clocks and medal thresholds. Brighton's Medium starts at 45 seconds and awards bronze, silver and gold at 20, 40 and 80 points.

**VERIFIED (remake).** All 13 events launch through the normal race loader. The score clock counts down while playing. Bolts damage moving targets, and a damaging hit scores once per projectile. A wreck also earns the target-tier wreck award and time bonus. Empty slots stay empty. Cleared waves allow the next authored formation to enter. Running out of time finishes the score attack. Practice keeps scoring with an open clock. The picker now lists all 63 installed career events. A software driver started Easy Brighton at its authored grid, collected six Bolt pickups, fired fourteen individual rounds, destroyed five targets and finished with 15 points and bronze.

**HYPOTHESIS.** Formation offsets, the number of Bolt impacts needed per target tier, repeating waves, same-hit score addition, target speed and the use of straight-line cutoff distances are preview behavior. Original target vehicle meshes, AI defensive perks, branching-route population, and the generic event time limit's interaction with wreck bonuses require separate evidence. Career Lights and persistent progression are open.

## Destruction target vehicles

**VERIFIED (PC event and archive data).** Each of the 13 Destruction event modes has four named target vehicle references. Following each non-null reference through FinalRaceBook to Amax gives Ford Focus RS Stock, Nissan Navara Rat, Hummer H2 OffRoad and Corvette ZR1 Stock in tier order. T5E1 has no fourth reference. An independent decoded-file inspection verified all 52 slots.

**VERIFIED (installed Brighton first wave).** T1E2 starts with three first-tier Focus targets and one empty slot. The stored formation is Arrow and the separation value is 150 course units. The actual lateral offsets and the time the targets enter view still require a live comparison.

**VERIFIED (remake).** Installed event tests check these assignments and load the selected model geometry from the original archive. Race rendering applies it at each live target's position and heading. The existing preview tier tints remain in use. **UNKNOWN:** original materials, target damage appearance, level-of-detail selection and frame-matched placement.

## Destruction score Lights

**VERIFIED (installed Destruction tutorial and UI bundle).** The Points display has five slots. At 20 points it shows three bronze Lights, at 40 four blue Lights, and at 80 five gold Lights. Unfilled slots use a dark version of the same symbol. The common UI bundle contains all four sprites in its 1024-by-64 Lights texture.

**VERIFIED (remake).** Timed Destruction uses each event's selected difficulty thresholds. A Brighton Medium HUD test compares a pixel in every slot against independently decoded atlas colors on each side of the three score thresholds. Practice has an open clock and no score award display. Saving career Lights, layout parity and the animated award transition remain **UNKNOWN**.

## Score-attack and checkpoint clocks

**VERIFIED (installed English help and event settings).** Destruction wrecks award time until the player earns five event Lights. Scoring continues beyond that target. The Checkpoint clock turns red with less than ten seconds left to reach the next gate.

**VERIFIED (remake).** On Medium Brighton, wrecking a first-tier target while below the top score target can add three seconds. After reaching 80 points, wrecking another still adds points and the timer continues to count down. In the installed T8E3 Checkpoint event, the HUD switches to its warning color below ten seconds and returns to its usual color when a Stopwatch raises it above ten.

**HYPOTHESIS.** A wreck that crosses the five-Light threshold gets its final time award based on the score before that hit. The installed help does not specify the order on the crossing hit. The exact warning shade and animation also require original footage.
