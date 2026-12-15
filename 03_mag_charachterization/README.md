# 03 MAG characterization: Phylogeny, pathogenicity and antimicrobial resistance

The MAGs recovered from all studies using the ATLAS pipeline were combined into a single collection for downstream genomic characterization. 

## 1. Phylogenetic analysis using GTDB-Tk

Phylogenetic placement of all MAGs was performed using GTDB-Tk with its de novo workflow. All MAGs from the different studies were included in the same analysis.

```bash
gtdbtk de_novo_wf \
    --genome_dir /path/to/mags \
    --bacteria \
    --outgroup_taxon p__Bacteroidota \
    --out_dir out_dir \
    --cpus threads \
    -x .fasta
```

## 2. Pathogenicity prediction using PathogenFinder 2

The pathogenicity potential of each MAG was predicted using PathogenFinder 2. Predictions were performed individually for each MAG using the genome as input.

```bash
pathogenfinder2 predict \
    -i mag_file \
    -f genome \
    -o output_dir \
    --embedProteome map \
    --attProteins align \
    --dbProteins /path/to/db
```

## 3. Antimicrobial resistance profiling using RGI

Antimicrobial resistance genes were identified using the Resistance Gene Identifier (RGI) from the CARD database. RGI was run individually for each MAG using its nucleotide sequence as input.

```bash
rgi main \
    --input_sequence mag \
    --output_file amr.txt \
    --local \
    --clean \
    --include_nudge \
    -t contig \
    --low_quality \
    --num_threads threads
```

The resulting outputs were used to characterize the AMR gene content of the MAG collection and compare resistance profiles across taxonomic groups.
