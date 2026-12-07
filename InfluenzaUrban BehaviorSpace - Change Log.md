# InfluenzaUrban BehaviorSpace — Change Log

December 7, 2026 · NetLogo 7.0.4

## BehaviorSpace experiments

The Part 5 experiment setups are built into [`InfluenzaUrban.nlogox`](InfluenzaUrban.nlogox). In NetLogo 7.0.4, open **Tools → BehaviorSpace** to access them. The citizen slider ranges from 0 to 30,977 in steps of 5 and defaults to 6,195. The guard maximum is 150 and the doctor maximum is 200. S0–S3 and V0 use 6,195 citizens, 10 guards, and 39 doctors. S4 uses all three maxima and the other S0 settings for one separate run.

The revised S0–S3 batch completed 30 runs per scenario, for 120 runs total. Each setup applies its seed before initialization and exports the seed alongside the run number. S0 uses 261207001–261207030, S1 uses 261208001–261208030, S2 uses 261209001–261209030, and S3 uses 261210001–261210030. S0 run 1 was replayed with seed 261207001 and matched all 27 exported fields. [Seed manifest for all runs and checks](results/population-6195/seeds.csv)

| Experiment | Seeded results at 6,195 citizens | Mean peak prevalence ± SD | Mean attack rate ± SD |
| --- | --- | ---: | ---: |
| S0 baseline | [CSV](results/population-6195/S0-baseline.csv) | 61.86 ± 5.55% | 71.52 ± 1.80% |
| S1 lower mobility | [CSV](results/population-6195/S1-low-mobility.csv) | 24.84 ± 4.79% | 32.44 ± 5.68% |
| S2 combined interventions | [CSV](results/population-6195/S2-combined-interventions.csv) | 24.50 ± 4.54% | 30.07 ± 5.95% |
| S3 limited eligibility | [CSV](results/population-6195/S3-limited-eligibility.csv) | 25.21 ± 4.99% | 30.37 ± 5.94% |

S4 began with 30,977 citizens, 150 guards, 200 doctors, and 10 initial infections. It completed at tick 443 with seed 261212001. [S4 result](results/population-6195/S4-maximum-population.csv)

[Updated Section 5](../work/Section_5_Scenarios_Experiments_Results.md) · [Figure 4, peak prevalence and attack rate](results/population-6195/Figure_4.png) · [Figure 5, peak prevalence and affected areas](results/population-6195/Figure_5.png)

The top-level CSVs below contain the saved simulation results used in the earlier report. Each file has 30 unique run IDs; the exports omit per-run seeds. Current seeded results are linked above.

| Experiment | Saved simulation results |
| --- | --- |
| S0-baseline | [`results/S0-baseline.csv`](results/S0-baseline.csv) |
| S1-low-mobility | [`results/S1-low-mobility.csv`](results/S1-low-mobility.csv) |
| S2-combined-interventions | [`results/S2-combined-interventions.csv`](results/S2-combined-interventions.csv) |
| S3-limited-eligibility | [`results/S3-limited-eligibility.csv`](results/S3-limited-eligibility.csv) |

The built-in **V0-zero-infected** experiment was verified at the 6,195-citizen default using seed 261211001: [`results/population-6195/V0-zero-infected.csv`](results/population-6195/V0-zero-infected.csv). The maximum-count setup was checked separately using seed 12345: [`results/population-6195/population-limits.csv`](results/population-6195/population-limits.csv), with its setup in [`results/population-6195/population-limits.xml`](results/population-6195/population-limits.xml). It created 30,977 citizens, 150 guards, and 200 doctors (31,327 humans total) at tick 0. This setup check is distinct from the completed S4 full run.

Figure 2a uses the supplied NetLogo screenshot in the dark color scheme. [Interface screenshot](../work/Figure_2_NetLogo_Dark.png)

## Part 4 verification fixtures

The verification fixture XML files are stored in the surrounding coursework workspace at [`../work/section_4_verification/`](../work/section_4_verification/). These links are relative to the model folder.

- Clinic capacity and staffing fixture [`capacity_staffing_fixture.xml`](../work/section_4_verification/capacity_staffing_fixture.xml)
- Synthetic road edge fixture [`road-edge-synthetic.xml`](../work/section_4_verification/road-edge-synthetic.xml)
- GIS road edge fixture [`road-edge-gis.xml`](../work/section_4_verification/road-edge-gis.xml)
- Synthetic peak fixture [`synthetic_peak_fixture.xml`](../work/section_4_verification/synthetic_peak_fixture.xml)

