[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001505-blue)](https://doi.org/10.82901/nemar.nm001505)

# Unveiling Cognitive Interference: fNIRS Insights into Post-Stroke Aphasia during Stroop Tasks

## Overview

This BIDS dataset (`nm001505`) contains NIRS recordings converted to BIDS format.
- **Authors**: lu, chong
- **License**: CC-BY-4.0
- **Source**: https://data.mendeley.com/datasets/3r8x3zh458/3

## Dataset Summary (Verified from BIDS Files)

- **Participants**: 30 (`sub-*` directories)
- **Sessions**: None (single-session layout)
- **Recordings**: 30
- **Modalities / Data Types**: NIRS
- **File Formats**: SNIRF
- **Tasks**: stroop
- **Channel Counts**: 106
- **Sampling Rates**: 10.0 Hz

## Organization

Data are organized in standard BIDS layout with per-subject directories (`sub-*`), modality subdirectories (`nirs`), `participants.tsv`, `dataset_description.json`, and `CHANGES`.

## Event Mapping

The source paper (doi:10.1155/np/1456201) describes neutral, congruent, and incongruent Stroop conditions, but the converted event labels in this release do not preserve a verifiable mapping to those three conditions, so condition-level mappings cannot be recovered from the released labels.
