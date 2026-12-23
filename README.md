# pGlycompare

**Please download the latest version of ApuQuant in the release area on the right.**

## Overview

pGlycompare is a glycoproteomics data analysis tool that reads identification results from existing glycoproteomics software (e.g., pGlyco or MSFragger-Glyco) and performs quantitative analysis of intact glycopeptides and proteins across DDA runs. It supports both label-free and isotope-labeled quantification (e.g., SILAC), enabling comparative analysis of site-specific glycosylation and protein abundance across samples for downstream differential and bioinformatics analyses.

## Demo datasets

[Download the demo datasets from Google Drive](https://drive.google.com/drive/folders/1raSZlhGMgJrZ8deIpj1qBITv27f5yd3Q).

The demo dataset has been deposited to the [ProteomeXchange Consortium](https://proteomecentral.proteomexchange.org) via the iProX partner repository. You can [download the demo dataset](https://www.iprox.cn/page/project.html?id=IPX0022188000) for testing and using pGlycompare.

Each dataset includes three HeLa8 RAW files and the corresponding pGlyco 3.1 identification results. You can run either demo without repeating the database search.

| Dataset | Samples | Quantitation setting |
| --- | --- | --- |
| Label-free | Three technical replicates | `LabelFree` |
| SILAC-labeled | Three time points (1, 4, and 12 hours) | `Label` |

## Computer configuration

- **Operating system** — 64-bit Windows.
- **Memory** — Adjust the number of parallel processes to fit the available RAM. Use fewer processes if memory is limited.
- **Storage** — Each demo is approximately 2.1 GB compressed and 2.9 GB extracted. Allow additional space for the software, temporary files, and results.

## GUI Operation Usage

Please read “Manual for pGlycompare.pdf” to learn the usage of pGlycompare after downloading and decompressing the latest version of pGlycompare.
