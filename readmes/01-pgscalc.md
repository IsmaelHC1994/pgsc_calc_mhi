# pgsc_calc

We used [pgsc_calc 2.0.1](https://pgsc-calc.readthedocs.io/) to calculate scores after preparing the DRAGEN gVCFs. The MHI workflow combines samples into one VCF and converts it to PLINK2. pgsc_calc then matches variants in that dataset to the harmonized scoring files and calculates the scores with PLINK2. The scoring files can come from the PGS Catalog or from a compatible custom archive.

For ancestry analysis, pgsc_calc projects samples onto the ancestry reference and uses that comparison to produce population-similarity results and adjusted scores. [CITATIONS.md](../CITATIONS.md) credits the underlying tools and data.

## Parameters

| Parameter | Role |
|-----------|------|
| `gvcf_files` | Input gVCFs; accepts lists or bracketed/comma/whitespace-separated strings. |
| `reference_genome` | FASTA used during gVCF conversion and normalization. |
| `run_ancestry` | Reference archive used by preprocessing and ancestry analysis. ICA used `pgsc_HGDP+1kGP_v1.tar.zst`; see the [download and staging instructions](03-ica.md#ancestry-reference-archive). Supplying this enables ancestry even if `skip_ancestry` is true. |
| `target_build` | Target genome build. The ICA gVCF workflow uses GRCh38. |
| `pgs_id` | Explicit PGS Catalog accessions for command-line runs; not a separate field on the ICA form. |
| `scorefile_custom` | Custom scoring archive unpacked by `COLLECT_SCOREFILES`. |
| `sample_pgs_mapping` | Headered CSV used for score selection and individual reports. |
| `report_template` | Quarto template supplied to reporting. |
| `sampleset` / `outdir` | Dataset label and output directory. |

## Score Selection

In ICA, supply both the mapping CSV and the `.tar.gz` score archive. See [ICA launch settings](03-ica.md#launch-settings).

[The scoring workflow](../workflows/pgsc_calc_alt.nf) skips the CSV header, takes the unique nonblank IDs from the second column onward, and combines them with any explicit `pgs_id` value:

```groovy
def combined_pgs_id = [params.pgs_id, csv_pgs_ids].findAll { it }.join(',')
def pgs_id = WorkflowPgscCalc.prepareAccessions(combined_pgs_id, "pgs_id")
```

The workflow puts the downloaded and unpacked scoring files on the same input channel for scoring-file preparation. It calculates the requested scores for the batch, then uses the CSV again to select scores for each report. If a custom scoring file needs a coordinate conversion, see [scoring-file liftover](03-ica.md#scoring-file-liftover).

## Outputs

| File | Used for |
|------|----------|
| `*_pgs.txt.gz` | Scores for the target and reference samples, including ancestry-adjusted values when ancestry analysis runs. |
| `*_popsimilarity.txt.gz` | Ancestry similarity results, including the closest reference population. |
| `log_scorefiles.json` | Scoring-file metadata used in the reports. |

pgsc_calc produces a cohort-level report. The [MHI template](../bin/patient_report_template_filtered.qmd) uses the files above for the individual HTML reports. To calculate the overall percentile shown, it takes the nonmissing `Z_MostSimilarPop` values for the same score in the reference panel and counts the percentage at or below the patient's value. It uses all reference populations, not just the patient's closest population, and does not rank the patient against others in the batch (if several gVCF files were passed at runtime). This percentile is not absolute probability of disease and should be interpreted as per the guidelines in the report generated.

See [workflow changes](05-nextflow-adaptations.md) for the main changes made to pgsc_calc source.
