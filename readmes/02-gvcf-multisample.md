# gVCF and Multisample Processing

The workflow starts with gVCFs produced by DRAGEN. It prepares each sample, combines the samples into a multisample VCF, and converts the result to PLINK2 for scoring.

pgsc_calc 2.0.1 (and current version to date of December 2026) it does not take the DRAGEN gVCFs directly. Thus, we implemented a preprocessing workflow to handle gVCF (single and multisample) so pgsc-calc can perform the PRS calculation. A variant-only WGS VCF lists non-reference calls, so a missing row doesn't tell us whether the sample matched the reference or whether there was no usable call. It also leaves pgsc_calc with fewer sites to match to the scoring file. We added this as a workaround pending native support for these WGS inputs.

## Reference Sites and Missing Calls

The reference-site merge was implemented following [ckandoth's bcftools prototype](https://gist.github.com/ckandoth/e8d064685b5012937a75d2b7fca584c5), shared in [pgsc_calc discussion #123](https://github.com/PGScatalog/pgsc_calc/discussions/123). We adapted the temporary `null_sample` approach to merge each DRAGEN-derived VCF with the reference-site VCF before combining the batch.

The idea is to fill gaps in the **list of sites**, not in the patient's genotypes. The DRAGEN gVCF stores reference calls in blocks rather than one row per position. Conversion expands those blocks using the genome FASTA, so a `0/0` call already recorded in a block can be made explicit. The merge uses the ancestry panel to fill in the gaps further, in case a panel site is still absent from the converted VCF, it adds a row with the panel's position and alleles, but the patient's genotype is `./.` (missing). 

The workflow removes `null_sample` after the merge. Imputation would use nearby observed variants and reference haplotypes to estimate the patient's genotype at an uncalled site. This merge does not make that estimate or call genotypes again from the sequencing reads.  

As this is a workaround, the genome build, reference composition and chromosome naming matters, and genotype transformations when using a new input dataset.

See [Nextflow](05-nextflow-adaptations.md) for how these modules connect to the upstream PLINK2 and scoring steps.

## Preparation Steps

| Stage                   | Implementation                                                                   | Behavior                                                                                                           |
| ----------------------- | -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Reference sites         | [`prepare_reference_vcf.nf`](../modules/local/gvcf/prepare_reference_vcf.nf)     | Extracts variant sites from the ancestry-reference archive and creates a temporary, synthetic `null_sample` VCF.   |
| Per-sample conversion   | [`convert_gvcf_to_vcf_alt.nf`](../modules/local/gvcf/convert_gvcf_to_vcf_alt.nf) | Converts gVCF records using the FASTA; strips selected annotations, subsets sites, normalizes, sorts, and indexes. |
| Reference-site merge    | [`merge_with_reference.nf`](../modules/local/gvcf/merge_with_reference.nf)       | Merges against the synthetic reference-site VCF and removes the synthetic reference null_sample.                   |
| Cleanup                 | [`final_cleanup.nf`](../modules/local/gvcf/final_cleanup.nf)                     | Repairs selected malformed genotype fields, then keeps biallelic SNPs in each prepared VCF.                        |
| Multisample combination | [`combine_final_vcfs_alt.nf`](../modules/local/gvcf/combine_final_vcfs_alt.nf)   | Collects prepared VCFs and merges samples; copies the VCF directly for a single-sample run.                        |

[pgsc_calc_alt.nf](../workflows/pgsc_calc_alt.nf) passes the combined VCF to [PLINK2_VCF](../modules/local/plink2_vcf.nf). Scoring and ancestry analysis then use the same PLINK2 dataset.

## Conversion and Merge

The ancestry archive and the FASTA serve different purposes. The workflow extracts the autosomal sites and alleles from a `.pvar` in the ancestry archive to build the site list. It uses the FASTA to expand the gVCF records and normalize their REF alleles. 

These are the main bcftools options used on each sample:

| Step | Code and effect |
|------|-----------------|
| Expand and trim | `convert --gvcf2vcf --fasta-ref` expands the gVCF. `annotate --remove QUAL,INFO,^FORMAT/GT` strips the listed annotations and keeps `GT`. |
| Select and normalize | `view --targets-file ... --targets-overlap 2 --trim-alt-alleles --no-update` subsets to the reference sites and trims unused alternate alleles. `norm --rm-dup all --check-ref s --fasta-ref ...` removes duplicate records and checks or sets REF alleles against the FASTA. |
| Merge and remove the placeholder | `merge --merge none` merges the sample VCF and the site-list VCF without creating new multiallelic records. After duplicate removal, `view --samples ^null_sample` drops the temporary sample. |
| Clean up | `view --types snps` followed by `view --max-alleles 2` drops indels and records with more than two alleles before the batch merge. |

For multiple samples, `COMBINE_FINAL_VCFS` runs `bcftools merge --file-list vcf_list.txt` and indexes the result. For one sample, it copies the prepared VCF and reuses its tabix index if present, or creates one.

## Outputs

Currently the workflow publishes under `<outdir>/<sampleset>/gvcf/multisample/` the combined, multiple (if more than one gVCF passed) converted vcf ready to be used for PRS calculation.

```text
<sampleset>_multisample_pgsc_ready.vcf.gz
<sampleset>_multisample_pgsc_ready.vcf.gz.tbi
versions.yml
```

