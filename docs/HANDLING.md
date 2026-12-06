# Handling research ledger

**Phase 4 remains open.** Three stock cars have original driving comparisons. The Focus downhill spin still misses by 7.31 m path RMS. The Camaro’s final recovery exceeds its 2 m target. The Defender’s filmed Amboy landing measures 0.20 m vertical RMS, with a second crest still differing by 0.61 m. All 80 named cars have a five-minute remake top-speed result. Their original terminal speeds remain **UNKNOWN**. [Focus turns](#focus-steering-and-tyre-contact-on-barcelona-oval), [Camaro recovery](#stock-camaro-on-barcelona-oval), [Defender jump](#defender-svx-on-the-amboy-ramp) and [top-speed evidence](#sustained-top-speed).

## Player speed and fixed-wall checks

**VERIFIED by replaying the recorded original controls.** Stock cars use their installed profiles, the measured starting pose and Barcelona Oval 2 road and walls. Speed is measured from chassis movement. The table gives root-mean-square speed error over each full interval.

| Car | Original time interval | Speed error |
| --- | --- | --- |
| Focus RS | 37.28–46.60 s | 2.24 mph |
| Defender SVX | 53.35–58.85 s | 1.25 mph |
| Camaro | 52.40–58.04 s | 1.80 mph |

**VERIFIED by original Focus wall replays.** With common city walls and the active layout loaded, the scrape registers at 29.83 s with 0.76 m path RMS. The direct hit registers at 36.78 s with 0.51 m path RMS. Both meet the original contact timing gate of 50 ms.

**VERIFIED in the remake only.** On level ground, the stock Viper reaches 60 mph in 4.62 s and 112.4 mph at 10 s at full throttle. **UNKNOWN** how closely that matches the original Viper. The saved Tokyo frames show a different vehicle. The three recorded player profiles give no basis for a roster-wide speed adjustment. AI pacing is a separate open comparison.

## Focus steering and tyre contact on Barcelona Oval

**VERIFIED from the installed model and the playable race.** The stock Focus model origin is at wheel-hub height. The tyre tread extends 0.3391 m below it. The launcher used the road surface as the model origin, burying the lower halves of the wheels. The renderer now places the tread plane on the road and respects the measured bank and grade. At the Barcelona grid all four contact-height errors round to 0.0000 m. Two stationary side views at the same chassis pose show the tyre, rim and brake assembly turning together. The GPU and software paths use the same local hub and left/right steering angles.

**VERIFIED by replaying the new original Focus recording.** The log spans 65.3 seconds and contains 9,980 polls, including steering input, actual joint angle, joint rate, chassis pose and brake state. The comparisons below sample once every 20 ms, starting both cars at the observed pose and replaying the keyboard inputs. The simulation computes its own speed, steering and yaw after the start. The front and rear axle positions are reconstructed from each chassis transform using the installed 2.787 m wheelbase.

| Section in original recording | Central wheel RMS | Chassis path RMS | Front axle path RMS | Rear axle path RMS |
| --- | ---: | ---: | ---: | ---: |
| 46.40–47.90 s, turn under braking | 1.36° | 0.18 m | 0.20 m | 0.20 m |
| 46.40–49.50 s, same brake plus low-speed countersteer and release | 1.96° | 0.44 m | 0.46 m | 0.44 m |
| 49.60–53.35 s, powered right-left sequence | 1.68° | 0.57 m | 0.58 m | 0.56 m |

The powered sequence contributed chassis-path calibration. The braking maneuver was reserved for checking the fit. On three measurable releases in the powered sequence, the original first entered ±2° after 180, 120 and 100 ms. The remake took 240, 140 and 140 ms. The remaining release was interrupted by a new press before either car reached that band. **VERIFIED on earlier recordings:** the linked turns give 1.17 m path RMS, the coast 0.26 m, the two wall contacts 0.77 and 0.51 m, and the downhill spin 7.31 m. The 38.90–44.30 s section of the new recording still gives 2.65 m path and 6.57° heading RMS.

**HYPOTHESIS checked against wheel and chassis traces.** The Focus advances a steering angle and angular rate each physics tick. Grip steering uses that angle, with a speed-dependent limit, a measured release response, and reduced available longitudinal braking force during a turn. In slow, rolling turns the front axle follows the wheel direction and the rear tyres roll along their heading. Between 57.50 and 59.10 s the original yaw rate agrees with the rolling-wheel prediction to 0.087 rad/s RMS when supplied with its recorded forward speed and wheel angle. Road-speed cornering and handbrake slip still use effective tyre responses. The complete original steering actuator and four independent tyre forces remain **UNKNOWN**.

The Camaro and Defender use their own handling profiles to animate the steered wheels. Installed-model tests verify both front mesh bindings and inside/outside steering on all three cars. Original wheel-angle telemetry is verified for the stock Focus only. Set `BLUR_FOCUS_STEERING_TRACE`, `BLUR_INSTALL_PATH` and `BLUR_REPLAY_EXE` to rerun the angle, release and axle-path comparisons in `tools/trace-diff/test_focus_road.py`.

## Original Focus steering calculations

**VERIFIED by inspecting the car record, following the original physics update and running isolated numerical comparisons.** The installed stock Focus has twelve steering fields. The executable registers its native car record, looks up the chosen dynamics by name, and keeps that record on the vehicle. Its native field layout differs from the packed archive layout. The table follows the live record pointer into the calculations. The `car-dynamics` inspector prints all twelve authored values for a selected car.

| Setting | Stock Focus | Use traced in the Windows executable |
| --- | ---: | --- |
| `steerLimit` | 1 | Caps the positive and negative requested angles. Both bounds start at full lock when forward speed is nonpositive. |
| `ackerman` | 1 | Scales front track width when calculating separate inside and outside wheel angles. The correction fades between 5 and 10 m/s. |
| `steerSmoothTime` | 0.11 | Sets exponential smoothing time for signed-square input. The denominator includes another 0.001 s. |
| `steerDirect` | 1.165 | Scales the angle allowance from front tyre slip, the direct steering demand and the low-speed spring term. |
| `steerDamping` | 0.1351 | Multiplies the clamped steering-joint rate. The force update subtracts this contribution. |
| `reverseSteerDamping` | 1 | Replaces forward damping at signed speed of −1 m/s or below in the direction-sensitive branch. A separate mode selects forward damping. |
| `steerSpringDrift` | 1 | Multiplies the clamped difference between current wheel angle and requested angle, after division by the tyre slip scale. |
| `steerSpringCentre` | 1 | **UNKNOWN in operation.** Metadata declares the value. The traced input, angle-bound, wheel geometry and force routines contained no identified read. |
| `steerSpringLowSpeed` | 0.75 | Scales current wheel angle with direct gain. The ordinary forward branch blends this contribution with the drift spring as speed rises to 10 m/s. |
| `slideRecovery` | 1 | Sets the lower bound of the multiplier used to construct the two slip-dependent steering limits. At the Focus value the multiplier is one. |
| `antiflick` | 1.45 | Scales a corrective steering force when yaw in the requested direction exceeds an allowance. Its speed multiplier ramps from zero at 10 m/s to one at 14 m/s. |
| `antiflickThreshold` | 0 | Scales that allowance by one plus the setting. The correction also uses a per-car runtime multiplier. |

**VERIFIED by isolated execution.** Original instruction ranges agreed within 0.00001 on 90 input-filter, 20 brake-and-steer, 72 angle-bound, 40 wheel geometry, 144 joint-force and 12 directional damping cases. These checks supplied the intermediate values needed by each routine. A 0.25 steering input from rest produced 0.010305 after 20 ms. Full filtered braking and steering together give a steering demand of about 0.7071. On the Focus, a 0.7 rad central angle at 1 m/s gives about 0.59556 and 0.83867 rad at the two front wheels.

**Playable implementation.** The stock Focus uses the original input filter, the joint calculation's brake-and-steer projection and the front-wheel angle correction in its sliding-tyre calculation. The launcher obtains the smoothing times, wheelbase and effective track width from the installed profile. **HYPOTHESIS checked by replay.** The chassis still uses an effective tyre response. Its residual reduction in yaw under braking was adjusted after adding the original brake-and-steer projection. Applying the traced angle bounds directly as wheel angles increased powered handbrake heading error from 4.69° to 23.73°. Applying the direct actuator gain to chassis steering also increased the linked-turn path error from 1.01 to 2.92 m. Both experiments were discarded. The subsequent live wheel-angle comparison is recorded above.

**VERIFIED against recorded Barcelona inputs.** Each column measures RMS error against original chassis position and heading, starting both releases at the same recorded pose.

| Focus maneuver | Earlier path (m) | Updated path (m) | Earlier heading (°) | Updated heading (°) |
| --- | ---: | ---: | ---: | ---: |
| Brake while turning | 2.105 | 2.077 | 5.356 | 5.315 |
| Linked turns under power | 1.012 | 1.008 | 3.003 | 3.015 |
| Powered handbrake and countersteer | 1.592 | 1.595 | 4.688 | 4.696 |
| Fast downhill spin | 8.113 | 8.107 | 5.828 | 5.836 |
| Separate traffic recording, 25.00–28.95 s, no nearby rival sampled | 1.096 | 1.101 | 1.410 | 1.467 |
| Same recording, 44.05–47.50 s, no nearby rival sampled | 0.781 | 0.779 | 0.736 | 0.743 |

The saved recordings used in this table contain keys and chassis poses. The later stock Focus recording above pairs these channels with raw steering, filtered inputs, steering bounds, front-wheel angle and joint rate. Full-corner and spin parity remain **UNKNOWN**.

## Input timing in the playable race

**VERIFIED with Windows keyboard messages.** A test holds Q for 70 ms, releases it, waits 40 ms, then lets the game window process both messages. Polling the final key state misses the entire press. The playable race now uses the event timestamps to apply driving inputs to the corresponding 20 ms physics ticks. A steering tap shorter than a tick drives one tick. A separate regression checks a quick change from right to left during one slow frame. These checks cover keyboard input on Windows.

**VERIFIED against two original Focus recordings.** Across 23 steering presses in five Barcelona sections, the median absolute difference in heading change was 0.44° at 120 ms, 0.81° at 200 ms and 1.19° at 300 ms. Some simulated turns rotated faster than their recorded counterparts. These comparisons use recorded inputs and chassis poses. They establish neither physical device latency nor camera response through a full corner.

**VERIFIED in the native 1080p Barcelona benchmark.** The renderer now acquires the display image before polling controls and requests a maximum of one queued frame. On the RTX 3050 Laptop GPU the 240-frame comparison measured 47.6 FPS before and 48.6 FPS after. The 360-frame comparison measured 50.7 and 52.5 FPS, with 95th-percentile frame times of 30.77 and 26.83 ms. All frames used the native GPU presentation path. Occasional long frames persisted. Timing from a physical input to its first visible pixel remains **UNKNOWN**.

## Playable Focus RS on Barcelona Oval

**VERIFIED in the launcher and installed race.** Option 1 loads the stock green Focus. Races now start with the original PC bindings. Q accelerates, A brakes, the side arrows steer and Down operates the handbrake. F2 selects arrow pedals. A headless test enters that race and drives with the same keyboard sampling, driver commands, gearbox and camera update used by the window.

**VERIFIED by replaying the original Focus inputs.** Both builds below replay identical start poses and inputs with the Barcelona barriers enabled. The updated Focus samples the installed road gradient and banking. The path and heading columns report RMS errors against the original. The straight launch and stop check on level ground remains within its gate at 0.192 m RMS, with a final speed of zero.

| Original maneuver | Previous path (m) | Current path (m) | Previous heading (°) | Current heading (°) |
| --- | ---: | ---: | ---: | ---: |
| Lift off and coast | 2.91 | 0.26 | 0.16 | 0.11 |
| Brake while turning | 2.84 | 2.10 | 13.88 | 5.36 |
| Linked steering under power | 0.65 | 1.01 | 3.22 | 3.00 |
| Uphill steering under power | 6.22 | 3.87 | 4.89 | 5.21 |
| Powered handbrake and countersteer | 3.20 | 1.59 | 4.35 | 4.69 |
| Unpowered handbrake and countersteer | 0.61 | 0.90 | 4.36 | 3.80 |
| Fast downhill spin | 9.67 | 8.11 | 8.36 | 5.83 |

**HYPOTHESIS tested by replay.** Under braking, the Focus turns less for a given steering input. The fitted response also uses rear grip during handbraking, lateral scrub and weaker deceleration after lifting at low speed. Cross-slope acceleration contributes to the yaw response. The high-speed spin, the first powered handbrake recovery and the uphill steering section still exceed the 2 m path target. Several shorter steering windows traded path error for heading accuracy. The recordings cover digital inputs. Physical wheel feel and force feedback remain unverified.

**VERIFIED by installed camera records and original frames.** Every inspected vehicle resolves a chase camera with a `BehindSpring` of 3 and an `AngularLimit` of 120°. The Focus stays at the same orientation during 13 timed observations while the original view's yaw offset falls from 0.258° to 0.100° in 0.367 s. **HYPOTHESIS** A first-order response using that spring gives 0.013° RMS over those observations. Holding the initial offset gives 0.104°. The playable chase view now eases behind the car each physics tick using the selected vehicle's spring and limit. Fast camera swings, changes in field of view and perceived speed still need moving-camera comparisons.

**VERIFIED by the virtual calibrated-pedal grid test.** Before this change the default Skyline stayed stationary at half accelerator. For the shared powertrain and stock Focus, closed-throttle road resistance now transitions as drive takes up near rest. The two original straight tests still pass. This check uses the Windows input mapping with synthetic pedal readings.

## Stock Camaro on Barcelona Oval

**VERIFIED by the driver's identification, the installed roster and the December 4 recording.** The driver identified the car as a Camaro. At rest the recorded chassis sits 0.326 m above the road, matching the stock Camaro's tyre radius. The other installed Camaro profiles use larger tyres. This comparison selects `chevrolet_camaro_stock`, which uses the 1,462 kg, rear-driven `Chevrolet_Camaro_StockE3` dynamics and a 2.895 m wheelbase.

**VERIFIED by replaying the recorded inputs on Barcelona Oval 2.** Both releases used the same original start pose, 20 ms simulation steps, road banking, grade and barriers. Each row starts one replay. The last row carries the car, gearbox and tyre state continuously through the launch, uphill stop, rollback, second launch, three handbrake pulls and the following recovery. Path errors are horizontal RMS differences in metres. Heading and travel speed are RMS differences over the same interval.

| Original interval (s) | Maneuver | Previous path (m) | Current path (m) | Current heading (°) | Current speed (m/s) |
| --- | --- | ---: | ---: | ---: | ---: |
| 45.40–49.00 | Two crawling steering pulses | 3.29 | 1.16 | 2.42 | 0.61 |
| 52.40–58.04 | Standing launch | 4.77 | 1.08 | 0.38 | 0.81 |
| 66.08–69.00 | Uphill braking from about 112 mph | 3.31 | 1.41 | 2.63 | 1.03 |
| 71.44–74.62 | Rolling steering changes | 4.86 | 1.39 | 1.94 | 0.76 |
| 75.38–79.48 | Three linked handbrake pulls | 11.91 | 1.92 | 2.84 | 1.24 |
| 69.00–79.48 | Relaunch through the third release | 13.19 | 1.94 | 3.47 | 1.08 |
| 79.50–83.00 | Recovery started in motion | 8.23 | 2.69 | 2.87 | 1.60 |
| 52.40–83.00 | Continuous 30.6 s drive | 22.90 | 1.96 | 2.73 | 1.23 |

**VERIFIED by horizontal displacement and a centred 0.24 s speed measurement.** From the throttle edge the first 50 mph crossing takes about 3.33 s in the recording and 3.51 s in the remake. During the uphill stop Blur first crosses below 1 mph at 68.74 s and the remake at 68.72 s. Displacement from the brake edge to that crossing is 58.69 m in Blur and 58.01 m in the remake. The previous continuous replay hit a barrier at 61.26 s. The updated simulation clears every barrier in the table.

**HYPOTHESIS checked by the opt-in Camaro replay tests.** The installed engine curve, individual ratios, driven axle and clutch timings supply the powertrain. The fitted coefficients describe effective wheel force, the automatic shift point, pedal response, speed-dependent steering lock and separate front and rear grip while sliding. Steering at crawling speed uses the second pulse for calibration. The first pulse, checked separately, gives 0.53 m path and 2.14° heading RMS. The final 3.5 s of recovery were also excluded from fitting. Gear selection and tyre forces are inferred from chassis motion.

**VERIFIED by a separate score for the recovery interval.** With the speed-dependent steering curve fitted through the fast sweep, the full drive meets the 2 m path goal. The same build scores 2.21 m when measuring only the last 3.5 s of that continuous drive. Restarting in motion at the beginning of those 3.5 s gives 2.69 m. Neither score meets the section goal.

**UNKNOWN.** The other Camaro variants, manual shift timing and independent drives still need separate comparisons. The opt-in tests distinguish regression limits from the handling parity targets.

## Defender SVX on the Amboy ramp

**VERIFIED by the original December 3 Defender recording and installed collision mesh.** The car crosses an upward deck in the second route section of `usa_amboy_1`. Its group mask is 383. At the final fresh pose on the climb, the deck sits about 1.35 m above the city road, the chassis pitches up 14.1°, and recent positions give about 8 m/s upward velocity. The chassis transform then repeats for 1.693 s. The first fresh returning pose is about 8 cm below the usual chassis clearance. Compression reaches about 17 cm shortly afterward. Input sampling continued through the gap.

**VERIFIED by the December 4 video and its own trace.** The second pass used the same route and ramp on a different line. The HUD shows 96 mph on approach and about 90 mph at release. The rear tyres leave the deck around 3.1 s in the trimmed video. By 4.712 s landing dust appears, the HUD speed drops and the fan counter increases. The chase view and repeated frames bracket departure at 2.987–3.137 s and touchdown at 4.637–4.749 s. These bounds give 1.50–1.76 s in the air. In this pass the recorded transform holds from 74.758 to 76.449 s. Video and telemetry use separate clocks.

**HYPOTHESIS tested by fixed-step replay.** Front and rear axles query the reachable road and route deck. Each player car supplies its own wheelbase, rolling radius and axle travel. The Defender has 0.145 m of compression and extension travel at each axle. The support force on the inclined deck also changes longitudinal speed. Both axle loads contribute, with an adjustment for the city road grade on cars that already simulate it. A scripted sweep tested effective gravity from 10.49 through 10.81 m/s² in increments of 0.02. Of the candidates that passed both filmed-speed initializations and all three previous Amboy tests, 10.65 minimized the filmed landing's chassis-height RMS. The same constant runs on every tick.

**VERIFIED by replay of original buttons in the playable simulation.** The filmed replay starts at trace time 74.24 s. Fitting horizontal motion to distinct chassis positions within 0.20 s either side gives about 95 mph on approach. The previous two-endpoint estimate gave about 98 mph. Both builds below use the same fitted entry speed. Pose RMS uses only distinct observations. Returning samples cover 76.449–76.613 s.

| Filmed pass | Previous build | Current build |
| --- | ---: | ---: |
| Takeoff speed | 93.2 mph | 89.4 mph |
| Airborne duration | 1.72 s | 1.62 s |
| Landing chassis-height RMS | 0.615 m | 0.199 m |
| Landing horizontal path RMS | 3.53 m | 0.29 m |
| Landing pitch RMS | 6.53° | 2.48° |
| Landing heading RMS | 4.58° | 4.15° |

Starting the new build at the HUD's 96 mph gives 90.5 mph at release and 1.64 s airborne. Its landing height and path RMS are 0.246 m and 1.29 m. The replay check accepts the video duration bounds, takeoff within 2 mph of 90, and landing RMS within 0.35 m vertically, 2 m horizontally and 5° on either angular axis. The filmed pass informed this calibration.

| Other observed sections | Chassis height (m RMS) | Pitch (° RMS) | Horizontal path (m RMS) | Heading (° RMS) |
| --- | ---: | ---: | ---: | ---: |
| December 3 ramp approach and climb | 0.083 | 2.11 | 0.40 | 2.19 |
| December 3 ramp landing | 0.071 | 4.27 | 2.33 | 2.02 |
| Separate road bump | 0.071 | 0.68 | 0.42 | 2.62 |
| Other crest, approach | 0.030 | 0.97 | 0.37 | 0.85 |
| Other crest, returning samples | 0.610 | 3.68 | 1.72 | 2.66 |

**UNKNOWN.** Exact tyre-contact time and apex height in metres remain unresolved. The second crest still lands high in the remake. The race enables this player suspension on Amboy route 1. Other cars can use their installed travel limits there. Their airborne response, other route decks and rival suspension require separate comparisons.

## Installed vehicle profiles

**VERIFIED (typed joins of the installed vehicle and racing physics tables, 2026-12-03).** The 81 vehicle rows contain 80 distinct variant names. Their explicit player dynamics links resolve to 61 distinct profiles. Both rows with the same variant name have identical links. Name matching alone misses boss variants. The Hummer H2 Off-Road and Drayke's version share one profile, while the race and stock Focus RS have separate profiles with masses of 1100 and 1400. The Beetle Rat has mass 700 and the Hummer H2 Off-Road has mass 2500. The optional AI dynamics link is separate. These counts include internal vehicle entries.

Run `cargo run -p blur-assets -- car-dynamics Blur --roster` to see the player profile and any AI override for each vehicle. The Ford F100 Off-Road has an authored top gear of five and six stored forward ratios. The reader preserves both values.

**Phase 4 verification scope.** Compare shared physics equations with contrasting profiles first. Variants sharing a profile can reuse its powertrain comparison. Separate body shapes, overrides and damage settings may still affect the complete vehicle. The roster supplies source parameters. The playable traffic fit below currently applies to the stock Focus player.

### Playable powertrain across profiles

**VERIFIED (installed profile sweep and playable race step).** The race resolves its player variant through the vehicle's dynamics link. All 61 distinct player profiles can be attached to the fixed-step simulation. The roster includes 3-, 5-, 6- and 7-speed variants. Paddle shifts stop at the authored top gear. An unavailable H-pattern position selects neutral. The Windows input path accepts seventh gear. Hardware testing remains open.

**HYPOTHESIS (longitudinal transfer).** Forward wheel acceleration uses the installed engine torque curve at estimated RPM, multiplied by the selected gear ratio and final drive, then divided by mass and rolling radius. The model uses the mean of the installed front and rear tyre radii. Engine RPM floors at idle for sampling. A gear supplies no drive torque above its limiter. In automatic, the model uses the greatest available forward wheel force below the limiter. This approximates a shift schedule. The limiter-derived speed is a gearing bound. Actual shift timing, clutch slip and attained top speed remain **UNKNOWN**.

Reference fitting used the stock Focus standing launch and stop, the 25.000–29.046 s rolling interval in that recording, and the 21.35–25.20 s coast before the first wall contact in the separate wall recording. The fitted launch acceleration ceiling rises from 1.889 by 3.139 per m/s, up to 6.374 m/s². Rolling resistance at closed throttle is 2.271 m/s² and quadratic drag is 0.001572 times speed squared. Full braking is 14.451 m/s² at the Focus's summed brake-force fields of 1.725. Other profiles use their own brake fields and brake smoothing time. The shared launch ceiling, tyre traction, braking scale and force transfer need independent cross-car checks. The playable stock Focus retains its earlier calibrated automatic response and uses its installed gearing for manual driving.

**VERIFIED (release executable and original Focus traces).** These results describe the shared model selected explicitly with `--profile ford_focusrs_stock`.

| Focus interval | Horizontal path or straight distance RMS (m) | Horizontal speed RMS (m/s) |
| --- | ---: | ---: |
| 459-tick standing launch and stop, calibration | 0.399 | — |
| 21.35–25.20 s coast, calibration | 0.140 | 0.369 |
| 27.90–29.25 s acceleration before the wall, outside fit | 1.046 | 0.788 |
| 51.13–52.75 s high-speed acceleration in traffic, outside fit | 2.640 | 3.294 |

Peak standing-run error is 0.939 m. The car stops within 0.061 m of the observed stopping distance. In the earlier turn recording, the 15.0–18.20 s approach holds about 17.1 m/s through much of the interval with throttle pressed. Other recordings approach the same grid locations at that speed with throttle released. The effective start-of-race input handoff remains **UNKNOWN**. That interval was excluded from powertrain fitting. The late high-speed run also remains outside the 2 m/s speed comparison target.

**VERIFIED (remake comparisons).** The Hummer H2 Off-Road and Drayke variant produce identical straight replays. The Hummer and Beetle Rat both load through Barcelona's normal race entry and accept throttle. Comparing these cars to the original requires a recording identifying the player variant. Car-specific steering, grip, wall and racer contacts, airborne behaviour and damage remain open.

## Defender SVX on Barcelona Oval

**VERIFIED, December 3.** The driver identified the Land Rover Defender SVX. The recorder captured 11,191 input and chassis samples in two continuous sections. The playable stock variant resolves to the installed four-wheel-drive profile with a mass of 1750 kg, a 2.388 m wheelbase, 0.4215 m tyre radii and 0.13 s steering smoothing. The flat brake held from 75.31 to 77.91 s. The measured horizontal speed fell from roughly 45 to 8.5 m/s with no recorded nearby rival. The low-speed relaunch began rolling backward on a downhill section. The follow-up recording below covers the missing standing launch and stop.

**HYPOTHESIS.** The shared model converts brake torque into deceleration using mass and tyre radius and scales aerodynamic drag using the installed air friction and mass. Steering authority depends on speed, wheelbase and steering limit. Both steering input and chassis yaw respond over the installed steering time. On handbrake the rear brake uses the installed force and smoothing. The front axle retains drive on front- and four-wheel-drive cars. The four-wheel-drive model assumes an equal split. The Defender's effective wheel-force multiplier of 1.206 was fitted only for this dynamics record. The original force, yaw and differential equations remain unknown.

**VERIFIED, release executable.** The same recorded inputs drive the same fixed-step race simulation. Each replay starts at the measured forward speed on a level plane with initially neutral steering and slip. Independent intervals below were excluded from tuning. Position and heading errors compare complete chassis paths. Speed uses a centred horizontal chord. All values are RMS.

| Interval (s) | Manoeuvre | Path before → after (m) | Heading after (°) | Sideslip after (°) | Speed after (m/s) |
| --- | --- | ---: | ---: | ---: | ---: |
| 75.20–77.90 | Flat braking, fit | 7.05 → 1.16 | 0.11 | 0.06 | 1.78 |
| 35.22–36.98 | Uphill braking while turning, independent | 13.51 → 1.12 | 2.17 | 1.52 | 1.48 |
| 71.18–73.75 | Rolling turn, independent | 15.87 → 1.85 | 2.44 | 2.15 | 1.26 |
| 61.55–65.35 | Linked turns, fit | 22.00 → 5.94 | 4.78 | 1.93 | 2.09 |
| 55.21–61.90 | Downhill relaunch, fit | 18.44 → 6.00 | 10.57 | 3.94 | 1.11 |
| 65.50–67.08 | First powered handbrake, fit | 34.97 → 0.33 | 1.57 | 2.36 | 1.02 |
| 66.86–68.78 | Opposite handbrake and countersteer, independent | 39.18 → 2.70 | 9.99 | 7.90 | 2.59 |

The independent rolling turn exceeds the existing 2° sideslip target by 0.15°. The second handbrake and longer linked turns also exceed their working limits. The last two handbrake replay windows overlap briefly during the release between the two distinct pulls. The first handbrake fit includes the first pull and release only. Replay initialization in a slide, road slope, and cross-session repeatability remain sources of uncertainty. See the [trace comparison instructions](../tools/trace-diff/README.md#compare-an-installed-vehicle-profile).

### Defender launch, stop and wall scrape

**VERIFIED, second original SVX recording, December 3.** This 77.23 s session contains 13,077 observations. Two throttle holds begin at 53.36 and 66.00 s. Both reach roughly 28–29 m/s by the footbrake input. The first launch starts within 0.05 m/s of rest. The second begins creeping at about 0.16 m/s after earlier brake taps, then comes to rest after the final brake release. Around 59.76 s in the first pass, the chassis turns from about 61° toward 89° without a steering input. Its centre passes within 1 m of the installed barrier. The second pass clears the barrier.

**HYPOTHESIS, automatic transmission.** The stock SVX now holds the selected gear, cuts drive during an upshift and restores it over the installed clutch smoothing interval. The two measured acceleration plateaus are close to 81.2% of limiter road speed in first and second. The installed clutch delay is 0.35 s and the smoothing interval is 0.10 s. Initial tractive acceleration is capped at 3.8 plus 5.6 times absolute speed, up to 8.15 m/s². Footbraking below the installed reverse threshold disengages drive. Reapplying throttle takes up the clutch. Gear, RPM and clutch position were not recorded. This timing fit applies to the SVX dynamics record.

**HYPOTHESIS, terrain and barriers.** Gravity projected onto the installed road triangle contributes to forward acceleration. A fitted portion of the cross-slope force changes travel heading. Reduced coasting resistance at walking speed lets the Defender roll on the bank. The route barrier sweep and normal/tangential velocity response now run for vehicles with installed handling profiles. The Defender and Focus have original wall comparisons. Their shared capsule dimensions are provisional for other body shapes.

**VERIFIED, playable release.** Before values use the preceding packaged build with its planar named-profile replay. After values use the installed Barcelona road surface and route barriers. Both consume the original button transitions on 20 ms ticks. Starting at 63.40 s includes the brake inputs before the second launch. A replay started at the throttle edge alone drops that clutch history. The launch, clutch take-up, coasting and wall responses were fitted using this session. Results on it measure calibration accuracy.

| Original interval (s) | Manoeuvre | Path RMS before → after (m) | Heading RMS after (°) | Speed RMS after (m/s) |
| --- | --- | ---: | ---: | ---: |
| 24.40–39.40 | Unpowered backward roll | 5.14 → 0.54 | 1.29 | 0.08 |
| 53.35–58.85 | Standing launch through two shifts | 2.56 → 0.23 | 0.13 | 0.56 |
| 59.42–61.15 | Scrape under braking | 3.68 → 0.34 | 4.00 | 1.06 |
| 63.40–76.98 | Second launch, brake and stop | 8.00 → 0.55 | 0.43 | 0.54 |

The second replay ends at zero speed, 0.35 m short along the initial heading and 0.69 m from the original endpoint in the horizontal plane. The short approach to the scrape contacts at 59.76 s. Replaying all the way from the first launch produces contact at 59.83 s. Isolating the second braking phase from 71.92 s gives 1.64 m RMS path error, compared with 1.49 m previously. The full-stop result includes the approach and final rollout.

The earlier downhill relaunch now measures 2.44 m path and 3.25° heading RMS with the road and barriers enabled. The first terrain-enabled replay of the opposite handbrake recovery missed by 3.55 m and 11.22°. A scan of the existing Barcelona recordings against the road mesh found sustained clearance more than 0.6 m above the segment median only during the first third of a second of race startup. A controlled jump with a visible takeoff and landing remains **UNKNOWN**.

### Defender countersteer under power

**VERIFIED, earlier Barcelona recording replayed with road banking and route walls.** During the first powered handbrake the original Defender centre passes about 1.2 m from a barrier. The opposite pull is several metres clear. After release the original continues rotating into the turn, then crosses its direction of travel as countersteer takes effect. Short replays initialized in motion use measured yaw rate and sideslip. A longer comparison keeps the state from the first pull through both releases.

**HYPOTHESIS.** Rear grip now recovers with time and sideslip. During a slide, angular acceleration responds to steering through a damped second-order equation. Speed loss depends on the square of the lateral slip fraction as the tyres recover grip. These parameters were fitted against the SVX pulls. The first-pass planar check still passes its existing limits, although its heading error rose from 1.57° to 4.75°. A world-space replay includes the nearby barrier.

| Terrain-enabled interval (s) | Path RMS before → after (m) | Heading RMS before → after (°) | Sideslip RMS before → after (°) | Speed RMS before → after (m/s) |
| --- | ---: | ---: | ---: | ---: |
| 65.50–67.08, first pull | 0.89 → 1.06 | 3.13 → 2.52 | 3.75 → 4.70 | 1.11 → 1.37 |
| 66.86–68.78, opposite pull | 3.55 → 2.53 | 11.22 → 5.71 | 7.87 → 5.27 | 2.53 → 1.98 |
| 65.50–70.35, continuous sequence | 3.35 → 2.70 | 6.26 → 6.14 | 7.42 → 6.64 | 2.72 → 1.72 |

The opposite pull still exceeds the 2 m path and 5° angular targets. A sustained drift away from barriers in another session would test generalization. The controlled jump remains the next requested original measurement.

## Phase 4 - stock Ford Focus RS

**VERIFIED (typed installation archive read, 2026-12-03).** The named `Ford_FocusRS_Stock` record is in the `RP_CarDynamics` table in `gamedata/xt/racingphysics.bin`. Reproduce the lookup with `cargo run -p blur-assets -- car-dynamics Blur ford_focusrs_stock`. The first measured longitudinal fit and its test range are below.

| Source field | Installed stock Focus value |
| --- | --- |
| Mass and front/rear wheel radius | 1400 and 0.326 / 0.326 |
| Forward gear ratios | 3.42, 2.16, 1.49, 1.11, 0.86, 0.78 |
| Final drive | 3.85 |
| Idle and limiter | 800 and 7000 RPM |
| Torque lookup | 10 samples across 0 to 7000 RPM, scale 455 |
| Front and rear brake force fields | 1.000 and 0.725 |
| Throttle and brake smoothing fields | 0.01 and 0.10 |

**VERIFIED (original Barcelona player chassis observations).** The existing 332-pose sequence starts at rest. The largest horizontal displacement divided by elapsed time over four sample intervals (about one second) is 17.34 course units/s. The trace lacks pedal samples. Which part involved braking, coasting, contact or a gear change remains **UNKNOWN**.

### First paired Barcelona drive

**VERIFIED (original-game keyboard and player chassis capture, 2026-12-03).** The 47.09 s trace contains 9,284 samples. The second launch starts from rest at 37.273 s. The player lifted and reapplied throttle, pressed the brake at 43.835 s, released it at 45.643 s, and rolled about half a metre. Horizontal displacement along the launch-to-brake direction reaches 147.799 m. The car climbs during braking and changes heading by about four degrees across the run.

**HYPOTHESIS (effective forward response).** At a 20 ms step the available drive acceleration in m/s squared is the lesser of 7.007 and `1.899 + 1.891 * abs(speed)`. Quadratic resistance is `0.002897 * speed squared`. Releasing the throttle adds 2.913 m/s squared and full braking adds 12.561 m/s squared with the installed 0.10 s smoothing value. The fit minimizes displacement and 0.2 s velocity-interval errors on the straight and the faster 25.000-29.046 s rolling window. Terminal speed from this model is an extrapolation. Top speed, reverse gear response and individual shifts require original tests. The opt-in original-trace test below falsifies the model if a qualifying repeat exceeds the thresholds.

**VERIFIED (packaged playable executable and original forward displacement).** The longitudinal gate for this capture requires RMS error at most 0.50 m, maximum error at most 1.00 m, final distance error at most 0.50 m and final speed below 0.25 m/s. These are engineering tolerances for this comparison. Repeatability across sessions remains open.

| 459 fixed steps, no time shift | Previous preview | Fitted stock Focus |
| --- | ---: | ---: |
| Forward distance after 4 s (original 45.92 m) | 63.18 m | 45.95 m |
| Distance at the stop (original 147.799 m) | 122.940 m | 147.733 m |
| RMS longitudinal error | 15.731 m | 0.191 m |
| Peak longitudinal error | 24.859 m | 0.675 m |

**VERIFIED (same original capture, held-out intervals and actual Rust replay).** In the separate 30.493-33.480 s braking turn the model ends about 4.30 m from the original in the horizontal plane. The full standing run ends 7.04 m from the original in the plane even though its longitudinal error passes. Banking, path curvature and lateral slip matter for this comparison.

**HYPOTHESIS (steering response).** Five small right steering inputs in the earlier rolling drive fit a 0.982 rad/s response with two first-order stages. The first uses the installed 0.11 s steering time and the second uses a 0.121 s fitted time. Two withheld turns beginning at 26.99 and 28.79 s measure 1.11 and 0.69 degrees RMS yaw error. Sustained left/right sweeps and handbrake entries will test whether this response generalizes. Wall and car impacts, jumps and landings remain **UNKNOWN**.

Reproduce the longitudinal fit and both fixed-step comparisons using the [trace tools](../tools/trace-diff/README.md#stock-focus-straight-run). Original keyboard inputs are sampled at observation time. Per-wheel contact, engine RPM, internal timestep, surface state and analog control response still require independent measurement.

### Paired turns and handbrake

**VERIFIED (second original Barcelona keyboard and chassis recording, 2026-12-03).** The 56.62 s foreground segment has 10,915 observations and four distinct handbrake holds. Speed varies through the requested 20 and 40 mph manoeuvres. The unpowered handbrake entry begins near 45 mph, measured from a horizontal position chord. The original slot's body heading can continue to rotate after steering release while its velocity follows a different direction. The trace lacks per-wheel telemetry.

**HYPOTHESIS (effective tyre and yaw response).** The stock Focus keeps yaw rate, steering, the difference between chassis and velocity headings, and the degree of rear grip loss in its deterministic state. Grip returns as the car straightens. The two axles use lateral slip at their respective offsets and a bounded lateral force. The front axle can pull under throttle and handbrake together. Regular turns add resistance proportional to yaw rate squared. Steering authority and lag vary below 20 m/s. These are fitted chassis responses. The tyre force curves and individual wheel speeds of the original engine remain **UNKNOWN**.

Numerical fitting used the longitudinal fit as a baseline, the observed chassis poses, the control edges, and the measured travel direction. The calibrated axle force scales are 12.236 and 16.286, tyre response slope 1.315, yaw moment scale 1.008, grip recovery time 0.360 s and full-lock angle coefficient 0.3265 radians plus 0.579 at the low-speed end. Handbrake slowing contributes 2.547 m/s squared and sliding dissipates an additional 17.043 times the absolute sine of the slip angle, weighted by grip loss. Numerical working runs are kept with the private traces. The actual Rust replay supplies all results below.

**VERIFIED (headless packaged race executable, fixed 20 ms samples).** Each entry is one uninterrupted replay from the stated time, with its input changes preserved. Horizontal path, chassis heading and sideslip errors are separate RMS measures. Peak slip uses a centred 0.24 s horizontal position chord. Low-speed samples with too little displacement for a stable direction are excluded from the slip measure.

| Time in capture (s) | Manoeuvre | Path RMS, previous to current (m) | Heading RMS, current (degrees) | Slip RMS, current (degrees) | Peak slip, original / current (degrees) |
| --- | --- | ---: | ---: | ---: | ---: |
| 36.16-41.45 | Linked left and right turns under acceleration | 9.25 to 0.96 | 3.36 | 1.53 | 7 / 4 |
| 18.22-24.00 | First powered handbrake and recovery | 8.54 to 2.04 | 6.88 | 5.23 | 28 / 40 |
| 24.80-28.60 | Powered slide and countersteer | 5.54 to 1.08 | 4.64 | 5.66 | 54 / 53 |
| 31.52-34.30 | Unpowered handbrake and countersteer | 3.90 to 0.59 | 4.35 | 6.39 | 32 / 31 |
| 51.80-56.35 | High-speed downhill spin | 12.60 to 11.87 | 10.19 | 6.49 | 169 / 150 |

The working gate for ordinary turns is at most 2 m path, 4 degrees heading and 2 degrees sideslip RMS. For handbrake manoeuvres the working gate is 2 m and 5 degrees for both angular measures. The linked turn passes on this capture. All four drift windows have at least one open measure. A separate ordinary steering window at 42.01-46.60 s, outside the fitted intervals, measures 2.82 m path and 4.82 degrees heading RMS. The 459-tick longitudinal regression passes at 0.191 m RMS. The fastest approach descends over six metres before the handbrake entry. Grade, banking, unrecorded power-up state, contact and the high-speed limit have yet to be isolated. Repeatability across sessions, physical wheel input, wall contacts, car-to-car contacts and airborne response remain open.

### Barcelona wall scrape and direct impact

**VERIFIED (original stock Focus, Oval 2, 2026-12-03).** The 39.94 s recording contains two distinct changes in horizontal velocity at vertical faces in the installed route mesh. The shallow contact occurs between 29.827 and 29.846 s. The direct contact occurs between 36.744 and 36.771 s. The times bracket successive observed poses. The original observation clock and the remake's fixed 20 ms clock are independent.

| Original measurement | Shallow scrape | Direct hit |
| --- | ---: | ---: |
| Incoming travel angle to barrier tangent | 20° | 66° |
| Speed along the wall, before → after (m/s) | 26.51 → 26.07 | 16.17 → 13.68 |
| Speed toward the wall, before → after (m/s, negative points away) | 9.66 → 0.19 | 35.55 → −3.06 |

**VERIFIED (installed mesh and two contacts).** Both impact locations coincide with vertical quads in the second type-0 object of the third route section. That object contains 14,344 triangles with group mask 93. The main road mesh alone misses these barriers. The playable stock Focus on Oval 2 now loads their finite edges and height ranges from the installation and resolves contact in the shared vehicle step before checkpoint detection.

**HYPOTHESIS (fitted Focus response).** A planar capsule uses a 0.93 m radius and a 1.15 m half-spine. The impulse removes inward speed, retains most of the tangential speed on a scrape and permits a small rebound on a more direct hit. After the direct hit the body remains at an angle to its direction of travel while the car slides and slows along the wall. The two measured angles constrain the fit. Wheel-level impulses, other cars, other routes and general restitution remain **UNKNOWN**.

**VERIFIED (release executable, recorded inputs).** Each replay starts once from the measured position, travel direction, chassis heading and yaw rate. The reference column disables the route walls with identical initial conditions. The working limits for these two calibration windows are 1 m path RMS, 5° heading RMS, 2 m/s horizontal speed RMS and first contact within 50 ms.

| Interval (s) | First remake contact (s) | Path RMS, walls disabled → enabled (m) | Heading RMS (°) | Speed RMS (m/s) |
| --- | ---: | ---: | ---: | ---: |
| 29.53–31.00, scrape | 29.83 | 7.04 → 0.64 | 3.28 | 1.04 |
| 36.52–38.05, direct hit and slide | 36.78 | 24.33 → 0.48 | 2.93 | 0.92 |

Starting the direct-hit replay earlier, at 35.85 s, gives 1.53 m path RMS through 37.35 s. On the independent downhill handbrake run, the original chassis comes within 1.11 m of a route barrier at 54.35 s. Enabling walls reduces 51.80–56.35 s path RMS from 11.96 m to 9.67 m with identical world-pose initialization. Heading and sideslip errors are still 8.36° and 10.24° RMS. That run mixes drift and barrier proximity. It is a poor reference for tuning free-space grip on its own.

### Contact between two moving cars

**VERIFIED (paired original Focus/rival recording, Barcelona Oval, 2026-12-03).** The uninterrupted 69.8 s segment contains 11,696 samples. Six events have simultaneous changes in both chassis velocities. Racer slots 5, 8 and 9 are continuous across these impacts. The overlap around the stationary or reset player pose at 40.17 s was excluded. Horizontal velocities use consecutive distinct poses normalized to a nominal 60 updates/s.

**HYPOTHESIS (effective response).** Each swept footprint has a 1.203 m half-spine and 0.977 m radius. Relative normal speed changes by 1.201 times its incoming value. Tangential exchange is limited to 0.254 times closing speed. The Focus receives 53 percent of the exchange. Rival model identities and inertial masses were unavailable in this capture. The measured split needs testing against different car pairs. The AI retains its impulse while returning to its line. Longitudinal and lateral decay times are provisionally 0.50 and 0.18 s. During the 61.14 s impact the rival's forward speed rises from approximately 44 to 50 m/s and returns to approximately 44 m/s after 0.75 s. Body yaw, damage, long-duration recovery and simultaneous multi-car impacts remain open.

**VERIFIED (shared Rust solver, 20 ms approach steps).** The comparison initializes both cars with their incoming velocities. Each horizontal velocity change must agree within 2 m/s, and contact must fall within 50 ms of the observed update interval. Fitting used the first five entries. The last event is from a different rival striking the Focus from behind.

| Original impact (s) | Rival slot | Focus velocity-change error (m/s) | Rival error (m/s) |
| ---: | ---: | ---: | ---: |
| 33.420 | 5 | 1.64 | 1.52 |
| 37.284 | 5 | 0.37 | 0.55 |
| 61.141 | 5 | 0.29 | 0.32 |
| 62.284 | 5 | 0.99 | 1.08 |
| 39.237 | 8 | 0.84 | 0.89 |
| 67.641 | 9 | 1.22 | 0.92 |

## Earlier investigation

The following observations describe the state of the investigation on 2026-10-11. The typed archive lookup above now identifies the per-car record.

**SOURCED [S12]:** a lead designer described deliberately elevated collision restitution and increasing speed loss during sustained wall grinding. This is design intent, not a numeric model.

**SOURCED [S07] (accessed 2026-10-11):** a first-hand reverse-engineering write-up presents a decoded vehicle record with named gear ratios, tyre radius/grip curves, and friction/downforce fields, and describes speed as emerging from simulated RPM and gearbox behavior. It does not identify this install's `racingphysics.bin` as the source of that record, so its labels guide investigation but are not yet accepted as our file's schema.

**VERIFIED (local archive inspection, bounded KSLF reader, SHA-256 comparison, and read-only executable decompilation, 2026-10-11):** `gamedata/xt/racingphysics.bin` is present in both the local `gamedata.pak` and `gamedata_boot.pak`; the decoded copies have identical SHA-256 values. Both pass the existing KSLF reader: the version/header word is 2, and its eight bounded region counts are `[30, 0, 154, 2460, 81, 81, 269, 65736]` (strides `[12, 4, 8, 1, 8, 6, 4, 1]`). The local executable contains a generic KSLF structural validator, while the named startup list for other `.bin` resources includes `Vehicles.bin` but not `racingphysics.bin`. No direct consumer association for the latter has been established; its contents and relationship to per-car handling remain **UNKNOWN**. The CLI `blur-assets inspect-kslf` reports these bounded descriptors without labeling them.

**VERIFIED (read-only Ghidra schema-string/pointer survey, 2026-10-11):** the local executable has initialized-data references to metadata entries containing `RP_CarFriction`, `RP_CarGears`, `RP_CarTyres`, and fields including `airFriction`, `gearRatios`, `reverseGearRatio`, `rollingFriction`, and `rotationalAirFriction`. These entries have repeated string/offset/descriptor/callback-shaped layouts; one shared callback decompiles to an empty function. A search for code references to the candidate metadata records found none. This ties the labels to static executable metadata, but **does not** map them to a KSLF region/class ID, demonstrate that `racingphysics.bin` is loaded, or provide the values/units needed for handling. Raw addresses and dumps are private under ignored `research/private/` outputs.

No physics constant may be implemented until it is backed by a trace/disassembly observation or marked `HYPOTHESIS` with a falsifying test. Phase 4 will fit parameters from standing acceleration, braking, steering sweeps, drift entry, wall contact, car contact, and jump traces described in `CAPTURE_CHECKLIST.md`.

## Sustained top speed

**VERIFIED by fixed-step remake simulation.** All 80 named cars ran for five minutes on level ground with the same automatic transmission and vehicle configuration as the playable race, full throttle, no drafting, boosts or damage. Every car changed by less than 0.006 mph between four and five minutes.

| Stock car | Remake terminal speed (mph) | Original gameplay threshold (mph) |
| --- | ---: | ---: |
| Hennessey Viper Venom 1000 | 158.84 | 246 |
| Ford Focus RS | 110.01 | 160 |
| Land Rover Defender SVX | 112.89 | 167 |
| Chevrolet Camaro | 122.37 | 166 |

**VERIFIED by installed records and a read-only trace of the original executable.** The original compares chassis speed converted from metres per second to mph with the vehicle's `GameplayTopSpeed` field in a gameplay status check. All 80 remake terminal speeds fall below their corresponding threshold. **UNKNOWN:** the measured terminal speed of the same original variants on level ground. A sustained original full-throttle run outside slipstream and without Nitro is needed to calibrate the high-speed powertrain.
