# RCAL

Official repository for the paper:

**UAV–Satellite Cross-View Geo-Localization with Multi-Angle Observations and Retrieval Contribution-Aware Learning**

Guang Fu, Chun Liu, Linlin Zhu, and Shiwei Fu

*ISPRS International Journal of Geo-Information*

## Overview

Retrieval Contribution-Aware Learning (RCAL) is a training framework for UAV–satellite cross-view geo-localization.

RCAL evaluates the conditional retrieval contribution of individual UAV observations and combines it with prototype impact to guide selective supervision during training.

The original single-image retrieval pipeline is retained during inference without introducing additional encoder parameters or per-image computation.

## Code Availability

The source code and experimental materials are currently being organized and documented for public release.

The implementation, training and evaluation instructions, and experimental configurations will be made available in this repository.

## Datasets

The experiments are conducted on the following publicly available datasets:

- [University-1652](https://github.com/layumi/University1652-Baseline)
- [SUES-200](https://github.com/Reza-Zhu/SUES-200-Benchmark)

## Acknowledgments

Our implementation builds upon [MFRGN](https://github.com/ytao-wang/MFRGN).

We thank the authors for making their implementation publicly available.
