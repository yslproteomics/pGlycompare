# pGlycompare

**Please download the latest version of pGlycompare from the [Releases](https://github.com/yslproteomics/pGlycompare/releases/latest) on the right.**

## Overview

pGlycompare is a glycoproteomics data analysis tool that reads identification results from existing glycoproteomics software (e.g., pGlyco or MSFragger-Glyco) and performs quantitative analysis of intact glycopeptides and proteins across DDA runs. It supports both label-free and isotope-labeled quantification (e.g., SILAC), enabling comparative analysis of site-specific glycosylation and protein abundance across samples for downstream differential and bioinformatics analyses.

## Demo datasets

The demo datasets have been deposited to the ProteomeXchange Consortium via the iProX partner repository under the project accession [IPX0022188000](https://www.iprox.cn/page/project.html?id=IPX0022188000).

Each dataset includes three HeLa8 RAW files and the corresponding pGlyco 3.1 identification results. You can run either demo without repeating the database search.

| Dataset | Samples | Quantitation setting | iProX accession |
| --- | --- | --- | --- |
| Label-free | Three technical replicates | `LabelFree` | [IPX0022188001](https://www.iprox.cn/page/subproject.html?id=IPX0022188001) |
| SILAC-labeled | Three time points (1, 4, and 12 hours) | `Label` | [IPX0022188002](https://www.iprox.cn/page/subproject.html?id=IPX0022188002) |

## Computer configuration

- **Operating system** — 64-bit Windows.
- **Memory** — Adjust the number of parallel processes to fit the available RAM. Use fewer processes if memory is limited.
- **Storage** — Each demo is approximately 2.1 GB compressed and 2.9 GB extracted. Allow additional space for the software, temporary files, and results.

## GUI Operation Usage

Please read “Manual for pGlycompare.pdf” to learn the usage of pGlycompare after downloading and decompressing the latest version of pGlycompare.
