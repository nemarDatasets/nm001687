[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001687-blue)](https://doi.org/10.82901/nemar.nm001687)

# A dataset for the investigation of upper limb torque prediction from EMG signals

BIDS-EMG conversion of the raw 2 kHz surface EMG recordings (12 upper-limb muscles) of 17 participants. Raw, not preprocessed; this is a subset of the upstream record (see "Scope").

Source: Quesada L, Verdel D, Bruneau O, Berret B, Amorim M-A, Vignais N. "A dataset for the investigation of upper limb torque prediction from EMG signals", Zenodo record 10.5281/zenodo.11209324 (https://zenodo.org/records/11209324, published 2024-05-17). Licence: CC-BY-SA-4.0 (same as upstream; full text in LICENSE). Described in the preprint https://doi.org/10.1101/2024.01.11.575155 (the record's related identifier).

## Scope
Upstream holds 17 participant folders (S01-S17) with 1,734 CSV files, 17 subject-metadata JSON files, 17 OpenSim model files and one Readme.md.
- Converted: 374 raw EMG recordings = 340 trial files (`emgRaw.csv`; per participant 10 single-joint trials T0-T9 and 10 multi-joint trials T0-T9) and 34 maximal voluntary contraction files (`emgMVCElbow.csv`, `emgMVCShoulder.csv`, 2 per participant). Total duration 2.85 h, measured from the converted files.
- Not converted: 340 `emgFilt.csv` files (upstream processed: 20-450 Hz band-pass, rectification, 3 Hz low-pass, MVC-normalised, 100 Hz), 1,020 kinematic/dynamic CSV files (`humanPositions`, `humanVelocities`, `muscleTorque`; OpenSim-derived joint angles, velocities and torques), the 17 OpenSim `scaledModel.osim` files and the upstream Readme.md. These are not EEG/EMG time series or are processed derivatives; get them from the source record.
- Participant age, sex, weight and height come from the per-subject upstream metadata files and are in participants.tsv; the other fields of those files (segment masses and lengths) are not included.

## Files and labels
- `sub-S01` ... `sub-S17`: the upstream folder names; 17 participants, as stated upstream. One label per participant.
- `task-singlejoint` (upstream folder SJ, elbow flexion/extension tracking), `task-multijoint` (upstream folder MJ, elbow and shoulder flexion/extension), `task-mvc` (upstream folder MVC; `acq-elbow` = emgMVCElbow.csv, `acq-shoulder` = emgMVCShoulder.csv).
- `run-1` ... `run-10` = upstream trial folders T0 ... T9 (run = trial index + 1).
- Each recording is a 12-channel BDF in `sub-*/emg/`: DELTAnt, DELTMed, DELTPost, PECT, LATI, TRILong, TRILat, TRIMed, BICLong, BICShort, BRA, BRD (anterior, median and posterior deltoid, pectoralis major, latissimus dorsi, long/lateral/median triceps, long and short biceps, brachioradialis, brachialis), in the order of the upstream CSV header.

## Signal facts
- Sampling rate 2000 Hz, stated upstream for `emgRaw.csv` and the MVC files and confirmed from the TIME column of every converted file (0.5 ms step).
- Signal unit: not documented upstream. Channel units are recorded as n/a and the BDF holds the CSV numbers unchanged (no scaling). Filter cut-offs, reference, ground, electrode placement and manufacturer are not stated in the files and are recorded as n/a.
- BDF stores whole one-second records, so the last partial second of each file is not written: 290,640 samples in total (145.3 s over 374 files, under 1 s per file, 0.04 h of the source). The CSV values were written to 24-bit BDF and decoded again at conversion; the round trip differed by at most half a quantisation step.
- No events are included: the converted CSVs contain no markers.

## Ethics
`EthicsApprovals` is a verbatim sentence from the preprint of this dataset's own study (the record's related publication, 17 participants, same cohort), full-text copy at HAL hal-04448394 (version 2): "The experimental protocol was approved by the ethics committee of Université Paris-Saclay (CER-PS-2021-048/A1)." The same passage states that participants signed a written informed consent form. The Zenodo record itself contains no ethics statement.
