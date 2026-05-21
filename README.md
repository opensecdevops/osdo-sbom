# osdo-sbom

> Part of the [OSDO Framework](https://github.com/opensecdevops/osdo) — Open SecDevOps

Generate Software Bill of Materials (SBOM) in SPDX and CycloneDX formats using Syft

## Quick Start

```yaml
- uses: opensecdevops/osdo-sbom@v2
```

## Inputs

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `path` | Path to generate SBOM from (directory or container image) | No | `.` |
| `source-type` | Source type (directory, image, archive) | No | `directory` |
| `format` | SBOM format (spdx-json, cyclonedx-json, spdx-tag-value, both) | No | `both` |
| `output-prefix` | Output file prefix | No | `sbom` |
| `include-dev-deps` | Include development dependencies | No | `false` |
| `validate` | Validate generated SBOM | No | `true` |
| `upload-artifact` | Upload SBOM as GitHub artifact | No | `true` |
| `results-dir` | Directory to store results | No | `.osdo/results` |

## Outputs

| Output | Description |
|--------|-------------|
| `sbom-spdx-file` | Path to SPDX SBOM file |
| `sbom-cyclonedx-file` | Path to CycloneDX SBOM file |
| `sbom-hash` | SHA256 hash of the primary SBOM |
| `packages-count` | Number of packages in SBOM |
| `valid` | Whether SBOM passed validation |

## Example

```yaml
name: Security Scan
on: [push, pull_request]

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: opensecdevops/osdo-sbom@v2
        with:
          path: "."
          source-type: "directory"
          format: "both"
          output-prefix: "sbom"
          include-dev-deps: "false"
          validate: "true"
          upload-artifact: "true"
```

## Part of OSDO

This action is part of the [OSDO Framework](https://github.com/opensecdevops/osdo). Use it standalone or combine with other OSDO actions:

- [osdo-sast](https://github.com/opensecdevops/osdo-sast) — Static Analysis
- [osdo-sca](https://github.com/opensecdevops/osdo-sca) — Dependency Scanning
- [osdo-secrets-scan](https://github.com/opensecdevops/osdo-secrets-scan) — Secret Detection
- [osdo-container-scan](https://github.com/opensecdevops/osdo-container-scan) — Container Security
- [osdo-iac-scan](https://github.com/opensecdevops/osdo-iac-scan) — IaC Scanning
- [osdo-sbom](https://github.com/opensecdevops/osdo-sbom) — SBOM Generation
- [osdo-sign](https://github.com/opensecdevops/osdo-sign) — Artifact Signing

## License

Apache-2.0
