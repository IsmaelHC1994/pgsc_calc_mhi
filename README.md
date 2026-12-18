# MHI-PRS: Cardiac Polygenic Score Workflow

At the Montreal Heart Institute, we adapted the [PGS Catalog Calculator](https://github.com/PGScatalog/pgsc_calc) (pgsc_calc 2.0.1) to calculate cardiac polygenic scores from DRAGEN gVCFs in Illumina Connected Analytics (ICA). We kept pgsc_calc's variant matching, scoring, and ancestry methods. We added the steps that prepare a batch of samples for scoring and turn the results into a French report for each sample.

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

When creating the workflow follow [ICA form](inputForm_gvcf_simplified.json) to customize the input form; else import it in ICA (to date 2026-12-17, the workflow in ICA has not been made public as we are still in processing on deciding which cloud service to use in production). The [ICA guide](readmes/03-ica.md) lists the files to stage, the sample-to-PGS mapping, and the reference archive. See [Containers](readmes/04-containers.md) to build or select the report image that has all the dependencies for the report steps of the workflow.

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

## Credits

MHI-PRS builds on pgsc_calc 2.0.1 from the [PGS Catalog team](https://github.com/PGScatalog/pgsc_calc). If you use the workflow, cite [Lambert, Wingfield et al. (2024)](https://doi.org/10.1038/s41588-024-01937-x). See [CITATIONS.md](CITATIONS.md) for the tools and data used by pgsc_calc.

This fork retains the upstream [Apache 2.0 license](LICENSE) and includes code from [nf-core](https://nf-co.re) under its [MIT license](https://github.com/nf-core/tools/blob/master/LICENSE).
