# pGlycompare

**Please download the latest version of ApuQuant in the release area on the right.**

## Overview

pGlycompare is a glycoproteomics tool that uses identifications from pGlyco or MSFragger-Glyco to quantify intact glycopeptides and proteins across data-dependent acquisition (DDA) runs. It supports both label-free and isotope-labeled experiments, including SILAC. The resulting intensity matrices help researchers compare protein abundance and site-specific glycosylation across samples.

## Demo datasets

[Download the demo datasets from Google Drive](https://drive.google.com/drive/folders/1raSZlhGMgJrZ8deIpj1qBITv27f5yd3Q).

Each dataset includes three HeLa8 RAW files and the corresponding pGlyco 3.1 identification results. You can run either demo without repeating the database search.

| Dataset | Samples | Quantitation setting |
| --- | --- | --- |
| Label-free | Three technical replicates | `LabelFree` |
| SILAC-labeled | Three time points (1, 4, and 12 hours) | `Label` |

## Computer configuration

- **Operating system** — 64-bit Windows.
- **Memory** — Adjust the number of parallel processes to fit the available RAM. Use fewer processes if memory is limited.
- **Storage** — Each demo is approximately 2.1 GB compressed and 2.9 GB extracted. Allow additional space for the software, temporary files, and results.

## GUI quick start

Extract the software package and the demo dataset you want to analyze. Keep the software files and subfolders together, then double-click `pGlycompare_UI.exe`.

1. **Data** — Click **Add RAW Files** and select all three RAW files from one demo dataset.
2. **Identification result** — Select **pGlyco**, set the false discovery rate (FDR) threshold, and click **Add Files** to load `pGlycoDB-GP-FDR-Pro.txt` from the same dataset. For your own MSFragger-Glyco data, select **MSFragger-Glyco** and load the corresponding `psm.tsv` file.
3. **Quantification** — Enable retention time calibration. The recommended number of bins equals the gradient length in minutes. Set **Type of Quantitation** to `LabelFree` or `Label` as shown above. For SILAC, also specify the multiplicity and isotope labels.
4. **Run** — Set the number of processes, choose an output folder, and click **Run**. Keep the application open until the analysis finishes. You can monitor progress on the **Log** page.

For step-by-step instructions with screenshots, see the **pGlycompare Manual** (slides 8–13 for label-free data and 14–20 for labeled data).

## Output files

The three main output files can be opened in Excel.

| File | Contents |
| --- | --- |
| `pGlycompare.glycopeptide.list` | Glycopeptide intensity matrix with protein, peptide sequence, glycan, glycosylation site, and modification annotations |
| `pGlycompare.protein.list` | Protein intensity matrix across samples |
| `pGlycompare.spectra.list` | Match scores, intensities, and retention times for individual spectrum matches |
