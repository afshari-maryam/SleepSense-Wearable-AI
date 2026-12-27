# SleepSense · Sleep staging from smartwatch data


[![SleepSense Animated Demo](assets/SleepSense_preview.gif)](assets/SleepSense_5_Stages.mp4)

🎧 [Watch the full demo with sound](assets/SleepSense_5_Stages.mp4)

**Can wrist movement improve sleep stage classification beyond heart rate alone for a new person?**

This pilot aligns Apple Watch heart rate and wrist motion with expert-reviewed EEG sleep stages. It covers **10 nights from 5 participants**. The first analysis checks which signals are available, how they vary across stages and where data loss could bias a model.

[Download the 100-second demo with sound](https://raw.githubusercontent.com/afshari-maryam/SleepSense-Wearable-AI/main/assets/SleepSense_5_Stages.mp4) · [Video file](assets/SleepSense_5_Stages.mp4) · [Full pilot results](results/pilot.md) · [Run the analysis in Colab](https://colab.research.google.com/github/afshari-maryam/SleepSense-Wearable-AI/blob/main/02_multi_subject_eda.ipynb)

## Listen to the signals

The video compares five excerpts from a single night. Each pulse follows the average heart rate for a 30-second window. A rustling sound gets louder as wrist movement varies more. Each window plays for four seconds. The sounds are synthesized from sensor measurements. The stage names come from expert-reviewed labels.

| Start | Reference stage | What to listen for |
| --- | --- | --- |
| 0:00 | Wake | The rustling fades while the reference label stays the same. |
| 0:20 | N1 | A brief increase in movement near the end. |
| 0:40 | N2 | A slow pulse with little movement. |
| 1:00 | N3 | A faster, steadier pulse than in the preceding N2 example. |
| 1:20 | REM | The pulse slows and then picks up again. |

These excerpts illustrate one recording. The demo uses synthesized sounds and expert labels. The excerpts are grouped by stage and come from different times in the night.

> The video and figures use [BIDSleep v1.0.1, Song et al. (2026), PhysioNet](https://doi.org/10.13026/rees-1092), available under the [Open Data Commons Attribution License 1.0](https://opendatacommons.org/licenses/by/1-0/).

## What the pilot found

Across 76.41 hours of labelled recordings, **8,973 of 9,169 windows** had both features available (97.86% coverage). One participant accounted for 191 of the 196 missing pairs. The missing data disproportionately affected N1. A classifier has yet to be trained or evaluated.

### Heart rate and movement overlap across sleep stages

Median heart rate was 73.6 bpm during Wake, 63.2 bpm during N3 and 63.7 bpm during REM. The overlapping distributions motivate a test of whether changes over time help distinguish these stages.

![Boxplots and violin plots for heart rate and log-transformed motion by expert-labelled sleep stage](assets/02_stage_distributions.png)

### The relationship varies from night to night

During Wake, heart rate and movement were positively correlated on all ten nights. During N3, the correlation ranged from −0.64 to +0.43. Each row represents one night. The figure shows why the next evaluation will keep both nights from a participant together.

![Spearman correlations by night and stage. Wake is positive on every night while N3 varies in sign.](assets/03_correlations.png)

[Inspect per-night coverage, an example recording and the full results table](results/pilot.md)

## Reproduce the analysis

The notebooks run on CPU. Use the links below or open them in Jupyter with Python, NumPy, pandas, SciPy, Matplotlib and IPython.

| Notebook | What it does |
| --- | --- |
| [01 · Check the pipeline](01_sleep_pilot.ipynb) | Run a synthetic gap test, or set `DEMO = False` for one real night. |
| [02 · Compare ten nights](02_multi_subject_eda.ipynb) | Run all cells to download approximately 1.5 GB, align the signals, save SQLite tables and export the plots. Check that the summary says COMPLETE. |
| [02b · Listen to the signals](02b_listen_to_sleep.ipynb) | Load the ZIP from notebook 02 to reproduce the five audio examples. Select another participant or night for comparison. |

The pilot uses nights 1 and 2 from Bidslab00, Bidslab01, Bidslab02, Bidslab06 and Bidslab07. Keep raw recordings, generated databases and participant-level exports outside version control.

## Next experiment

Compare a heart-rate-only baseline with the same model using heart rate and movement on identical eligible windows. Hold out one participant at a time, fit preprocessing on the remaining four and report macro-F1, Cohen’s kappa and per-stage recall. With five participants, the results will be exploratory.

## Source and scope

Song, T., Zhang, Y., Zhou, Z., & Dutta, J. (2026). [A Multi-Night Instantaneous Heart Rate and Accelerometry Dataset with EEG Sleep Stage Labels (v1.0.1)](https://physionet.org/content/bidsleep-dataset/1.0.1/). PhysioNet. RRID:SCR_007345.

Project code uses the [MIT license](LICENSE). The dataset has its own [ODC-By 1.0 license](https://opendatacommons.org/licenses/by/1-0/). For research and education only.
