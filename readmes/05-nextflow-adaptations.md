# Nextflow Adaptations

The MHI workflow prepares the batch before pgsc_calc and renders individual reports after scoring. It keeps upstream variant matching, score calculation, and ancestry adjustment.

| File | Change from pgsc_calc 2.0.1 |
|------|----------------------------|
| [ICA input form](../inputForm_gvcf_simplified.json) | We added the form to stage up to 15 gVCFs (`"maxValues": 15`), the references, the sample-to-PGS CSV and, when needed, a scoring file archive. |
| [nextflow.config](../nextflow.config) and [nextflow_schema.json](../nextflow_schema.json) | We set `target_build = "GRCh38"` by default. The schema still requires `outdir`, but now accepts either the original `input` or the gVCFs, FASTA, ancestry reference, sample set name and mapping CSV. |
| [WorkflowPgscCalc.groovy](../lib/WorkflowPgscCalc.groovy) and [main_with_gvcf_alt.nf](../main_with_gvcf_alt.nf) | The initial check now accepts `params.scorefile_custom`. The new entry point unpacks the archive with `COLLECT_SCOREFILES(file(params.scorefile_custom))`. The CSV selects which scores to report for each sample. It does not supply the scoring files. |
| [input_check.nf](../subworkflows/local/input_check.nf) | The samplesheet can come from a file or a Nextflow channel. For a channel, we count the rows after `collect()` and pass `rows.size()` to `SamplesheetParser`. |
| [pgsc_calc_alt.nf](../workflows/pgsc_calc_alt.nf) and [the five new gVCF modules](02-gvcf-multisample.md#preparation-steps) | We adapted the scoring workflow to prepare each sample and pass a single VCF to `PLINK2_VCF`, whether the batch contains one sample or several. |
| [report.nf](../subworkflows/local/report.nf) and [main_with_gvcf_alt.nf](../main_with_gvcf_alt.nf) | We kept the cohort report and passed the scores and ancestry results to `GENERATE_REPORTS` to produce the individual reports. |
| [Report template](../bin/patient_report_template_filtered.qmd) and [Dockerfile](../packages/mhi-report/dockerfile) | The template calculates each percentile against the reference scores with `ecdf(ref_scores)(current_score) * 100`. The image includes Quarto, the R packages and the [font](../assets/report/fontawesome-webfont.ttf) used in the graph. |

## From gVCF to PLINK2

[`pgsc_calc_alt.nf`](../workflows/pgsc_calc_alt.nf) prepares the site list once, then pairs each gVCF with the FASTA and the indexed site list. `CONVERT_GVCF_TO_VCF`, `MERGE_WITH_REFERENCE`, and `FINAL_CLEANUP` run on each sample. The two `collect()` calls make the batch merge wait for all cleaned VCFs and indexes:

```groovy
ch_final_vcf_list = FINAL_CLEANUP.out.final_vcf.collect()
ch_final_vcf_index_list = FINAL_CLEANUP.out.final_vcf_index.collect()
COMBINE_FINAL_VCFS(ch_final_vcf_list, ch_final_vcf_index_list)
```

The workflow adds dataset and build metadata to the merged VCF and passes it to the upstream `PLINK2_VCF` process. See [gVCF preparation](02-gvcf-multisample.md#conversion-and-merge) for the bcftools steps.

## From Scores to Reports

[`report.nf`](../subworkflows/local/report.nf) still runs the upstream cohort report and now emits `score_files = ch_scores` and `ancestry_results = ancestry_results` for the entry point. [`main_with_gvcf_alt.nf`](../main_with_gvcf_alt.nf) calls the individual-report process with those files, the template, the mapping CSV, and the scoring-file metadata:

```groovy
GENERATE_REPORTS(
    ch_pgs_file,
    ch_pop_file,
    file(params.report_template, checkIfExists: true),
    ch_sample_pgs_mapping,
    ch_log_scorefiles
)
```

For each row in the mapping, the report process keeps the reference rows for the requested `PGS_base` values and the target rows for those scores whose `IID` starts with the mapped sample ID:

```r
reference_subset <- scores_all_with_base %>%
  dplyr::filter(sampleset == 'reference', PGS_base %in% pgs_ids_for_sample)
patient_subset <- scores_all_with_base %>%
  dplyr::filter(
    stringr::str_starts(IID, sample_prefix),
    PGS_base %in% pgs_ids_for_sample
  )
scores_sub <- dplyr::bind_rows(reference_subset, patient_subset)
```

Use unambiguous sample prefixes: as for example `SAMPLE1` can match `SAMPLE10`. Quarto renders the individual reports as HTML under `<outdir>/<sampleset>/results/subset_reports/`. 

The five gVCF processes and `GENERATE_REPORTS` all read `params.mhi_report_image` from [`nextflow.config`](../nextflow.config). The upstream scoring tools retain their own images in [`conf/modules.config`](../conf/modules.config). See [container images](04-containers.md).

## Resources and Intermediate Outputs

Variant matching can use substantial memory even for one sample: `MATCH_VARIANTS` peaked at 85.2 GB RSS in a single-sample ICA run. The [process-specific setting](../nextflow.config) starts at 64 GB and 8 CPUs and scales with the task attempt, subject to the configured limits.

| Process | Label in pgsc_calc 2.0.1 | Label in this fork | Linked output under `<outdir>/` |
|---------|--------------------------|--------------------|--------------------------------|
| [`MATCH_VARIANTS`](../modules/local/match_variants.nf) | `process_medium` | `process_high` | No change |
| [`FILTER_VARIANTS`](../modules/local/ancestry/filter_variants.nf) | `process_low` | `process_high` | No change |
| [`INTERSECT_VARIANTS`](../modules/local/ancestry/intersect_variants.nf) | `process_single` | `process_high` | `ancestry/intersected/` |
| [`PLINK2_ORIENT`](../modules/local/ancestry/oadp/plink2_orient.nf) | `process_low` | `process_low` | `ancestry/oriented/` |
| [`PLINK2_VCF`](../modules/local/plink2_vcf.nf) | `process_medium` | `process_high_memory` | `genomes/recoded/` |
| [`PLINK2_RELABELPVAR`](../modules/local/plink2_relabelpvar.nf) | `process_low` | `process_high_memory` | `genomes/relabelled/` |

We use `mode: 'copy'` for the reference VCF and its index (`reference/`), the combined VCF and its index (`<sampleset>/gvcf/multisample/`) and the individual reports (`<sampleset>/results/subset_reports/`). We pass the intermediate VCFs for each sample to the next process without publishing them.

For `INTERSECT_VARIANTS`, `PLINK2_ORIENT` and `PLINK2_VCF`, we replaced `storeDir` with `publishDir` using `mode: 'symlink'`. For `PLINK2_RELABELPVAR`, we kept `storeDir` and added `publishDir`.

The files in these four directories are **symlinks, not copies**. If you need to keep any of them, copy the files they point to before clearing the Nextflow work directory or the genotype cache. Otherwise, the links will no longer work.
