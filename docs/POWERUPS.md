# Power-up research ledger

**SOURCED (official PC manual, S09).** Blur has eight combat power-ups. The table summarizes their roles and the original gameplay measurements still needed. The installed-data and replay results below give the values already recovered.

| Power-up | Verified/sourced behavior | Unknown measurements |
| --- | --- | --- |
| Shock | **SOURCED:** launches three slowing domes ahead of the pack. | Placement logic, radius, lifetime, slow curve, damage, owner interaction. |
| Shunt | **SOURCED:** homing attack that flips cars; alternate fire launches straight backward. | Guidance, speed, damage, impulse, counter windows. |
| Barge | **SOURCED:** close-range radial knockback. | Radius, falloff, damage, impulse, attack cancellation. |
| Mine | **SOURCED:** rear drop spins targets; alternate fire throws forward. | Arm time, lifetime, trigger radius, damage, trajectory. |
| Bolt | **SOURCED:** three rounds nudge targets; may fire backward. | Projectile speed, spread, damage, impulse, cadence. |
| Nitro | **SOURCED:** speed burst; reverse fire acts as airbrake then redirecting boost. | Force/torque curves, duration, traction interaction. |
| Shield | **SOURCED:** protects from power-up impacts and collision damage. | Duration, absorption rules, stacking, residual impulse. |
| Repair | **SOURCED:** repairs damage. | Health amount, timing, critical-state behavior. |

## Track pickup artwork

**VERIFIED (decoded top mip of each installed pickup model).** All eight combat symbols and the separate Stopwatch use 256 × 256 textures. The driving view reads the full top mip, uses the icon’s red and alpha channels for opacity, and takes its tint from the linked light. The current pickup texture has only that level in the renderer. How the original filters the icon at distance remains **UNKNOWN**. A Bolt has three chevrons. These measurements describe the symbol seen before collection.

