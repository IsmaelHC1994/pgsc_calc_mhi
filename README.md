# MHI-PRS: Cardiac Polygenic Score Workflow

At the Montreal Heart Institute, we adapted the [PGS Catalog Calculator](https://github.com/PGScatalog/pgsc_calc) (pgsc_calc 2.0.1) to calculate cardiac polygenic scores from DRAGEN gVCFs in Illumina Connected Analytics (ICA). We kept pgsc_calc's variant matching, scoring, and ancestry methods. We added the steps that prepare DRAGEN gVCFs from whole-genome sequencing, combine the samples into a batch that pgsc_calc can score, and turn the results into a French report for each sample.

## Workflow

```mermaid
flowchart TD
    subgraph IN["Added at MHI: ICA inputs and genomic preparation"]
        A["DRAGEN gVCFs and reference files"] --> B["Prepare reference sites and normalize per-sample VCFs"]
        B --> C["Combine samples into one VCF and convert to PLINK2"]
    end
    subgraph CORE["Kept from pgsc_calc 2.0.1"]
        D["Variant matching, scoring, and ancestry adjustment"]
        D --> E["Scores, population similarity, and score metadata"]
    end
    subgraph OUT["Added at MHI: individual reports"]
        F["Sample ID to PGS accession CSV"] --> G["Select the scores for each sample"]
        G --> H["Render individual French HTML reports"]
    end
    C --> D
    E --> G
```

The entry point is [main_with_gvcf_alt.nf](main_with_gvcf_alt.nf), which imports [workflows/pgsc_calc_alt.nf](workflows/pgsc_calc_alt.nf). In ICA, this entry script was named `main.nf`.

For the reference-site merge, we adapted [ckandoth's bcftools example](https://gist.github.com/ckandoth/e8d064685b5012937a75d2b7fca584c5), shared in [pgsc_calc discussion #123](https://github.com/PGScatalog/pgsc_calc/discussions/123). The merge adds reference sites, not genotype calls. See [gVCF preparation](readmes/02-gvcf-multisample.md) for how the workflow handles missing calls.

## Run in ICA

When creating the workflow follow [ICA form](inputForm_gvcf_simplified.json) to customize the input form; else import it in ICA (to date 2026-12-23, the workflow in ICA has not been made public as the project is not fully in production). The [ICA guide](readmes/03-ica.md) lists the files to stage, the sample-to-PGS mapping, and the reference archive. See [Containers](readmes/04-containers.md) to build or select the report image that has all the dependencies for the report steps of the workflow.

The same entry point can be run with Nextflow and Docker. For example, with two hg38 gVCFs whose sample IDs match the [example CSV](examples/sample_pgs_mapping.csv):

```bash
nextflow run main_with_gvcf_alt.nf -profile docker \
  --gvcf_files 'inputs/SAMPLE001.gvcf.gz,inputs/SAMPLE002.gvcf.gz' \
  --reference_genome inputs/hg38.fa.gz \
  --run_ancestry 'inputs/pgsc_HGDP+1kGP_v1.tar.zst' \
  --sampleset example \
  --sample_pgs_mapping examples/sample_pgs_mapping.csv \
  --pgs_id 'PGS004911,PGS005168,PGS004862,PGS001779' \
  --outdir results
```

## Reports

The [Quarto template](bin/patient_report_template_filtered.qmd) renders individual French HTML reports in ICA. The [synthetic PDF](examples/mhi_prs_synthetic_example.pdf) shows the layout without using real patient data. The percentile shown in the reports compare a score with a reference distribution and it does not give an absolute disease probability.

See [scoring inputs and outputs](readmes/01-pgscalc.md), [gVCF preparation](readmes/02-gvcf-multisample.md), and [workflow changes](readmes/05-nextflow-adaptations.md).

## File Inventory

This table lists what we added or changed from pgsc_calc 2.0.1. It does not list the upstream files we kept unchanged.

| Area | Files | What changed |
|---|---|---|
| Workflow | [main_with_gvcf_alt.nf](main_with_gvcf_alt.nf), [pgsc_calc_alt.nf](workflows/pgsc_calc_alt.nf) | Added an ICA entry point and a batch workflow that prepares gVCFs before scoring and renders individual reports afterwards. |
| ICA inputs and settings | [ICA form](inputForm_gvcf_simplified.json), [nextflow.config](nextflow.config), [nextflow_schema.json](nextflow_schema.json) | Added the ICA form. Updated Nextflow defaults and validation for sequencing inputs, reference files, the mapping CSV and the report runtime. |
| gVCF preparation | [prepare_reference_vcf.nf](modules/local/gvcf/prepare_reference_vcf.nf), [convert_gvcf_to_vcf_alt.nf](modules/local/gvcf/convert_gvcf_to_vcf_alt.nf), [merge_with_reference.nf](modules/local/gvcf/merge_with_reference.nf), [final_cleanup.nf](modules/local/gvcf/final_cleanup.nf), [combine_final_vcfs_alt.nf](modules/local/gvcf/combine_final_vcfs_alt.nf) | Added modules to prepare the site list, convert and normalize each sample, merge reference sites, clean up the VCFs and combine them into one batch. |
| Input and report interfaces | [WorkflowPgscCalc.groovy](lib/WorkflowPgscCalc.groovy), [input_check.nf](subworkflows/local/input_check.nf), [report.nf](subworkflows/local/report.nf) | Updated the input checks and exposed the score and ancestry outputs needed for individual reports. |
| Resource labels and outputs | [match_variants.nf](modules/local/match_variants.nf), [filter_variants.nf](modules/local/ancestry/filter_variants.nf), [intersect_variants.nf](modules/local/ancestry/intersect_variants.nf), [plink2_orient.nf](modules/local/ancestry/oadp/plink2_orient.nf), [plink2_vcf.nf](modules/local/plink2_vcf.nf), [plink2_relabelpvar.nf](modules/local/plink2_relabelpvar.nf) | Changed task resource labels, how intermediate outputs are published, or both. The underlying tools and methods were kept. |
| Runtime and template | [Dockerfile](packages/mhi-report/dockerfile), [.dockerignore](.dockerignore), [Quarto template](bin/patient_report_template_filtered.qmd), [FontAwesome font](assets/report/fontawesome-webfont.ttf) | Added the container recipe and the files used to render the French report. |
| Examples | [Sample-to-PGS CSV](examples/sample_pgs_mapping.csv), [Synthetic report PDF](examples/mhi_prs_synthetic_example.pdf) | Added an example input mapping and a report made with simulated scores. |
| Guides | [README](README.md), [Scoring inputs and outputs](readmes/01-pgscalc.md), [gVCF preparation](readmes/02-gvcf-multisample.md), [ICA setup](readmes/03-ica.md), [Containers](readmes/04-containers.md), [Nextflow changes](readmes/05-nextflow-adaptations.md) | Updated this README and added guides for running the workflow and understanding what changed. |
| ICA form screenshots | [Required inputs](readmes/ica_pics/ica-required-inputs.png), [Reference options](readmes/ica_pics/ica-reference-options.png), [Ancestry options](readmes/ica_pics/ica-genetic-ancestry-options.png), [PRS and liftover options](readmes/ica_pics/ica-prs-liftover-options.png) | Added examples of the fields in the ICA form. |

## Credits

MHI-PRS builds on pgsc_calc 2.0.1 from the [PGS Catalog team](https://github.com/PGScatalog/pgsc_calc). If you use the workflow, cite [Lambert, Wingfield et al. (2024)](https://doi.org/10.1038/s41588-024-01937-x). See [CITATIONS.md](CITATIONS.md) for the tools and data used by pgsc_calc.

This fork retains the upstream [Apache 2.0 license](LICENSE) and includes code from [nf-core](https://nf-co.re) under its [MIT license](https://github.com/nf-core/tools/blob/master/LICENSE).
