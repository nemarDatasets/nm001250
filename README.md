[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001250-blue)](https://doi.org/10.82901/nemar.nm001250)

# EEG signatures of contextual influences on visual search with real scenes

## What this dataset is

BIDS (raw) EEG dataset: EEG signatures of contextual influences on visual search with real scenes. This deposit contains 13 participant(s); 13 EEG recording(s); task(s): exp07. Source record: https://data.mendeley.com/datasets/4t6hjv3cm6/2.
This BIDS dataset contains 13 recordings (13 BDF) from 13 subject labels, 15.3 h of data in total (measured from the file headers).


## Citation and contact

Amir Meghdadi. "EEG signatures of contextual influences on visual search with real scenes". https://data.mendeley.com/datasets/4t6hjv3cm6/2. This deposit packages that release into BIDS format.

## Source
Upstream record: EEG signatures of contextual influences on visual search with real scenes, https://doi.org/10.17632/4t6hjv3cm6.2 (version 2, CC-BY-4.0), retrieved 2026-12-06.
Associated publication: https://doi.org/10.1007/s00221-020-05984-8
Participant count: the upstream record's description states no participant count (its other files or its paper may); the 13 subject labels come from the upstream file and folder names, and no mapping of labels to participants was added or inferred.

## What was converted
- Every EEG/physiological recording in BDF format found in the upstream record, one BIDS recording per upstream file. Subject, session, task and run labels come from the upstream file and folder names.
- EDF/BDF files are copied unmodified (no filtering, resampling or channel removal); only the header date, patient and recording fields were anonymised.

## What was left out
Everything that is not a raw recording is not part of this deposit. See the upstream record above for those files. No per-subject demographics were added: `participants.tsv` lists the subject labels only.

## Conversion

Packaged as BIDS EEG (`DatasetType`: `raw`) with BIDS sidecars with original recordings packaged into BIDS. Sidecar sampling frequency: 512.0 Hz.

## Licence and ethics status (2026-12-06)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json (from Meghdadi et al., Exp Brain Res 2021, doi:10.1007/s00221-020-05984-8): The experimental protocol was approved by the UCSB Human Subjects Committee (protocol number 15-18-0468); all participants signed IRB-approved consent forms.

## At a glance

- 13 participant(s); 13 EEG recording(s); task(s): exp07; device (sidecar): Biosemi; sampling 512.0 Hz (raw recordings packaged into BIDS; details in Conversion above).

## Ethics

From Meghdadi et al. (2021, Experimental Brain Research, doi:10.1007/s00221-020-05984-8): The experimental protocol was approved by the UCSB Human Subjects Committee (protocol number 15-18-0468). All participants signed consent forms approved by the IRB for participation and publication.
