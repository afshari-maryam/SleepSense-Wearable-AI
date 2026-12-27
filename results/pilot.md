# SleepSense · Ten-night pilot

[Project overview](../README.md) · [Analysis notebook](../02_multi_subject_eda.ipynb) · [Audio notebook](../02b_listen_to_sleep.ipynb)

**Which windows would a model actually see?** A high overall coverage rate concealed a substantial gap in one recording. Of 793 windows labelled N1, 142 lacked at least one feature. All 142 came from the first night of Bidslab02.

## From watch readings to paired windows

The pipeline converts the EEG start time to Unix seconds, assigns each sensor sample to a 30-second window, and preserves every expert label. Each row in SQLite has a unique participant, night and window index.

| Check | Windows | Share of all 9,169 |
| --- | ---: | ---: |
| Expert labels across 76.41 hours | 9,169 | 100% |
| Mean heart rate and motion SD available | 8,973 | 97.86% |
| Both features meet a stricter sample-count rule | 8,926 | 97.35% |

Availability requires one heart-rate reading and two motion samples. Motion SD is the sample standard deviation of the three-axis acceleration magnitude. The stricter check requires at least three heart-rate observations and 80% of the nightly median nonempty motion count, with a minimum of two motion samples. This exploratory rule removes 47 additional windows.

![Label proportions and paired coverage for each of the ten nights, with lower availability on the first night of Bidslab02](../assets/01_night_comparison.png)

Coverage fell to 85.36% on the first night of Bidslab02. The final 149 windows lacked paired measurements. On the second night, 42 windows lacked paired measurements. Together these two nights accounted for 191 of 196 missing pairs across the pilot. The outputs establish where the gaps occurred. Their cause remains unknown.

## Feature distributions

The table pools paired windows across all participants. A participant who spends more time in a stage contributes more observations to its median. Motion is reported in milligravity units (1 mg = 0.001 g).

| Stage | All windows | Paired | Missing pairs | Median HR (bpm) | Median motion SD (mg) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Wake | 1,053 | 1,002 | 51 | 73.63 | 2.696 |
| N1 | 793 | 651 | 142 | 65.14 | 1.848 |
| N2 | 3,593 | 3,591 | 2 | 61.50 | 1.746 |
| N3 | 1,974 | 1,974 | 0 | 63.17 | 1.559 |
| REM | 1,756 | 1,755 | 1 | 63.67 | 1.698 |

N1 lost 17.9% of its labelled windows, compared with 2.14% overall. The planned evaluation will report exclusions by stage and participant. It will compare feature sets on the same eligible windows.

[View the stage distributions](../assets/02_stage_distributions.png) · [View the correlation heatmap](../assets/03_correlations.png)

## A closer look at night 1 of Bidslab00

This recording contains 935 windows and 934 paired measurements. At roughly 3.5 hours, a spike in movement coincides with a rise in heart rate and a brief Wake label. Other movement spikes occur during labelled sleep. Examining the full trace helps explain why a single movement threshold could confuse movement with wakefulness.

![Heart rate, wrist motion and expert-reviewed sleep stages over 7 hours and 47 minutes for Bidslab00, night 1](../assets/04_example_night.png)

## How the listening demo was made

[Open the video file](../assets/SleepSense_5_Stages.mp4) · [Recreate the sounds](../02b_listen_to_sleep.ipynb)

For each stage, notebook 02b takes the middle five windows of the longest uninterrupted run with both features available. Ties go to the earlier run. The same mapping from mean heart rate to pulse tempo and from wrist variability to rustle intensity applies throughout. The labels select excerpts. They do not determine their sound.

| Stage | Time from the start of the recording | Clip length |
| --- | --- | ---: |
| Wake | 00:02:30–00:05:00 | 20 s |
| N1 | 00:08:30–00:11:00 | 20 s |
| N2 | 06:46:00–06:48:30 | 20 s |
| N3 | 00:53:00–00:55:30 | 20 s |
| REM | 05:46:00–05:48:30 | 20 s |

Pulse timing is synthetic because each 30-second window supplies an average rate. The demo cannot recover individual heartbeats or room audio.

## Interpretation limits

- Each heatmap cell uses Spearman correlation within a night. The median of the ten Wake correlations was 0.645. Adjacent windows are dependent, and the same participants contributed two nights each.
- The boxplots pool windows across participants. The motion plots transform motion SD using log10(1 + SD in mg). The table above uses original-scale medians.
- This is a convenience sample of five participants. Predictive performance on new participants remains an open question.

The derived figures, summary statistics and video use [BIDSleep v1.0.1, Song et al. (2026), PhysioNet](https://doi.org/10.13026/rees-1092), available under the [Open Data Commons Attribution License 1.0](https://opendatacommons.org/licenses/by/1-0/).
