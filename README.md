[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000317-blue)](https://doi.org/10.82901/nemar.nm000317)

# Replay of factorized temporal journey: intracranial EEG recordings

Continuous intracranial EEG (stereo-EEG) from patients with epilepsy who performed a temporal-order
judgment task on short naturalistic videos. The recordings were released by Xuanlong Zhu, Hongjie Jiang,
Chenyang Li, Kai Pan, Shaomin Zhang and Sze Chai Kwok on Science Data Bank
(https://doi.org/10.57760/sciencedb.017mw, CC-BY-4.0) and are distributed here in BIDS.
Upstream Science Data Bank v1 record title: `Data and code for "Replay of factorized temporal journey"` (`https://doi.org/10.57760/sciencedb.017mw`, Version `1`, `CC-BY-4.0`). This NEMAR deposit contains only the BIDS stereo-EEG conversion (`121` recordings across `26` participants); the upstream analysis scripts (`DataPreprocessing.ipynb`) and per-session behavioral CSV tables remain available on ScienceDB and are omitted from this copy.

## Contents

- 26 participants and 121 recordings, all sampled at 1000 Hz, one recording per task session
  (`run-XX` is the session number of the source file).
- Study 1: `sub-s1p01` to `sub-s1p18`. Study 2: `sub-s2p01` to `sub-s2p09`, without `sub-s2p05`.
  Participant numbers repeat between the two studies in the source, so the label carries both the study and the
  participant number; `participants.tsv` keeps the original identifier.
- The source describes 27 participants (18 in Study 1, 9 in Study 2). Study 2 participant P05 has no iEEG file in the
  source release, so that participant is not in this copy.
- Electrode contacts are given in MNI space (`*_electrodes.tsv`, millimetres), from `MNI_locations.csv` of the source.

## Task

From the associated preprint (https://doi.org/10.21203/rs.3.rs-6112006/v1): in each trial participants viewed a
naturalistic video clip of four to six seconds. After a short retention delay, two frames taken from the clip were
shown side by side and participants indicated which one had appeared earlier (temporal-order judgment, TOJ),
followed by a 5-second rest period and a confidence rating. A session holds 30 or 40 trials.
Recordings were made at the Second Affiliated Hospital of Zhejiang University School of Medicine.

## Events

`*_events.tsv` holds the annotations stored in the source files, with onsets in seconds from the start of the recording.

- Study 1: `Encoding_from_start` and `Encoding_to_end` mark the start and end of the video; `TOJ_from_start` and
  `TOJ_to_end` mark the start and end of the judgment period; `Rest` marks the rest period after the judgment.
  `ITI` is the delay between the end of the video and the start of the judgment period. It is not an interval between trials.
- Study 2: `trial start`, `video end`, `toj resp` and `cr resp` mark the trial onset, the end of the video, the
  judgment response and the confidence-rating response; `session start` and `session stop` mark the bounds of the session.

## Processing done by the authors before release

The source files are not unprocessed amplifier output. According to the source README and the authors'
`DataPreprocessing.ipynb`, the recordings were downsampled to 1000 Hz, notch-filtered at 50, 100, 150, 200 and 250 Hz,
and channels flagged as noisy by a kurtosis criterion (threshold 2.5) were removed.

## Sessions that are absent

The source README states that the complete study had 135 recording sessions and that sessions whose event markers
were missing in the original recording were left out of the release. Run numbers are therefore not always consecutive.
The source release holds 122 recording files; two of them (`P010_Session2_ieeg.fif` and `P10_Session2_ieeg.fif` of
Study 1, P10) are byte-identical, so this copy holds 121 recordings.

## Conversion to BIDS

Each source FIF file was written as BrainVision (32-bit float, microvolts) without resampling, filtering or
re-referencing. Sex comes from `MetaInfo.csv` of the source; age is not shared in the source.
The per-session behavioural tables (CSV) and the analysis code remain available at the source record.

## License and citation

CC-BY-4.0. Please cite the source dataset (https://doi.org/10.57760/sciencedb.017mw) and the associated
preprint, "Replay of factorized temporal journey" (https://doi.org/10.21203/rs.3.rs-6112006/v1).

## Ethics approval

> The study was approved by the Duke Kunshan University (Permission code: FWA00021580) and SAHZU IRB committee (Permission code: IR2020001335) on Human Research.

(Quoted from the preprint, https://doi.org/10.21203/rs.3.rs-6112006/v1.)

## Citation and contact

Xuanlong Zhu, Hongjie Jiang, Chenyang Li, Kai Pan, Shaomin Zhang, Sze Chai Kwok. "Data and code for \"Replay of factorized temporal journey\"" (ScienceDB v1, https://doi.org/10.57760/sciencedb.017mw). https://www.scidb.cn/detail?dataSetId=7cd364028693412abbee8f2d0d01807e.

## Licence and ethics status (2026-12-02)

- Licence recorded for this deposit: CC-BY-4.0. DataCite confirms CC BY 4.0 (CC-BY-4.0) for ScienceDB record 10.57760/sciencedb.017mw, matching this deposit.
- Ethics approvals recorded in dataset_description.json: The study was approved by the Duke Kunshan University (Permission code: FWA00021580) and SAHZU IRB committee (Permission code: IR2020001335) on Human Research. (researchsquare_pdf:10.21203/rs.3.rs-6112006/v1).

## At a glance

- 26 participant(s); task(s): temporaljourney.
