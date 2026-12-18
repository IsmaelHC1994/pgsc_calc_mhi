# Containers

The gVCF preparation and individual report processes use the MHI report runtime. It supplies bcftools, HTSlib, zstd, R, Quarto, and FontAwesome. The source and report template are staged separately.

All six MHI processes use the same [image setting](../nextflow.config). The default image is:

```bash
docker pull ghcr.io/ismaelhc1994/pgsc-mhi-report:2.0.1-mhi.1
```

To build it locally, use the [Dockerfile](../packages/mhi-report/dockerfile). It copies the bundled font and pins Quarto to `1.3.450`.

```bash
docker build --platform linux/amd64 -f packages/mhi-report/dockerfile -t mhi-report:local .
```

Set `--mhi_report_image mhi-report:local` to use your local build with Nextflow's Docker profile.

| Component | Version in `2.0.1-mhi.1` |
|-----------|--------------------------|
| R | 4.6.2 |
| Quarto CLI | 1.3.450 |
| bcftools | 1.22 |
| HTSlib, tabix and bgzip | 1.22.1 |
| zstd | 1.5.7 |



## Upstream Process Images

Scoring, ancestry analysis, and the cohort report use the images in [`conf/modules.config`](../conf/modules.config).

| Label | Docker image |
|-------|--------------|
| `pgscatalog_utils` | `ghcr.io/pgscatalog/pygscatalog:pgscatalog-utils-1.4.4` |
| `plink2` | `ghcr.io/pgscatalog/plink2:2.00a5.10` |
| `report` | `ghcr.io/pgscatalog/report:2-beta` |
| `fraposa` | `ghcr.io/pgscatalog/fraposa_pgsc:v1.0.2` |
| `zstd` | `ghcr.io/pgscatalog/zstd:2-beta` |
| `pyyaml` | `ghcr.io/pgscatalog/pyyaml:6.0` |
