# SleepSense | Sleep staging from smartwatch data

**In progress · Data preparation** · [View the notebook and chart](01_sleep_pilot.ipynb) · [Run in Colab](https://colab.research.google.com/github/afshari-maryam/SleepSense-Wearable-AI/blob/main/01_sleep_pilot.ipynb)

How much does wrist movement improve sleep stage classification over heart rate alone for a new person?

The first step is to check that each sensor measurement lines up with the correct 30-second reference window. When a watch stops recording, the pipeline keeps the gap visible. Treating a missing measurement as zero could make a sensor failure look like a motionless wrist.

## What works today

The notebook runs on CPU and includes a reproducible 45-minute synthetic example. It tests daylight saving time offsets, window boundaries and the locations of six deliberately inserted gaps. It writes one row per window to SQLite and plots the signals alongside simulated sleep stages.

| Synthetic check | Observed |
| --- | ---: |
| 30-second windows retained | 90 of 90 |
| Windows missing heart rate | 4 |
| Windows missing motion | 2 |
| Windows with both features | 84 of 90 |

These counts measure **sensor coverage**. Real-data validation and model training are pending.

## Run the pilot

1. Open the notebook in Colab and run all cells with `DEMO = True`. The synthetic test needs no dataset download.
2. Check the final plot. Each peach band marks a gap in one sensor stream. The stage labels in this example are simulated.
3. To try the real-data path, set `DEMO = False` and rerun from the top. This requests [one public recording](https://physionet.org/content/bidsleep-dataset/1.0.1/Bidslab00/1/) (~100 MB). Check file formats, time offsets and sensor coverage before interpreting it.

For local runs, use a Python 3.11 Jupyter environment with NumPy, pandas, SciPy and Matplotlib. The notebook writes `pilot.sqlite`, `quality.csv` and `night.png` under `sleep_pilot/<subject>/<night>/`. Keep the generated folder and raw recordings out of version control.

## Next experiments

- [ ] Verify alignment on one real night, then summarize data quality across participants.
- [ ] Compare heart rate alone with heart rate plus movement on identical windows. Keep all nights from each participant in a single split.
- [ ] Report macro-F1, Cohen’s kappa and a confusion matrix for Wake, N1, N2, N3 and REM. Report unknown labels separately.
- [ ] Add automated tests and publish a demo showing prediction errors alongside sensor gaps.

## Data and scope

Song, T., Zhang, Y., Zhou, Z., & Dutta, J. (2026). [A Multi-Night Instantaneous Heart Rate and Accelerometry Dataset with EEG Sleep Stage Labels, v1.0.1](https://doi.org/10.13026/rees-1092). PhysioNet, RRID:SCR_007345. The study covers 253 nights from 47 healthy adults. The planned inputs are Apple Watch heart rate and three-axis acceleration. Expert-reviewed EEG labels serve as the reference.

[MIT license](LICENSE) for project code. The source dataset has its own Open Data Commons Attribution License v1.0. For research and education only.
