# Project status, 2026-12-06

The playable build is `861009e`. **Phase 3 passed the five agreed Barcelona image comparisons. Phase 4 handling remains open.** The current build also contains race-loop and combat previews. Phase 5 requires a start-to-finish race after the handling gate. Phase 6 requires original capture comparisons for each power-up. [Handling comparisons](HANDLING.md), [race-loop evidence](RACE_LOOP.md) and [power-up ledger](POWERUPS.md).

## Renderer and frame times

**VERIFIED (registered original Tokyo image and two same-pose remake captures).** Matching the storefronts showed that the earlier camera mismatch exaggerated the curb difference. The median RGB values at the curb were (203, 208, 205) in the original and (202, 208, 205) in the previous remake. The shared scenery loader had skipped the twin streetlamp above its base. Loading its model, material and two authored flares reduced the lamp crop’s mean absolute RGB error from 33.35 to 9.08 out of 255. The aligned sidewalk crop stayed at 6.00. The original was moving and the remake was parked. Storefront lighting and road reflections still differ. [Camera settings, crop coordinates and private comparison filename](MAP_COVERAGE.md#aligned-tokyo-sidewalk-and-streetlamp).

**VERIFIED (packaged build, native 1920 × 1080, uncapped, RTX 3050 Laptop GPU).** The GPU presented every frame of both Tokyo runs. Neither covered a full lap.

| Tokyo layout 4, stock Viper | Frames | Mean FPS | 1% low FPS | Longest frame |
| --- | ---: | ---: | ---: | ---: |
| Straight run | 1,250 | 107.5 | 52.3 | 22.24 ms |
| Steered run | 3,500 | 79.7 | 34.1 | 53.22 ms |

The logs are `research/private/tokyo-perf-street-verified.log` and `research/private/tokyo-perf-street-steered.log`. In Barcelona, all five full images and all five right-asphalt crops scored below the limit of 5/255. The highest scores were 4.503 for the full image and 4.653 for the road. The local log is `research/private/sidewalk-verified-barcelona.log`. [Image-diff procedure](../tools/image-diff/README.md).

## Pickup artwork

**VERIFIED (installed texture decode and inspection of the remake loader).** Each of the eight combat items and the separate Stopwatch supplies a 256 × 256 symbol. The remake loads the top mip and draws the symbol facing the camera. **UNKNOWN** how closely its distant filtering, close-up halo, animation and collection fade match original gameplay. The private model inventory is `research/private/pickup-native-art.txt`. [Artwork and verification scope](POWERUPS.md#track-pickup-artwork).

## Handling and remaining evidence

Original recordings cover the Focus RS, Defender SVX and Camaro. Outstanding differences include the Focus downhill spin, the Camaro’s last recovery and a second Defender crest. The stock Viper reaches 158.84 mph in the five-minute remake simulation. Its installed 246 mph value is a threshold used by gameplay code. Establishing original terminal speed still requires a sustained, boost-free run outside slipstream. [Handling results and open comparisons](HANDLING.md#sustained-top-speed).

The installed roster covers 80 named cars and 61 player dynamics profiles. Roster-wide handling parity, physical wheel and pedal response, and full-lap Tokyo frame pacing remain open. [Vehicle profiles](HANDLING.md#installed-vehicle-profiles) and [feature checklist](FEATURE_COVERAGE.md).