**UNKNOWN.** The brightness and spread of the halo, the animation cycle up close and its fade during collection still need a matched moving comparison. Fired projectile bodies, impact effects and HUD slots have separate checks below. [Capture conditions](CAPTURE_CHECKLIST.md#image-diff-shots).


## Mine and Shunt in flight

**VERIFIED (installed data and remake race tests).** The two directional Mine and Shunt configurations supply visual models through their installed effect records. The driving view renders the linked geometry for dropped and thrown Mines and both Shunt directions. Shader animation and the match against original footage remain **UNKNOWN**.

## Stock vehicle health and recovery

**VERIFIED (installed PC data).** The system root in RLDatabase links to DamageSystem and its active DamageParameters record. VehicleHealthGroups supplies base values of 500, 600, 700 and 800. The stock Nissan Skyline R34 Z-Tune in Amax selects the 500 group. The linked wreck reset timer is 3.5 seconds. Repair supplies 400 health and a normal Bolt carries 50 damage.

**VERIFIED (remake tests).** The installed race entry point starts the Skyline at 500. Firing Repair from 50 gives 450, and a second Repair tops out at 500. A combat test fires ten 50-damage Bolts at an unshielded 500-health car, checks depletion after each impact, and checks recovery on either side of the configured delay.

**UNKNOWN.** Original gameplay timing, save upgrades, target overrides and the health of each opponent in a live race require comparison. Generic rivals still use preview health.

## Playable combat preview, 2026-11-29

**VERIFIED (archive joins and independent decoded-file census).** Across 86 event definitions the actor-list join resolves 3,859 event-associated placements. Of these, 3,637 refer to the eight combat items and 222 refer to Stopwatch. Event references can reuse the same actor list. Barcelona Speedway has 29 combat pickups covering all eight types. The runtime uses the placement matrix, referenced pickup type, activation fields and per-placement timer override. Installed type records link through normal and reverse levels to concrete balancing data.

**VERIFIED (remake).** Collection sweeps the driven segment, checks height, shares pickup availability among cars and preserves a full inventory. Brake/reverse Nitro delays the boost. A Bolt pickup supplies three individually fired rounds. Forward Shunt tracks a rival and backward Shunt travels straight. Barge displaces nearby racers, Mine spins a target, Shock creates three slowing fields, Shield prevents combat damage, and Repair restores health. The fixed-step state owns timers, health, rivals, active effects and the inventory, so a grid restart restores them together. The installed Barcelona driving regression collects and fires Nitro without granting it through test code.

**HYPOTHESIS (preview tuning).** Radius, directional Bolt speeds, damage, Repair amount, Shield lifetime and other available magnitudes come from the installed definitions. The default respawn interval currently uses the global pickup deactivation time. Numerical timing in the original game has not been measured. Rival driving, targeting, homing response, health cap, the thrown Mine trajectory, impact displacement, rendering and recovery are preview implementations. The local combat regression exercises these interactions with deterministic test fixtures. Original effect graphics, sounds, opponent behavior and timing parity remain **UNKNOWN**.

**VERIFIED (installed Barcelona combat drive).** Starting at numbered grid 19 with 19 opponents, the software driver completed three laps, collected and fired nine items, and landed four damaging hits. It followed the course, steered toward pickup lanes and waited for targets. Rival path elevation now follows the decoded drivable surface from the start grid. The Logic strip's marker height placed rivals far above the Barcelona road.

**SOURCED (PC manual, S09) and VERIFIED (remake regression).** A flashing warning appears when a rival Shunt locks onto the player. A player's own shot and an unguided backward Shunt leave the warning inactive. A shielded impact ends the threat without losing health. The warning's color and cadence are preview choices.

**VERIFIED (remake simulation).** Shock selects the racer furthest along the course, including the shooter when leading. Its three fields follow bends and elevation changes ahead of that car. A regression places the leading car before an uphill corner and checks the middle field beyond the bend. Forward and reverse crossings of the route seam preserve race order. **HYPOTHESIS.** The preview's segment projection, lane spacing and distances ahead have not been measured in the original game.

**VERIFIED (installed English help and remake contact tests).** The game describes using Barge, Bolt or Shunt to clear Mines and using offensive power-ups to intercept incoming attacks. In the remake, opposing projectiles use their relative motion for swept contact. A Barge can clear multiple threats during its active period. A defensive Bolt can cancel a homing Shunt before it reaches a car. Car hits and interceptions resolve in travel order, and cleared projectiles stop causing damage. Same-owner protection, height separation and a late countershot are tested. **HYPOTHESIS.** Exact collision volumes, equal-time priority and one-contact cancellation still need comparison with the original.

**VERIFIED (remake recovery regression).** Firing while wrecked preserves the selected item. Pickup collection resumes when health returns, and the saved item can then be fired. Original recovery timing remains **UNKNOWN**.

**VERIFIED (installed common, multiplayer and help localization, inventory regression and Easy Brighton drive).** The default Bolt grants three individually aimed rounds. The game separately describes simultaneous discharge as a multiplayer mod. Each fire press in the remake uses one round in the selected slot. Cycling preserves that slot's remaining ammunition, dropping removes it, and the next shot can be aimed front or rear. The same inventory rule applies to rivals. The Brighton driver collected six pickups, fired fourteen individual rounds, scored five hits and five wrecks, and earned bronze with 15 points. The mod, exact fire cadence and special three-hit reaction remain open.

**VERIFIED (eight grid-to-finish races).** On Barcelona Speedway the test driver steers through the authored pickup lane for each of the eight power-ups. All eight runs start at grid zero with nineteen opponents and finish all three laps. The tests observe a successful player fire request and its projectile, field, defensive timer, boost or Repair activation. These races use the normal steering, throttle, brake and item commands.

**VERIFIED (source model links, texture decode and race capture).** The race loads the installed animated mesh and light referenced by each combat pickup and the Stopwatch. Each of the nine models has a distinct non-inverse icon texture. Bolt resolves to XPPickup and its image shows three chevrons. In the Barcelona capture the Bolt's luminous symbol appears on track, partly hidden behind an opponent. The renderer checks depth against road, scenery and cars and preserves transparent texels.

**HYPOTHESIS (appearance).** The preview draws the decoded icon facing the camera, converts grayscale intensity into transparency and tints it with the pickup light colour. Width and centre height come from each decoded model. The combat quads measure 2.494 units across and the Stopwatch measures 3.118. Original animated cycles, distortion, light levels and exact compositing remain unverified.

**VERIFIED (moving-car collision tests).** Effect contact compares car and projectile movement across the same simulation interval. A fast car crossing an armed Mine between position samples takes damage. A car passing on another deck or in a separate lane stays clear. A Bolt already moving away at the car's speed preserves the gap. These tests describe remake contact behavior. Original damage volumes and vehicle body shape remain open.

## Bolt projectile geometry

**VERIFIED (PC pickup definitions and original Destruction tutorial film).** Both directions select the same projectile body and light. Each directional PickupLevel leads through its blindfire projectile entry and global SpecialFX to the animated mesh and light components. The body resolves inside the user's root archive. The tutorial shows a violet projectile effect during a Destruction attack.

**VERIFIED (remake).** A Brighton regression fires one Bolt in each direction and advances the normal race simulation until visible. It checks the submitted body triangles, tint and world-space transform against the installed model. Both variants share their decoded mesh where their definitions match.

**UNKNOWN.** The original animation, flare, particles, trail, firing height and shaded appearance require further comparison. The preview uses the existing light-color conversion for its untextured mesh.

## Bolt body hits and shield blocks

**VERIFIED (installed pickup definitions).** Both firing directions attach the global hit effect to the target car. An unshielded hit selects two mesh components with a two-second intro. A shield block selects a different mesh with a one-second intro. The components also reference animation data.

**VERIFIED (remake).** A Brighton test places a stationary opponent ahead of or behind the starting car and fires through the race controls. It checks the submitted triangle count against the installed body or shield files and verifies the world transform in all four cases. A simulation test covers attachment to a moving target, expiry and retaining the wreck position after slot reuse.

**UNKNOWN.** The preview draws static geometry during the configured intro. Animation phase, particles, material blending and the exact live appearance still need comparison with gameplay.

## Bolt height over the course

**VERIFIED (installed PC balancing data).** The normal and reverse Bolt definitions each specify a clearance of 0.30 in course coordinates. The race loads this value independently for each direction.

**VERIFIED (remake).** Launch and subsequent fixed ticks query the same indexed road surface as the race car. Rendering and swept contacts use the projectile's resulting world position. A two-deck ramp regression checks hits on the same deck and a miss on a lower deck. The Brighton test checks forward and reverse clearance against the installed surface.

**HYPOTHESIS.** Following the nearest road to the previous ground height is the preview's surface-selection rule. A step with no road sample preserves the previous height. Airborne travel, discontinuities and the original fall-rate calculation remain unverified.
