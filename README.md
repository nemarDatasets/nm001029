[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001029-blue)](https://doi.org/10.82901/nemar.nm001029)

# Replication Data for: Remove electrical stimulus artifact in local field potential recorded from subthalamic nucleus by using manifold denoising

## What this dataset is

Semi-realistic subthalamic nucleus (STN) local field potential (LFP) benchmark dataset from 5 patients with advanced Parkinson's disease undergoing bilateral STN deep brain stimulation (DBS) lead implantation at Chang Gung Memorial Hospital (`sub-01` through `sub-05`), released on Harvard Dataverse (Version 1.0) with Liu et al. (2024, *Journal of Neuroscience Methods*, doi:10.1016/j.jneumeth.2023.110038) to validate the SMARTA manifold-denoising electrical stimulus artifact removal algorithm.

Each ~60 s recording pairs two bipolar STN LFP channels sampled at 22,000 Hz: `STN_bipolar_orig` (base human STN LFP recorded without stimulation, source variable `x_ori`) and `STN_bipolar_stim` (semi-realistic DBS-contaminated LFP, source variable `x_add`, formed by adding electrical stimulation artifacts recorded in an agar brain phantom during the 10-50 s interval).

## Source and license

- Source record: https://dataverse.harvard.edu/citation?persistentId=doi:10.7910/DVN/BN1PIR (Harvard Dataverse, Version 1.0, `doi:10.7910/DVN/BN1PIR`)
- License on the source record: CC0-1.0
- Primary publication: Liu T-C et al. *Removal of electrical stimulus artifact in local field potential recorded from subthalamic nucleus by using manifold denoising.* Journal of Neuroscience Methods (2024), https://doi.org/10.1016/j.jneumeth.2023.110038

## Contents

- Participants: 5 (`sub-01` through `sub-05`).
- Sessions and runs: 45 continuous BrainVision recordings (`ieeg/`), organized as 5 participants x 3 sessions (`ses-01`, `ses-02`, `ses-03`) x 3 runs (`run-01`, `run-02`, `run-03`), task `dbsstim`, ~60.00-60.01 s each (0.750 h total).
- Sampling rate: 22,000 Hz (`PowerLineFrequency` 50 Hz; `iEEGReference`: `bipolar`).
- Channels: 2 channels per recording (`STN_bipolar_orig` and `STN_bipolar_stim`; 90 channels across all runs; typed `SEEG`, units `uV`).

## Conversion

Each source MATLAB `.mat` file (`semiReal_bipolar_Iter_*.mat`, containing `x_ori`, `x_add`, and `fs`) was converted without filtering, resampling, or rescaling into a 2-channel continuous BrainVision file (`STN_bipolar_orig` from `x_ori`, `STN_bipolar_stim` from `x_add`) at 22,000 Hz. The source PDF (`Description of dataset.pdf`) is not redistributed in this deposit and remains available on Harvard Dataverse.

## Known limitations

- Semi-realistic benchmark data: `STN_bipolar_stim` contains agar-phantom electrical stimulation artifacts superimposed onto human resting STN LFP between 10 s and 50 s of each ~60 s recording.
- No `*_events.tsv` files are included (stimulation window timing is described in the Dataverse notes rather than stored as discrete markers).
- Electrode coordinates (`*_electrodes.tsv` / `*_coordsystem.json`) are not provided by the source (`n/a`).
- `participants.tsv` lists `participant_id` only; clinical details are reported in Table 1 of the published article.

## Ethics

> Five patients undergoing bilateral STN DBS implantation for the treatment of advanced PD were recruited (CGMH-IRB No. 202300360B0). Clinical details of those patients are presented in Table 1. The details of the surgical procedures have been described in Chen et al. (2021). All such procedures were performed at Chang Gung Memorial Hospital, Linkou, Taoyuan, Taiwan, between 2020 and 2021.

Source: Liu et al. (2024), *Journal of Neuroscience Methods*, https://doi.org/10.1016/j.jneumeth.2023.110038.

## Citation and contact

Liu, Tzu-chi. "Replication Data for: Remove electrical stimulus artifact in local field potential recorded from subthalamic nucleus by using manifold denoising". Harvard Dataverse, Version 1.0, https://dataverse.harvard.edu/citation?persistentId=doi:10.7910/DVN/BN1PIR, and *Journal of Neuroscience Methods* (2024), https://doi.org/10.1016/j.jneumeth.2023.110038.

## At a glance

- 5 participant(s); 15 sessions; 45 BrainVision recording(s); 2 bipolar channels at 22,000 Hz; 0.750 h total; task(s): dbsstim (conversion is converted from upstream recordings; details in Conversion above).
