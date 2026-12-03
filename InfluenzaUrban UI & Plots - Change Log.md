# InfluenzaUrban UI & Plots — Change Log

December 3, 2026 · NetLogo 7.0.4

## Summary

Updated the Interface plots and time-of-day display in `InfluenzaUrbanV5.nlogox` to improve readability during live runs and allow switching between epidemiological and intervention metrics without adding extra charts. All changes are read-only display updates; agent rules, transmission logic, and RNG behavior are unchanged, so existing BehaviorSpace results (`S0`–`S3`, `V0`) remain valid.

| File | Change |
| --- | --- |
| `InfluenzaUrbanV5.nlogox` | Updated `Disease states` plot, replaced `Prevalence (%)` with a multi-view `Comparison view` plot + `plot-view` chooser, and added a Day/Night monitor indicator. |
| `InfluenzaUrban UI & Plots - Change Log.md` | Documented UI, plot, and display-only code additions. |

## Before and after

| Component | Before | After |
| --- | --- | --- |
| Left plot (`Disease states`) | Plotted `Healthy`, `Incubating`, `Symptomatic`, and `Recovered` together; `Healthy` (~1,500) compressed outbreak curves near the bottom. | Removed `Healthy` pen so the Y-axis auto-scales to `Incubating`, `Symptomatic`, and `Recovered`. |
| Right plot | Fixed single-pen `Prevalence (%)` chart. | Renamed to `Comparison view` with a `plot-view` chooser supporting 4 views: `Prevalence & Attack Rate %`, `Daily New Cases`, `Weekly New Cases`, and `Masks & Immunity %`. |
| Time-of-day indicator | Numeric `Hour` monitor only; required checking whether hour fell between 07:00 and 21:00. | Added a `Time of day` monitor (or updated `Hour` monitor) using the existing `daytime?` reporter to explicitly display `Day` vs. `Night`. |

## Code changes by area

* **Plot history globals (`globals`).** Added read-only history lists and counters (`last-plot-view`, `prev-total-infections`, `day-new-cases`, `week-new-cases`, and `hist-*` lists) to retain past ticks so switching `plot-view` mid-run redraws the full history without data loss.
* **Setup & main loop hooks (`setup`, `go`).** Added `init-plot-history`, `record-plot-history`, and `update-comparison-plot` calls at the end of `setup` and `go` without altering agent step order or random number draws.
* **Dynamic plotting (`init-plot-history`, `record-plot-history`, `update-comparison-plot`, `redraw-comparison-plot`, `append-comparison-plot`).** Dynamically creates plot pens for the selected `plot-view`, including daily (24-tick) and weekly (168-tick) new-case bar charts for easier comparison with weekly surveillance data.

## Interface

| Control / Widget | Type | Details |
| --- | --- | --- |
| `plot-view` | Chooser | Switches `Comparison view` between `"Prevalence & Attack Rate %"`, `"Daily New Cases"`, `"Weekly New Cases"`, and `"Masks & Immunity %"` live during a run. |
| `Comparison view` | Plot | Replaces `Prevalence (%)`; dynamically renders lines or bars based on `plot-view` with legend enabled. |
| `Disease states` | Plot | Retained `Incubating`, `Symptomatic`, and `Recovered` pens; removed `Healthy`. |
| `Time of day` | Monitor | Displays `"Day"` or `"Night"` via `ifelse-value daytime? [ "Day" ] [ "Night" ]`. |

## Verification & Impact on Experiments

* **Interactive check:** Ran `Setup` and `Go / Stop` in NetLogo 7.0.4, verified all 4 `plot-view` modes redraw cleanly mid-run, and confirmed the Day/Night indicator flips at `07:00` and `21:00`.
* **BehaviorSpace compatibility:** No simulation parameters, agent routines, or saved experiment definitions (`S0`–`S3`, `V0`) were modified.
