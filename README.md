[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001152-blue)](https://doi.org/10.82901/nemar.nm001152)

# PSG-IPA: A PolySomnoGraphic Inter-scorer Performance Assessment database

## What this dataset is

BIDS (raw) EEG dataset: PSG-IPA: A PolySomnoGraphic Inter-scorer Performance Assessment database. This deposit contains 20 participant(s); 20 EEG recording(s); task(s): eegarousals, limbmovements, respiration, sleepstages. Source record: https://physionet.org/content/psg-ipa/1.0.0/.
This dataset, named PolySomnoGraphic Inter-scorer Performance Assessment (PSG-IPA) database, comprises 20 polysomnography (PSG) recordings and related multi-expert scoring annotations. It was utilized in a study to evaluate inter-scorer variability, specifically assessing reliability and scoring times associated with various PSG review tasks. The study also aimed to compare the impact of computer-assisted (semi-automatic) scoring versus unassisted visual analysis on these factors. The dataset includes recordings of common raw PSG signal activity, such as electroencephalography (EEG), electrooculography (EOG), electromyography (EMG) of both the chin and lower limbs, electrocardiography (ECG), and various respiratory derivations. Each recording is accompanied by both manual and computer-assisted scorings, performed by 12 independent expert sleep technologists. This comprehensive resource offers significant value for further research into PSG inter-scorer variability, as well as for the development and performance assessment of automated sleep stage and event detection algorithms.

This BIDS dataset contains 20 recordings (20 EDF) from 20 subject labels, 153.4 h of data in total (measured from the file headers).


## Citation and contact

Diego Alvarez-Estevez. "PSG-IPA: A PolySomnoGraphic Inter-scorer Performance Assessment database". https://physionet.org/content/psg-ipa/1.0.0/. This deposit is a signal-identical BIDS conversion of that release.

## Source
Upstream record: PSG-IPA: A PolySomnoGraphic Inter-scorer Performance Assessment database, https://doi.org/10.13026/esx0-nw71 (CC-BY-4.0), retrieved 2026-12-05.
Associated publication: https://doi.org/10.1371/journal.pone.0275530
Participant count: the upstream record lists 20 PSG recordings in four groups of five (cohort table 5, 5, 5, 5; 20 in total) and the associated paper states that the 20 recordings come from an equal number of different subjects; the tree has one subject label per recording (20), made of the group folder name and the upstream recording number.

## What was converted
- Every EEG/physiological recording in EDF, BDF, BrainVision or WFDB format found in the upstream record, one BIDS recording per upstream file. Subject, session, task and run labels come from the upstream file and folder names.
- EDF/BDF files are copied unmodified (no filtering, resampling or channel removal); only the header date, patient and recording fields were anonymised.
- The upstream record holds four groups of five recordings (folders EEG_arousals, Limb_movements, Resp_events and Sleep_stages, one scoring task per group); the recording names (SN1 to SN5) repeat in every group, so the folder name is put in front of the number in the subject label (for example `sub-EEGarousalsSN1`).
- The scoring annotation files of the upstream record (manual, semi-automatic and automatic scorings by 12 scorers, stored in `Annotations/` folders as EDF, text and XML) are not included.

## What was left out
Everything that is not a raw recording is not part of this deposit. See the upstream record above for those files. No per-subject demographics were added: `participants.tsv` lists the subject labels only.

## Conversion

Packaged as BIDS EEG (`DatasetType`: `raw`) with BIDS sidecars without altering the underlying signal values. Sidecar sampling frequency: 256.0 Hz.

## Licence and ethics status (2026-12-05)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: The study obtained approval of the local Medical Ethics Committee (Medisch Ethische Toestsingscomissie Zuidwest Holland) under code MTEC-19-065, who considered that the protocol did not fall under the scope of the Medical Scientific Research Involving Human Subjects Act (WMO). (statement of the PhysioNet record, section Ethics).

## At a glance

- 20 participant(s); 20 EEG recording(s); task(s): eegarousals, limbmovements, respiration, sleepstages; device (sidecar): n/a; sampling 256.0 Hz (conversion is signal-identical; details in Conversion above).
