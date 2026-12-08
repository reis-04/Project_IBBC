readme from Project_ibbc_Tiago_Reis
Author: Tiago Reis

Purpose
Reproducible pipeline for quality control and trimming of paired-end fastq.gz reads, using FastQC, MultiQC and fastp. It works for any number of samples and can be rerun with different parameters.

Requirements
- Conda environment "tools_qc" with fastqc, multiqc and fastp installed and activated.
- The raw data must be placed in a directory called raw_data in the root of the user's home (~/raw_data). Script_2 	copies the files from there into the project, so the folder must exist before running it.
- Raw reads must be paired-end and gzipped (.fastq.gz). File namesmust be <sample><R1_SUFFIX> and <sample><R2	_SUFFIX>. The default suffixes are _R1.fastq.gz and _R2.fastq.gz, but any pair works (like _1.fastq.gz and 	_2.fastq.gz or _A.fastq.gz and _B.fastq.gz).
- Scripts stored in ~/IBBC_scripts (also in the root)

How to run (in this order)
1. bash Script_1
   Creates the project folders: scripts, raw_data, fastp_output, qc_before, qc_after and logs.
2. bash Script_2
   Copies the raw data and scripts into the project, runs FastQC and MultiQC on the raw reads (qc_before), trims 	each pair with fastp, then runs FastQC and MultiQC on the trimmed reads (qc_after).
3. bash Script_3
   Counts the reads of each sample before and after fastp and writes a summary table (qc_after/read_counts.tsv).

Always run Script_2 before Script_3, so both refer to the same data.
For long runs, use screens so the process keeps running if the connection drops.

Changing parameters or other datsets
All settings are in the settings block at the top of each script.
- Different file names: change R1_SUFFIX and R2_SUFFIX in Script_2 and Script_3 (they must be the same in both). Nothing else needs to change.
- Different fastp parameters: change FASTP_OPTS in Script_2 (like "-q 25 -l 50 -g -p") and run Script_2 again.
- Different number of threads: change THREADS in Script_2.
- Different project folder or input folders: change PROJ, RAW_SRC and SCRIPTS_SRC (RAW_SRC is where the raw data is read from, by default ~/raw_data).

Rerunning samples
Script_2 deletes the previous results (copied raw_data, fastp_output, qc_before and qc_after) at the start of every run, so different runs never mix. Copy any result you want to keep before rerunning. The parameters used in each run are written to logs/pipeline.log.

OUTPUTS
- qc_before/multiqc_report.html : quality of the raw reads
- qc_after/multiqc_report.html  : quality of the trimmed reads
- qc_after/<sample>_fastp.html  : fastp report of each sample
- qc_after/read_counts.tsv      : reads before/after trimming per sample and percentage kept
- fastp_output/                 : trimmed reads(<sample>_fp<R1_SUFFIX> and <sample>_fp<R2_SUFFIX>)
- logs/pipeline.log             : record of every step of the pipeline

NOTES
- I'm not sure if we need to keep the json files created by default (I removed them)
- Script_3 counts only R1 files, because in paired-end data R1 and R2 have the same number of reads (fastp keeps the pairs in sync).
- Script_3 does not delete anything; Script_2 does the cleaning.


