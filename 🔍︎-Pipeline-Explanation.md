# Script Explanations
Here I will explain the purpose, as well as the input/output of each script.
***Note that {curr_ID} is used to denote whatever value the user has chosen for the "curr_ID" variable at present.
In the example input/output files, I am using the HG00119 file to run through the workflow.

## - Part A -

**Summary:**

This is the script that performs a quality control (QC) check on the raw WES data files using **FastQC** and compiles the results with **MultiQC**.

**Tools**
* FastQC
* MultiQC

**Scripts:**
* A_multiqc_fastqc.sh
* batch_run_A.sh

**Input:**
* Raw WES data files (the files that should have been sftp'd into the `raw_data` folder), with the extension `.fastq.gz`. For example, "HG00119_1.fastq.gz" and "HG00119_2.fastq.gz".

**Output:**
* See the content within the `/1_qual_control/output/{curr_ID}/A_multiqc_fastqc/` folder below
```
.
├── HG00119_1_fastqc.html
├── HG00119_1_fastqc.zip
├── HG00119_2_fastqc.html
├── HG00119_2_fastqc.zip
├── multiqc_data
│   ├── fastqc_adapter_content_plot.txt
│   ├── fastqc_overrepresented_sequences_plot.txt
│   ├── fastqc_per_base_n_content_plot.txt
│   ├── fastqc_per_base_sequence_quality_plot.txt
│   ├── fastqc_per_sequence_gc_content_plot_Counts.txt
│   ├── fastqc_per_sequence_gc_content_plot_Percentages.txt
│   ├── fastqc_per_sequence_quality_scores_plot.txt
│   ├── fastqc_sequence_counts_plot.txt
│   ├── fastqc_sequence_duplication_levels_plot.txt
│   ├── fastqc-status-check-heatmap.txt
│   ├── fastqc_top_overrepresented_sequences_table.txt
│   ├── multiqc_citations.txt
│   ├── multiqc_data.json
│   ├── multiqc_general_stats.txt
│   ├── multiqc.log
│   └── multiqc_sources.txt
└── multiqc_report.html
```

## - Part B -

**Summary:**

This is the script that trims adapters and low-quality bases from the raw `.fastq.gz` files using **TrimGalore**, and performs post-trimming quality checks.

**Tools**
* TrimGalore
* FastQC

**Scripts:**
* B_trimgalore_trim.sh
* batch_run_B.sh

**Input:**
* Raw WES data files (the files that should have been sftp'd into the `raw_data` folder), with the extension `.fastq.gz`. For example, "HG00119_1.fastq.gz" and "HG00119_2.fastq.gz".

**Output:**
* See the content within the `/1_qual_control/output/{curr_ID}/B_trimgalore_trim/` folder below
```
.
├── HG00119
│   ├── HG00119_1_fastqc.html
│   ├── HG00119_1_fastqc.zip
│   ├── HG00119_1.fastq.gz
│   ├── HG00119_1.fastq.gz_trimming_report.txt
│   ├── HG00119_2_fastqc.html
│   ├── HG00119_2_fastqc.zip
│   ├── HG00119_2.fastq.gz
│   └── HG00119_2.fastq.gz_trimming_report.txt
```

## - Part C -

**Summary:**

This is the script that creates a `.dict` sequence dictionary from the human reference genome (`.fa`), required for downstream GATK tools.

**Tools**
* Picard

**Scripts:**
* C_bwa_samtools_index.sh
* batch_run_C.sh

**Input:**
* Human genome reference (version hs37d5) .fa file. In the `./resources/hs37d5/hs37d5.fa` path.

**Output:**
* See the content within the `./resources/hs37d5/` folder below
```
.
└── hs37d5.dict
```

## - Part D -

**Summary:**

This script aligns the trimmed reads to the reference genome using **BWA**, sorts them using **samtools**, and outputs unsorted BAM files.

**Tools**
* BWA-MEM
* Samtools

**Scripts:**
* D_bwa_samtools_align.sh
* batch_run_D.sh

**Input:**
* Raw WES data files (the files that should have been sftp'd into the `raw_data` folder), with the extension `.fastq.gz`. For example, "HG00119_1.fastq.gz" and "HG00119_2.fastq.gz".

**Output:**
* See the content within the `./1_qual_control/processed_data/{curr_ID}/bam` folder below
```
.
└── HG00119.uns
```

## - Part E -

**Summary:**

Fixes read mate-pair information and name-sorts BAM files using Samtools to prepare for coordinate sorting.

**Tools**
* Samtools (for `fixmate` and name sorting)

**Scripts:**
* E_samtools_name_sort.sh
* batch_run_E.sh

**Input:**
* `./1_qual_control/processed_data/{curr_ID}/bam/*.uns` files from Part D. I.e. all the files with the extension smth.uns.

**Output:**
* See the content within the `./1_qual_control/processed_data/{curr_ID}/bam` folder below
```
.
├── HG00119.uns
└── HG00119_fixmate.bam
```

## - Part F -

**Summary:**

Sorts BAM files by coordinate using Samtools. Produces the final input for downstream QC and variant calling.

**Tools**
* Samtools

**Scripts:**
* F_samtools_bam_coord_sort.sh
* batch_run_F.sh

**Input:**
* `./1_qual_control/processed_data/{curr_ID}/bam/*_fixmate.bam` files from Part E. I.e. all the files with the extension smth_fixmate.bam.

**Output:**
* See the content within the `./1_qual_control/processed_data/{curr_ID}/bam` folder below
```
.
├── HG00119.uns
├── HG00119.bam
└── HG00119_fixmate.bam
```
## - Part G -

**Summary:**

This script collects alignment statistics from the processed BAM files using **samtools** and **bedtools**. The statistics help evaluate the quality of the alignment and how well the sequencing data covers the exome capture targets. This is an important step before actually variant calling.

**Tools**
* Samtools
* Bedtools

**Scripts:**
* G_collect_align_stats.sh  
* batch_run_G.sh

**Input:**
* Sorted, duplicate-marked BAM files from Part F:

**Output**
* See the content within the `./1_qual_control/processed_data/{curr_ID}/reports` folder below:
```
.
└── finalbamstats.txt
```

## - Part H -

**Summary:**

This script generates signal tracks in **BigWig** format from the aligned BAM files. These tracks are used for visual inspection of sequencing depth and coverage in genome browsers such as IGV or UCSC. It first generates `.bedGraph` files using **bedtools genomecov**, then converts those into `.bigWig` format using UCSC's **bedGraphToBigWig** utility.

**Tools**
* Bedtools
* UCSC `bedGraphToBigWig`

**Scripts:**
* H_bedtools_signal_vis.sh 
* batch_run_H.sh

**Input:**
* Coordinate-sorted BAM files from Part F:
  ```
  ./1_qual_control/processed_data/{curr_ID}/bam/*.bam
  ```
* Genome size file:
  ```
  ./resources/bedtools_genome/{h_bedtools_genome}
  ```
* Reference genome FASTA (detected automatically from):
  ```
  ./resources/ref_genomes/{curr_ID}/*.fa
  ```

**Output:**
* See the output within the `/1_qual_control/processed_data/testRun/tracks` folder below:
```
tracks
└── HG00119.bigWig
```

Note that the temporary `.bedGraph` files generated during the process are removed after conversion.

## - Part I -

**Summary:**

This script performs **Base Quality Score Recalibration (BQSR)** on the aligned BAM files using **GATK**. BQSR corrects systematic errors made by the sequencer when estimating the quality score of each base call. It splits the exome intervals for parallel processing, calculates recalibration tables using known variant sites (dbSNP and gnomAD), gathers them, and applies the recalibration to the BAM files.

**Tools**
* GATK (BaseRecalibrator, ApplyBQSR)
* Samtools
* bgzip + tabix (for indexing)
* dbSNP, gnomAD (as known variant resources)

**Scripts:**
* I_BQSR_Reporting.sh
* batch_run_I.sh

**Input:**
* Coordinate-sorted BAM files from Part F: `./1_qual_control/processed_data/{curr_ID}/bam/*.bam`

* Capture kit BED file: `./resources/panel/Agilent_SureSelect_All_Exon_V2.bed`
* Reference genome FASTA: `./resources/ref_genomes/{curr_ID}/*.fa`
* Known variant databases: `./resources/dbSNP/dbSNP151.vcf` and `./resources/gnomAD/gnomad.exomes.r2.1.1.sites.vcf.bgz`

**Output:**

* Recalibrated BAM files, BQSR logs and intermediate reports:
```
./1_qual_control/processed_data/{curr_ID}/bam/{sample}_bqsr.bam
./1_qual_control/processed_data/{curr_ID}/bam/{sample}/bqsr_parts/*.tab
./1_qual_control/processed_data/{curr_ID}/bam/{sample}/bqsr.tab
.
├── bqsr_parts
│   ├── 0000.tab.gz
│   ├── 0001.tab.gz
│   ├── 0002.tab.gz
│   ├── 0003.tab.gz
│   ├── 0004.tab.gz
│   ├── 0005.tab.gz
│   ├── 0006.tab.gz
│   ├── 0007.tab.gz
│   ├── 0008.tab.gz
│   ├── 0009.tab.gz
│   ├── 0010.tab.gz
│   ├── 0011.tab.gz
│   ├── 0012.tab.gz
│   ├── 0013.tab.gz
│   ├── 0014.tab.gz
│   └── 0015.tab.gz
├── bqsr.tab
└── HG00119_bqsr.bam

./2_var_call/reports/{curr_ID}/bsqr_current.log

.
└── bsqr_current.log
```

## - Part J -

**Summary:**

This script performs **variant calling using GATK HaplotypeCaller** and applies GATK’s best practice **hard filtering** to produce a high-quality VCF file of variants per sample and across the population. It processes each BAM file by generating gVCFs over predefined intervals, merges and sorts them, performs genotyping, and then applies quality filters separately for SNPs and INDELs. The final output is a filtered and normalized multi-sample VCF file.

**Tools**
* GATK (HaplotypeCaller, GenotypeGVCFs, VariantFiltration)
* bcftools (optional for VCF manipulations)

**Scripts:**
* J_Variant_Filtering.sh 
* batch_run_J.sh

**Input:**
* Recalibrated BAM files from Part I:
  ```
  ./1_qual_control/processed_data/{curr_ID}/bam/{sample}_bqsr.bam
  ```
* Interval list (generated in Part I):
  ```
  ./resources/panel/interval_scatter/*
  ```
* Reference genome FASTA:
  ```
  ./resources/ref_genomes/{curr_ID}/*.fa
  ```

**Output:**
* Raw gVCFs per interval per sample and merged and sorted gVCFs per sample:
```
./1_qual_control/processed_data/{curr_ID}/bam/{sample}/gvcf_parts/*.g.vcf
./1_qual_control/processed_data/{curr_ID}/bam/{sample}.g.vcf.gz

.
├── gvcf_parts
│   ├── 0000.g.vcf.gz
│   ├── 0001.g.vcf.gz
│   ├── 0002.g.vcf.gz
│   ├── 0003.g.vcf.gz
│   ├── 0004.g.vcf.gz
│   ├── 0005.g.vcf.gz
│   ├── 0006.g.vcf.gz
│   ├── 0007.g.vcf.gz
│   ├── 0008.g.vcf.gz
│   ├── 0009.g.vcf.gz
│   ├── 0010.g.vcf.gz
│   ├── 0011.g.vcf.gz
│   ├── 0012.g.vcf.gz
│   ├── 0013.g.vcf.gz
│   ├── 0014.g.vcf.gz
│   └── 0015.g.vcf.gz
└── HG00119.g.vcf.gz
```

* Population-level VCFs and Filtered and normalized final output:
```
./2_var_call/output/{curr_ID}/vcf/haplotypecaller_full.g.vcf.gz
./2_var_call/output/{curr_ID}/vcf/haplotypecaller_filtered_norm.vcf.gz


.
├── combine_gvcf.arg
├── haplotypecaller_filtered_norm.vcf.gz
├── haplotypecaller_filtered_norm.vcf.gz.tbi
├── haplotypecaller_full.g.vcf.gz
├── haplotypecaller_full.g.vcf.gz.tbi
├── haplotypecaller_full.vcf.gz
└── haplotypecaller_full.vcf.gz.tbi
```

Note that the temp files such as intermediate gVCFs, headers, and unfiltered SNP/INDEL VCFs are cleaned up after processing. This ensures efficient disk usage.


# Resources
Here I will explain the resources we used, i.e. files within the "resources" folder.

## - hs37d5 -
This is the version of the human reference genome used.
"For WES analysis, it is recommended to use the hs37d5 human genome version. It is an extension of the hg19 (GRCh37) human reference genome which contains additional sequences that have been shown to reduce the number of false positive alignments as a result of potential contaminations in WES (Li, 2014)."

Li, H. (2014). Toward better understanding of artifacts in variant calling from high-coverage samples. Bioinformatics 30, 2843–2851. https://doi. org/10.1093/bioinformatics/btu356.

