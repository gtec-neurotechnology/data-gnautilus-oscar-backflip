# g.Nautilus Backflip EEG Dataset (OSCAR LIVE)

A short segment of 16-channel EEG recorded with the wireless **g.Nautilus PRO** and **g.SAHARA hybrid EEG electrodes** while a subject performed a **backflip**, after online artifact removal with **OSCAR LIVE**. The repository contains the EEG segment as a MATLAB file and a video of the recording.

The recording shows that high-quality EEG can be acquired with a wireless g.Nautilus system and hybrid electrodes even during extreme whole-body movement. A backflip is a demanding test case: the head moves violently, the muscles are strongly active, and the electrodes move. All hardware (g.Nautilus PRO, g.SAHARA hybrid electrodes) and software (g.HIsys, OSCAR LIVE) used for this recording are from g.tec medical engineering GmbH.

OSCAR is an artifact removal algorithm for EEG developed by g.tec medical engineering GmbH. **OSCAR LIVE** is its real-time version and was applied online during the recording. The EEG in this repository is the **output of OSCAR LIVE**, not the raw amplifier signal.

## Video

https://github.com/user-attachments/assets/5347bb8c-c7a6-42cc-bcdc-96f4b0df2c5f

If the player above does not load, open or download the video directly: [gNautilus_OSCAR-LIVE_Backflip.mp4](gNautilus_OSCAR-LIVE_Backflip.mp4).

The video and the EEG are approximately time-aligned.

A **long version of the video** is available on [YouTube](https://www.youtube.com/watch?v=WrpmC_45MSk). It compares the original data (raw, filtered) with the OSCAR LIVE data under other experimental conditions: eyes closed, eye blinks, jumps, push-ups, handstand and steps.

## Recording setup

| | |
|---|---|
| **Amplifier** | [g.Nautilus PRO](https://www.gtec.at/product/gnautilus-pro-flexible-wireless-clinical-eeg-system/) (wireless EEG system, worn on the head) |
| **Electrodes** | [g.SAHARA hybrid EEG electrodes](https://www.gtec.at/product/gsahara-hybrid-eeg-electrodes/), 16 channels |
| **Recording software** | [g.HIsys](https://www.gtec.at/product/ghisys-biosignal-acquisition-analysis/) |
| **Artifact removal** | OSCAR LIVE (g.tec medical engineering GmbH), applied online |
| **Channels / rate** | 16 EEG channels, 250 Hz |

All hardware and software are from g.tec medical engineering GmbH. The electrode positions are listed under [Data format](#data-format).

## Events (markers)

| Marker value | Label | Meaning |
|---|---|---|
| `1` | `Start` | Start of the backflip, i.e. the moment the subject begins to bend the knees |
| `2` | `Land` | Landing, i.e. the first impact after the backflip |

`Start` is at 231.8 s and `Land` is at 232.8 s of the original recording, i.e. **6.1 s and 7.1 s after the beginning of the exported segment**. The segment therefore contains about 6 s of EEG before the movement, the movement itself, and about 14 s after the landing.

## Files

```
.
├── gNautilus_OSCAR-LIVE_Backflip.mat   # EEG segment (OSCAR LIVE output) and markers
├── gNautilus_OSCAR-LIVE_Backflip.mp4   # video of the backflip
├── LICENSE
└── README.md
```

## Data format

**Signal:** EEG after OSCAR LIVE artifact removal, **16 channels**, sampled at **250 Hz**, **5375 samples** (21.5 s). **The unit of the EEG data is µV.** The segment is excerpted from a longer recording (original recording time 225.7 s – 247.2 s). No further filtering or re-referencing was applied during the export.

The `.mat` file contains the following variables:

| Variable | Size / type | Description |
|---|---|---|
| `y` | `[18 × 5375]` double | Data matrix (rows × samples), see below |
| `fs` | scalar | Sampling frequency: **250 Hz** |
| `ch_names` | `{1 × 16}` cell | EEG channel names, in the order of rows 2–17 of `y` |
| `marker_labels` | `{1 × 2}` cell | Marker labels: `'Start'`, `'Land'` |
| `marker_vec` | `[1 × 2]` | Marker values belonging to `marker_labels`: `1 2` |

Rows of `y`:

| Row | Content |
|---|---|
| 1 | Time in seconds, in the **time base of the original recording** (starts at 225.7 s, not at 0) |
| 2–17 | EEG in µV (OSCAR LIVE output): Fp1, Fp2, F3, Fz, F4, T7, C3, Cz, C4, T8, P3, Pz, P4, PO7, PO8, Oz |
| 18 | Marker: `0` = no event, `1` = Start of the backflip, `2` = Landing |

Each marker is a single sample (not held over time). Marker sample indices (1-based): `Start` = 1526, `Land` = 1776.

## License

This dataset is licensed under the **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)** license. See the [LICENSE](LICENSE) file or <https://creativecommons.org/licenses/by-nc-sa/4.0/>.

- **Attribution:** credit the source (g.tec medical engineering GmbH).
- **NonCommercial:** the data may not be used for commercial purposes.
- **ShareAlike:** derivative works must be shared under the same license.
