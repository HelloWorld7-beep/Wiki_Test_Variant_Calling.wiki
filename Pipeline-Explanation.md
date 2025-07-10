# Script Explanations
Here I will explain the purpose, as well as the input/output of each script.
***Note that {curr_ID} is used to denote whatever value the user has chosen for the "curr_ID" variable at present.
In the example input/output files, I am using the HG00119 file to run through the workflow.

## - Part A -

**Summary:**

This is the script that performs a quality control (QC) check on the raw WES data files using **FastQC** and compiles the results with **MultiQC**.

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

This script...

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

This script...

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

This script...

**Scripts:**
* G_collect_align_stats.sh
* batch_run_G.sh

**Input:**

**Output:**

```

```


# Resources
Here I will explain the resources we used, i.e. files within the "resources" folder.

## - hs37d5 -
This is the version of the human reference genome used.
"For WES analysis, it is recommended to use the hs37d5 human genome version. It is an extension of the hg19 (GRCh37) human reference genome which contains additional sequences that have been shown to reduce the number of false positive alignments as a result of potential contaminations in WES (Li, 2014)."

Li, H. (2014). Toward better understanding of artifacts in variant calling from high-coverage samples. Bioinformatics 30, 2843–2851. https://doi. org/10.1093/bioinformatics/btu356.

## - 

