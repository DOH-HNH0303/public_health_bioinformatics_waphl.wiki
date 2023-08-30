
This document provides instructions for using the RECAPP. This pipeline is designed to perform phylogenetic analysis on Illumina assemblies (fasta) and annotated assemblies (Gff3), taking into consideration recombination events.

### Pipeline Overview

The Recombination-Aware Phylogenetic Analysis Pipeline performs the following steps:

1. **Phylogenetic Inference of all sequences provided**
   - Conducts pan-genome sequence alignment using the `ska` tool.
   - Performs recombination detection and filtering using `gubbins`.
   - Masks recombinant regions in the alignment when detected
   - Generates a core SNP matrix using the `kSNP4` tool.
   - Constructs a phylogenetic tree using the `iqtree` tool.
   
2. **Clade Analysis**
   - Splits the dataset into clades based on the specified SNP threshold or by a given categorical value such as ST type.
   - Conducts individual phylogenetic analysis for each clade.
   - Performs analysis on the presence and absence of genes using `pirate`.
   - Plot for each clade with a phylogenetic tree, gene presence/absence, and detected recombination.

3. **Results Summarization**
   - Zips and collects the various output files from the pipeline.
   - Captures tool versions used in the pipeline.

### Pipeline Inputs

The pipeline takes the following inputs:

- `assembly_fasta`: An array of input assembly FASTA files.
- `assembly_gff`: An array of corresponding GFF annotation files.
- `samplename`: Array of sample names.
- `reference_genome`: Reference genome file in FASTA format.
- `cluster_name`: Name of the cluster or analysis group.
- `iqtree_model`: Model to use for IQ-TREE (default: "MFP").
- `snp_clade`: _(optional)_ SNP threshold for clade splitting.
- `filter_perc`: Filtering percentage for gubbins (default: 35.0).

### Suggested Use of Pipeline

1. Import the workflow to Terra.bio from the dockstore repository.

2. In Terra.bio, select your samples in the data tab for processing and click "open with" to select the imported RECAPP workflow.

3. Define your input parameters, including `assembly_fasta`, `assembly_gff`, `samplename`, `reference_genome`, `cluster_name`, `iqtree_model`, `snp_clade`, and `filter_perc`. Call the `recomb_aware_phylo_analysis` workflow with the provided inputs.

4. After running the pipeline, you'll receive various outputs including the alignment, phylogenetic trees, and summarized results which will populated the data table for your dataset.

5. Check the output files and directories to access the generated phylogenetic trees and summary information.

### Pipeline Outputs

The pipeline produces the following outputs of interest:

- SNP matrices
- Gubbins recombination analysis results
- Masked FASTA files _(when recombination has been detected)_
- Phylogenetic trees
- Clade-specific results and trees
- Summarized output files
- Plot with phylogenetic tree, gene presence/absence, and recombination for each clade

### Notes

- If no core SNP matrix is produced, a note indicating this will be generated.
- The pipeline captures tool versions used in the analysis.

---
