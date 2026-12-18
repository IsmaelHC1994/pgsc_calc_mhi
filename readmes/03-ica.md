# Illumina Connected Analytics guide

In ICA, via user input, the DRAGEN gVCFs, the reference files, and the list of scores requested for each sample are selected and staged for the run. The latest version of the workflows allow several gVCF file output from DRAGEN pipelines to process multiple samples together for scoring all while generating individual HTML reports from each sample results.

## Entry Point and Inputs

The ICA entry script is [main_with_gvcf_alt.nf](../main_with_gvcf_alt.nf), which imports [workflows/pgsc_calc_alt.nf](../workflows/pgsc_calc_alt.nf).

[inputForm_gvcf_simplified.json](../inputForm_gvcf_simplified.json) is the form used for this workflow. Select **1 to 15** DRAGEN (newer versions of the workflow would allow a higher ceiling) gVCFs and an **hg38 FASTA** that matches the gVCFs. Enter a sample set name without spaces or punctuation. Upload and stage the FASTA and the [ancestry reference archive](#ancestry-reference-archive) as separate inputs.

![ICA form: gVCFs, hg38 FASTA, sample set name, ancestry archive, and report template](ica_pics/ica-required-inputs.png)

Under **PRS options**, upload a [headered CSV](../examples/sample_pgs_mapping.csv) to select the scores for each sample. For example:

```csv
sample_id,pgs_id1,pgs_id2
SAMPLE001,PGS004911,PGS005168
SAMPLE002,PGS004862,PGS001779
```

The report step matches sample IDs by prefix. Currently, `SAMPLE1` would also match `SAMPLE10`, so be careful of the ID format.

![ICA form: sample-to-PGS mapping, scoring archive, liftover files, and match thresholds](ica_pics/ica-prs-liftover-options.png)

## Launch Settings

- **Score files:** The CSV supplies the PGS Catalog accessions to match with patients ID, and flags them for download. This version also checks for **score file packaged in .tar.gz** (custom scores or scores downloaded from PGS-catalog). Due to the way this step has been implemented in this fork of pgsc-calc, to process the parameters internally, we need to pass both parameters (CSV and custom tar.gz) to pass the input check. The custom tar.gz can be a downloaded PGS-catalog score formatted as per pgsc-calc documentation: [see here](https://pgsc-calc.readthedocs.io/en/latest/how-to/calculate_custom.html)  
- **Template:** upload the [current filtered template](../bin/patient_report_template_filtered.qmd) and select it at launch, or use the packaged default. ICA generates HTML.
- **Files:** stage inputs through ICA, for example by selecting the gVCFs from the WGS workflow results.

The [container guide](04-containers.md) describes the MHI runtime and the upstream images used by other processes.

## Ancestry Reference Archive

For `run_ancestry`, use [`pgsc_HGDP+1kGP_v1.tar.zst`](https://ftp.ebi.ac.uk/pub/databases/spot/pgs/resources/pgsc_HGDP+1kGP_v1.tar.zst), the combined Human Genome Diversity Project (HGDP) and 1000 Genomes panel used in ICA. Upload the archive to ICA as-is, then select it under `run_ancestry` at launch so Nextflow can stage it. Do not extract it first.

pgsc_calc also provides a [1000 Genomes-only archive,](https://ftp.ebi.ac.uk/pub/databases/spot/pgs/resources/pgsc_1000G_v1.tar.zst) `pgsc_1000G_v1.tar.zst`. See the [pgsc_calc reference download guide](https://pgsc-calc.readthedocs.io/en/latest/how-to/ancestry.html#download-reference-data) for both downloads.

## PRS File Liftover

Importantly, this part of pgsc-calc pipeline only converts the scoring coordinates, not the gVCFs or the reference genome. Leave **liftover** off when the scoring files already match the target build. Custom scores file on a different build than the target genome should be prepared like disclosed in pgsc-calc documentation, setting its source build in the scoring-file header and then enable liftover in ICA. 

| ICA field | UCSC download | Direction |
|-----------|---------------|-----------|
| hg19 to hg38 Chain File (`hg19_chain`) | [hg19ToHg38.over.chain.gz](https://hgdownload.soe.ucsc.edu/goldenPath/hg19/liftOver/hg19ToHg38.over.chain.gz) | hg19 scoring file to hg38 target |
| hg38 to hg19 Chain File (`hg38_chain`) | [hg38ToHg19.over.chain.gz](https://hgdownload.soe.ucsc.edu/goldenPath/hg38/liftOver/hg38ToHg19.over.chain.gz) | hg38 scoring file to hg19 target |

**Due to how pgsc-calc works, we need to upload both compressed files when enabling liftover.** The [workflow](../workflows/pgsc_calc_alt.nf#L383) only passes the chain files to scoring-file preparation when both fields are populated. Defaults are `min_lift` at `0.95` (95% of scoring variants must remap) and `min_overlap` at `0.75`. The latter is the minimum overlap of the PRS file to the target genome and it is not recommend to be changed, as per pgsc-calc documentation.  

## Reference and Ancestry Options

**Reference options** filter the reference panel before PCA. Defaults are `geno_ref = 0.1`, `mind_ref = 0.1`, `maf_ref = 0.05`, and `hwe_ref = 0.0001`. There are already optional high-LD regions packaged with the workflow, so the fields can be left empty if not in need to pass a different one.

![ICA form: reference panel filters, LD pruning, and high-LD region files](ica_pics/ica-reference-options.png)

**Genetic ancestry options** apply to the target samples. Defaults are OADP projection, Random Forest assignment using the reference `SuperPop` labels, five PCs for population assignment, and four PCs for normalization.

![ICA form: projection, population assignment, normalization, and target PCA filters](ica_pics/ica-genetic-ancestry-options.png)



