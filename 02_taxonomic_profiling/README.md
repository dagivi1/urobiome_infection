 # 02. Taxonomic profiling: reads

Read-based taxonomic profiles were generated from the QC reads (output of ATLAS) with [MetaPhlAn](https://github.com/biobakery/MetaPhlAn) (v4.0). For all options, see the MetaPhlAn documentation. As in the previous step, we recommend running this **one study at a time**.

## 1. Profile each sample

```bash
metaphlan <path/to/qc/sample_R1.fastq.gz>,<path/to/qc/sample_R2.fastq.gz> \
  --input_type fastq \
  --nproc <threads> \
  --mapout <sample>.bowtie2.bz2 \
  -o <sample>_profiled.txt \
  --db_dir <path/to/metaphlan_db>
```

## 2. Merge the profiles

```bash
merge_metaphlan_tables.py *_profiled.txt > output/merged_abundance_table.txt
```

The merged table contains the relative abundances of all samples of the study. Tables from different studies were combined in R (see `05_figures`).
