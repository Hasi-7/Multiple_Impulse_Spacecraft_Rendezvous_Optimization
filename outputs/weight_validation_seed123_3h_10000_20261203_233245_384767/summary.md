# Three-hour rendezvous validation: seed 123

The three-hour run found **six passing powered trials across three of the seven cases**. Of 28 attempted powered trials, 26 returned results and two timed out. In the previous one-hour run, two powered trials passed across two cases.

## Setup

- Seven previously tested initial-state cases, excluding the original weight-selection case.
- Four frozen weight sets from the original sweep, with new two-burn schedules optimized for each case and weight set.
- Same seed (123), initial states, gravitational model, and solver tolerances as the [previous one-hour validation](../weight_validation_seed123_20261203_232409_008930/results.csv).
- Mission duration increased from 3,600 to 10,800 s; the per-burn limit increased from ±1,000 to ±10,000 m/s; and the earliest allowed burn moved from 60 to 30 s. The latest allowed burn was 60 s before the end of each mission.
- A pass required final separation ≤1,000 m and relative speed ≤1 m/s, with sampled surface clearance. Each case had a three-hour no-burn control.

## Results by case

| Case | One-hour passing weight sets | Three-hour passing weight sets | Three-hour coast |
|---|---|---|---|
| 1 km along-track | Overall | Overall, first 1,000, velocity-prioritized | Pass |
| 10 km along-track | Overall | First 1,000, velocity-prioritized | Fail |
| 10 km radial | None | Overall | Fail |
| 10 km cross-track | None | None | Fail |
| Mixed offset | None | None | Fail |
| Higher target orbit | None | None | Fail |
| Inclined target orbit | None | None | Fail |

The position-prioritized trials for the 10 km along-track and 10 km radial cases exceeded the 900 s per-trial runtime limit. They returned no terminal measurements and are not counted as evaluated failures.

## Three-hour passing burn schedules

| Case | Weight set | Final separation (m) | Relative speed (m/s) | Total Δv (m/s) |
|---|---|---:|---:|---:|
| 1 km along-track | Overall | 552.08 | 0.56377 | 8.069 |
| 1 km along-track | First 1,000 | 921.48 | 0.05999 | 0.994 |
| 1 km along-track | Velocity-prioritized | 933.39 | 0.03309 | 1.006 |
| 10 km along-track | First 1,000 | 4.46 | 0.000990 | 15.227 |
| 10 km along-track | Velocity-prioritized | 1.24 | 0.000215 | 15.232 |
| 10 km radial | Overall | 348.64 | 0.49537 | 6.626 |

## Comparison with the one-hour run

- **1 km along-track:** The three-hour coast passed at 820.44 m and 0.95948 m/s. Powered trials therefore did not turn a coast failure into a pass in this case, although all three passing powered trials reduced final relative speed.
- **10 km along-track:** The overall weights no longer passed, but two other weight sets did. The velocity-prioritized result used 15.23 m/s total Δv, versus 98.78 m/s for the one-hour overall-weight pass.
- **10 km radial:** This was a new powered success, and the three-hour coast failed. The overall weights still passed two of seven cases, with the radial case replacing the 10 km along-track case in that weight set’s pass count.
- **Across cases:** Both runs had two cases where a powered trial passed and the corresponding coast failed. Because the duration and burn bounds changed together, these results cannot isolate which change caused the differences.

See [configuration.json](configuration.json) for the saved settings, [results.csv](results.csv) for all powered trials and prior-run comparisons, and [results.json](results.json) for the full records, including coast controls and burn schedules.
