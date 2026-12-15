 # 02.1 Taxonomic profiling: reads

Read-based taxonomic profiles were generated from the QC reads (output of ATLAS) with [MetaPhlAn](https://github.com/biobakery/MetaPhlAn) (v4.0). For all options, see the MetaPhlAn documentation. As in the previous step, we recommend running this one study at a time.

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

# 02.2 Taxonomic profiling: Contigs and MAGs

### Using CAT/BAT/RAT

CAT/BAT/RAT can be used to classify contigs and MAGs, as well as to estimate the taxonomic composition and coverage of the assembled sequences by mapping reads back to the assemblies and MAGs.

**1. Contig classification and read mapping**

To obtain taxonomic classifications of contigs and estimate their coverage based on mapped reads, we recommend running CAT for each sample separately. This allows coverage information to be obtained at the sample level and subsequently summarised by study.

```bash
CAT_pack contigs \
    -c /path/to/assembly \
    -d /path/to/db \
    -t /path/to/tdb/tax \
    -o sample.out.CAT \
    -n threads
```

If only taxonomic classification of contigs is required, CAT can instead be run on all assemblies from a study together.

```bash
CAT_pack --mode mcr \
    -b /path/to/bins \
    -c /path/to/assembly \
    -1 /path/to/read1 \
    -2 /path/to/read2 
    -d /path/to/db/db \
    -t /path/to/db/tax \
    --out_prefix sample.out.RAT \
    -n threads \
    --bin_suffix .fasta \
```

**2. MAG classification**

To obtain taxonomic classifications of MAGs, we recommend collecting all MAGs into a single directory and running BAT once across the complete MAG collection. 

```bash
CAT_pack bins \
    -b /path/to/mag_folder \
    -d /path/to/db \
    -t /path/to/tdb/tax \
    -o mag.out.BAT \
    --bin_suffix .fasta \
    -n threads
```

### Using kMetaShot

Alternatively, MAG taxonomic classification can be performed using kMetaShot. We recommend running this analysis on the complete MAG collection.

```bash
kMetaShot_classifier_NV.py \
    -b bins/ \
    -r kMetaShot_reference/kMetaShot_bacteria_archaea.h5 \
    -p threads \
    -o output_dir \
    -a 0.1
```

For further details on the available options and parameters, refer to the respective tool documentation.
