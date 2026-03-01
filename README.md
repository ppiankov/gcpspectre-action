# GCPSpectre Action

GitHub Action for [GCPSpectre](https://github.com/ppiankov/gcpspectre) — detect GCP resource waste across compute instances, persistent disks, static IPs, snapshots, Cloud SQL, Cloud NAT, Cloud Functions, and load balancers.

## What it does

- Downloads GCPSpectre binary (auto-detects latest version)
- Scans your GCP project for idle, orphaned, and stale resources
- Uses standard GCP authentication from Workload Identity Federation or service account keys
- Optionally uploads SARIF results to GitHub Security tab
- Supports CI gating with `--fail-on` severity and `--threshold` count

## What it does NOT do

- Does not provision GCP credentials for you
- Does not delete or modify GCP resources
- Does not replace GCP Recommender or detailed billing analysis

## Usage

Set up GCP credentials before running this action. Recommended: use [`google-github-actions/auth`](https://github.com/google-github-actions/auth) with Workload Identity Federation.

### Basic scan

```yaml
- uses: ppiankov/gcpspectre-action@v1
  with:
    project: my-gcp-project
```

### With Workload Identity Federation

```yaml
permissions:
  id-token: write
  contents: read

steps:
  - uses: actions/checkout@v4
  - uses: google-github-actions/auth@v2
    with:
      workload_identity_provider: projects/123456/locations/global/workloadIdentityPools/github/providers/github
      service_account: gcpspectre@my-project.iam.gserviceaccount.com
  - uses: ppiankov/gcpspectre-action@v1
    with:
      project: my-gcp-project
```

### Multiple projects

```yaml
- uses: ppiankov/gcpspectre-action@v1
  with:
    project: project-a,project-b,project-c
```

### Cost threshold

```yaml
- uses: ppiankov/gcpspectre-action@v1
  with:
    project: my-gcp-project
    min-monthly-cost: '25.0'
```

### CI gating — fail on high severity findings

```yaml
- uses: ppiankov/gcpspectre-action@v1
  with:
    project: my-gcp-project
    fail-on: high
    threshold: '3'
```

### Exclude labeled resources

```yaml
- uses: ppiankov/gcpspectre-action@v1
  with:
    project: my-gcp-project
    exclude-label: env=production,team=platform
```

### SARIF upload to GitHub Security tab

```yaml
- uses: ppiankov/gcpspectre-action@v1
  with:
    project: my-gcp-project
    format: sarif
    upload-sarif: 'true'
```

### Pin to specific version

```yaml
- uses: ppiankov/gcpspectre-action@v1
  with:
    version: '0.2.0'
    project: my-gcp-project
```

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `project` | No | — | GCP project ID (comma-separated for multiple) |
| `idle-days` | No | `7` | Lookback window for utilization metrics |
| `stale-days` | No | `90` | Age threshold for stale snapshots |
| `min-monthly-cost` | No | `1.0` | Minimum monthly cost to report (dollars) |
| `format` | No | `text` | Output format: `text`, `json`, `sarif`, or `spectrehub` |
| `timeout` | No | `10m` | Scan timeout |
| `fail-on` | No | — | Exit non-zero when findings meet severity (`high`, `medium`, `low`) |
| `threshold` | No | `1` | Minimum finding count to trigger non-zero exit (requires `fail-on`) |
| `exclude-label` | No | — | Exclude resources by label (comma-separated `key=value` or `key`) |
| `version` | No | `latest` | GCPSpectre version (e.g., `0.2.0`) |
| `args` | No | — | Additional arguments passed to `gcpspectre scan` |
| `upload-sarif` | No | `false` | Upload SARIF to GitHub Security tab (requires `format: sarif`) |

## Outputs

| Output | Description |
|--------|-------------|
| `exit-code` | Exit code from the scan (`0`=no findings, `1`=findings, `2`=error) |
| `report-path` | Path to generated report file in the runner temp directory |

## Required GCP permissions

GCPSpectre requires read-only access. Minimum roles:

- `roles/compute.viewer` — Compute Engine resources
- `roles/monitoring.viewer` — Cloud Monitoring metrics
- `roles/cloudsql.viewer` — Cloud SQL instances (optional)
- `roles/cloudfunctions.viewer` — Cloud Functions (optional)

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | No waste findings detected above the configured threshold |
| 1 | Findings detected; reported as a workflow warning |
| 2 | Configuration, authentication, download, or scan error |

## License

MIT
