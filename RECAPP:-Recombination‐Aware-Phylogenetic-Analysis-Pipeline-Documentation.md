
## _RECAPP is designed to perform phylogenetic analysis on assemblies of paired end Illumina sequences (fasta) and annotated assemblies (Gff3), taking into consideration recombination events, and returning returning recombination-masked phylogenetic analysis._

<br>
Sections:

- [RECAPP Overview](https://github.com/DOH-HNH0303/public_health_bioinformatics_waphl/wiki/RECAPP:-Recombination%E2%80%90Aware-Phylogenetic-Analysis-Pipeline-Documentation/wiki#-recapp-overview)
- [Limitations and Notes](https://github.com/DOH-HNH0303/public_health_bioinformatics_waphl/wiki/RECAPP:-Recombination%E2%80%90Aware-Phylogenetic-Analysis-Pipeline-Documentation/wiki#-limitations-and-notes)
- [Pipeline Input Descriptions](https://github.com/DOH-HNH0303/public_health_bioinformatics_waphl/wiki/RECAPP:-Recombination%E2%80%90Aware-Phylogenetic-Analysis-Pipeline-Documentation/wiki#-pipeline-input-descriptions)
- [Pipeline Outputs](https://github.com/DOH-HNH0303/public_health_bioinformatics_waphl/wiki/RECAPP:-Recombination%E2%80%90Aware-Phylogenetic-Analysis-Pipeline-Documentation/wiki#-pipeline-outputs)
- [Getting Started: Setting up and Running RECAPP](https://github.com/DOH-HNH0303/public_health_bioinformatics_waphl/wiki/RECAPP:-Recombination%E2%80%90Aware-Phylogenetic-Analysis-Pipeline-Documentation/wiki#-getting-started:-setting-up-and-running-recapp)
- [Test Dataset](https://github.com/DOH-HNH0303/public_health_bioinformatics_waphl/wiki/RECAPP:-Recombination%E2%80%90Aware-Phylogenetic-Analysis-Pipeline-Documentation/wiki#-test-dataset)

### RECAPP Overview

<br>

![image](https://github.com/DOH-HNH0303/public_health_bioinformatics_waphl/assets/88352855/1c8ff60d-50eb-46fc-a351-18916109d323)


The Recombination-Aware Phylogenetic Analysis Pipeline performs the following steps:

1. **Phylogenetic Inference of all sequences provided _(optional)_**
   - Conducts pan-genome sequence alignment using the `ska` tool.
   - Performs recombination detection and filtering using `gubbins`.
   - Masks recombinant regions in the alignment when detected
   - Generates a core SNP matrix using the `kSNP4` tool.
   - Constructs a phylogenetic tree using the `iqtree` tool.
   
2. **Clade Analysis**
   - Splits the dataset into clades based on the specified SNP threshold or by a given categorical value such as ST type.
   - Detects and masks found recombination
   - Masks recombinant regions in clade alignments when detected
   - Performs analysis on the presence and absence of genes using `pirate`.
   - Plot for each clade with a phylogenetic tree, gene presence/absence, and detected recombination.


### Pipeline Input Descriptions

The pipeline takes the following inputs:

- `assembly_fasta`: An array of input assembly FASTA files.
- `assembly_gff`: An array of corresponding GFF annotation files.
- `declared_cluster`: Array of categorical values (ST type, epi metadata, etc).
- `samplename`: Array of sample names.
- `reference_genome`: Reference genome file in FASTA format.
- `cluster_name`: Name of the cluster or analysis group.
- `iqtree_model`: Model to use for [IQ-TREE](http://www.iqtree.org/doc/) (default: "MFP").
- `snp_clade`: _(optional)_ SNP threshold for clade splitting.
- `filter_perc`: Filtering percentage for [Gubbins](https://github.com/nickjcroucher/gubbins) (default: 35.0).

### Pipeline Outputs

The pipeline produces the following outputs of interest:

- SNP matrices
- Gubbins recombination analysis results
- Masked FASTA files _(when recombination has been detected)_
- Phylogenetic trees
- Clade-specific results and trees
- Plot with phylogenetic tree, gene presence/absence, and recombination for each clade

<br><br>
### Getting Started: Setting up and Running RECAPP

We recommend running Theiagen's [TheiaProk](https://theiagen.notion.site/TheiaProk-Workflow-Series-84669cea2676474ba896ac334ae4bca1) or the CDC's [PHoeNIx](https://github.com/CDCgov/phoenix/wiki/Running-PHoeNIx-on-Different-Systems/#running-phoenix-v201-on-terra) on paired-end Illumina reads to generate the input fasta and gff files needed as input for RECAPP. To prevent over-masking of recombination, run RECAPP only on highly related bacterial datasets.

![image](https://github.com/DOH-HNH0303/public_health_bioinformatics_waphl/assets/88352855/3a9279ab-a352-4288-a126-9dee75ce46c1)

<br>

1. Import the workflow to your desired workspace on Terra.bio from the [dockstore repository](https://dockstore.org/workflows/github.com/DOH-HNH0303/public_health_bioinformatics_waphl/RECAPP:v1.0.1?tab=versions). 

2. In Terra.bio, select your samples in the data tab for processing and click "open with" to select the imported RECAPP workflow.

3. Define your input parameters including pipeline version. Please select the most recent released version (not main) to run.
Minimum to run analysis on input data as a single clade:
- `assembly_gff`
- `cluster_name`
- `samplename`

Additional Input Needed to perform separate analysis for clades defined by categorical value (predetermined cluster number, ST type, etc.):
- `declared_cluster`

Analysis of an entire dataset can be generated in addition to the by-clade analysis with some additional input:
- `assembly_fasta`
- `reference_genome`

Other input of interest:
- `iqtree_model`
- `snp_clade` 
- `filter_perc`. Call the `recomb_aware_phylo_analysis` workflow with the provided inputs.

4. After running the pipeline, you'll receive various outputs including the alignment, phylogenetic trees, and summarized results which will populated the data table for your dataset.

5. Check the output files and directories to access the generated phylogenetic trees and summary information.


### Limitations and Notes

- If no core SNP matrix is produced, a note indicating this will be generated.
- Clade analysis is not performed on clades with less than 2 sequences
- The pipeline captures tool versions used in the analysis.


### Test Dataset
1.Download the test dataset [sheet](https://github.com/DOH-HNH0303/public_health_bioinformatics_waphl/blob/main/tests/data/RECAPP/legionella_pneumo_s1.tsv) and upload to the data tab on Terra.bio. 

2. Download the fastq files for test dataset with the [SRA_FETCH_PHB](https://dockstore.org/workflows/github.com/theiagen/public_health_bioinformatics/SRA_Fetch_PHB:main?tab=info) workflow

3. Run [TheiaProk_Illumina_SE_PHB](https://dockstore.org/workflows/github.com/theiagen/public_health_bioinformatics/TheiaProk_Illumina_SE_PHB:v1.0.0?tab=info) on the downloaded fastq to generate the assembly fasta and gff files used in RECAPP.

4. Go to the set table for your test dataset, select your dataset that refers to all sequences in the test dataset, and open with the RECAPP workflow.

5. Set the version of RECAPP to the most recent version of the pipeline. Set the following attributes in the table below:

| Variable            | Attribute                                        |
|---------------------|--------------------------------------------------|
| assembly_gff        | this<your_data_set_table>s.prokka_gff            |
| declared_cluster    | this.<your_data_set_table>s.legsta_predicted_sbt |
| cluster_name        | this.<your_data_set_table_id>                    |
| samplename          | this.<your_data_set_table>s.<your_data_table_id> |
| only_clade_analysis | true                                             |
<br>

5. Run the pipeline




---
