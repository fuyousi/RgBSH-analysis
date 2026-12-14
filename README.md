# Bile salt hydrolases in *Ruminococcus gnavus*

This project examines the diversity of *Ruminococcus gnavus* bile salt hydrolases (RgBSHs) and their roles in bile acid conjugation and hydrolysis. This repository provides the representative protein sequences and multiple sequence alignment used in Figure 1.

## Representative proteins

The [FASTA file](sequences/RgBSH_C1_C2_representatives.fasta) contains one representative protein from each of the two clusters identified with MMseqs2 at 95% amino acid sequence identity.

| Cluster | Genome assembly | Protein ID | Length (amino acids) |
| --- | --- | --- | ---: |
| C1 | GCA_028828595.1 | KABIOA_01807 | 329 |
| C2 | GCA_046940915.1 | BCNNOB_01493 | 325 |

The first identifier in each FASTA header matches the corresponding sequence label in the alignment.

## Multiple sequence alignment

The [MEGA alignment](phylogeny/RgBSH_alignment_135.meg) contains 135 RgBSH protein sequences aligned across 329 positions. We used this alignment to infer the maximum-likelihood tree in MEGA11 with the JTT model and 999 bootstrap replicates. The tree illustrates sequence relationships. MMseqs2 defined cluster membership.
