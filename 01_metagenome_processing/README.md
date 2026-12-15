# 01. Metagenome processing

Reads were processed with [ATLAS](https://github.com/metagenome-atlas/atlas) (v2.18.1): quality control, host removal, assembly, and binning into MAGs. The example below shows how we ran it. For all options, see the [ATLAS documentation](https://metagenome-atlas.readthedocs.io).

We recommend downloading and processing the data **one study at a time**, with one ATLAS project per study, which keeps runs manageable.

## 1. Download raw reads

Reads were downloaded from the SRA with SRA Toolkit, for example for one BioProject:

```bash
esearch -db sra -query <BioProject_ID> | efetch --format runinfo \
  | cut -d ',' -f 1 | grep -E 'SRR|ERR' \
  | xargs fastq-dump --split-files --gzip
```

(`fasterq-dump` can be used instead of `fastq-dump` for faster downloads.)

## 2. Initialize the ATLAS project

```bash
atlas init --db-dir <path/to/databases> <path/to/study/reads>
```

This creates the `config.yaml` and the sample table (`samples.tsv`) in the working directory. Check that the sample names are correct before running.

## 3. Settings we changed in `config.yaml`

All other settings were left at their defaults. These can all be modified in `config.yaml`:

- **Host reference genome:** we added a human reference genome to remove host reads. We recommend this step for urine samples.
- **Assembly and binning:** we used metaSPADES and VAMB respectively.
- **Computing resources:** threads and memory were adjusted to our server, so set them according to your system.

## 4. Run the pipeline

```bash
atlas run genomes
```

This runs QC, assembly, and binning, and produces the MAGs used in the following steps.****
