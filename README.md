# Cross-study metagenomics analysis reveals distinct microbial signatures of urinary tract infections

Code to reproduce the results and draft figures of:

> *Title*. bioRxiv (2026). https://doi.org/10.64898/2026.06.17.732905

## Abstract

Urinary tract infections (UTIs) represent a major public health concern, increasingly complicated by rising antibiotic resistance, diminishing treatment efficacy, and increasing prevalence of recurrence. The urinary tract microbiome (urobiome) remains poorly characterized, despite its potential role in UTIs. 

## Overview

1. Metagenomic processing (QC, assembly, binning(MAGs))
2. Taxonomic profiling and analysis
3. MAG taxonomy, phylogeny, pathogenicity, and AMR prediction
4. Pangenome analysis, and virulence
5. Figure generation

## Repository structure

```
.
├── 01_metagenome_processing/    # QC, assembly, binning (ATLAS)
│   └── README.md                # example commands + config
├── 02_taxonomic_profiling/
│   ├── reads/                   # MetaPhlAn profiles, urotype clustering
│   ├── mags/                    # CAT/BAT/RAT, kMetaShot, GTDB-Tk
│   └── README.md
├── 03_mag_characterization/     # phylogeny, pathogenicity, AMR
│   └── README.md
├── 04_pangenome_virulence/      # Panaroo, virulence factors
│   └── README.md
├── 05_figures/                  # R code for each figure
│   ├── fig1.R
│   └── ...
├── envs/                        # conda environment files
└── README.md
```
