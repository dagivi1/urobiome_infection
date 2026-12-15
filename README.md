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
├── 05_figures/                  
│   ├── fig1.R
│   └── ...
└── README.md
```

## Getting started

### Requirements

- Linux (analysis performed on Ubuntu X.X), 48 CPU cores, 1400 GB RAM
- Conda/Mamba
- R >= 4.4 and Python >= 3.7

### Software

| Step | Tool | Version | Used for |
|------|------|---------|----------|
| Assembly and binning | [ATLAS](https://github.com/metagenome-atlas/atlas) | v.2.18.1 | QC, assembly, binning |
| Taxonomic profiling | [MetaPhlAn](https://github.com/biobakery/MetaPhlAn) | v4.0 | Read-based profiles |
| Contig/MAGs taxonomy profiling | [CAT/BAT/RAT](https://github.com/MGXlab/CAT_pack), [kMetaShot](https://github.com/gdefazio/kMetaShot) | v.6.1, v.2.0 | Taxonomic classification of contigs and MAGs |
| Phylogeny prediction | [GTDB-Tk](https://github.com/Ecogenomics/GTDBTk) | v.2.4.0 (GTDB r220) | Phylogeny |
| Pathogenicity | [PathogenFinder2](https://github.com/genomicepidemiology/PathogenFinder2) | v.0.5 | Predicted human pathogenic potential |
| AMR | [RGI](https://github.com/arpcard/rgi) [CARD](https://card.mcmaster.ca/) | v.6.0.5 (CARD v.3.2.7) | Resistance gene prediction |
| E. coli typing | [ClermonTyping](https://github.com/A-BN/ClermonTyping) | v.24.02 | Phylogroups |
| Population structure | [PopPUNK](https://github.com/bacpop/PopPUNK), [Mashtree](https://github.com/lskatz/mashtree) | v.2.7.6, v.1.4.6 | Genome clustering, trees |
| Pangenome | [Panaroo]() | v.1.5.2 | Pangenome analysis |
| Functional annotation | [eggNOG-mapper](https://github.com/eggnogdb/eggnog-mapper/tree/v2), [DIAMOND](https://github.com/bbuchfink/diamond) | v.2.1.13, v.2.0.15 | Gene annotation |

**R packages:** phyloseq, mia, vegan, ggplot2, ggtree, ggtreeExtra (versions in `renv.lock` or `sessionInfo.txt`)

**Python packages:** 

## Running the analysis

This repository provides the **code and example commands used in the paper**, organized by analysis step. It is **not an automated pipeline**: the tools listed above are not bundled and must be installed separately by the user, following each tool's own documentation. Each step folder contains a `README.md` with the commands we used, which can be adapted to your data, paths, and computing environment.

### Installing the tools

We recommend creating **one conda/mamba environment per tool** (or per group of compatible tools). Many of these tools have conflicting dependencies, so separate environments avoid version clashes and make it easy to reproduce a single step.

For example:

```bash
mamba create -n gtdbtk -c conda-forge -c bioconda gtdbtk=2.4.0
mamba activate gtdbtk
```

### Using the example commands

1. Install the tools needed for the step you want to reproduce.
2. Open the `README.md` in the step folder and replace the placeholders (for example `<sample>`, `<input_dir>`) with your own paths.
3. Run the commands in the order given. Parameters that differ from the defaults are marked in each example.

Computing requirements depend on the step. The assembly, GTDB-Tk, and annotation steps are the most demanding. Our analysis was run on 48 CPU cores with 1400 GB RAM, but most steps need much less.

