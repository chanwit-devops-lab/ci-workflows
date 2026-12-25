# ci-workflows

Reusable GitHub Actions workflows for the DevOps lab. Consumers pin a tag, never `main`.

| Workflow | What it checks |
|---|---|
| `terraform.yml` | `fmt`, `validate`, TFLint, `terraform test`, Checkov |
| `secret-scan.yml` | Gitleaks over the full history |
| `dependency-scan.yml` | Trivy on lock files and Dockerfiles |
| `codeql.yml` | CodeQL static analysis |
| `container-image.yml` | Builds and scans an image, then pushes it with an SBOM and signs it |
| `promote.yml` | Opens the pull request in `gitops` that deploys the images a run signed |

```yaml
jobs:
  terraform:
    uses: chanwit-devops-lab/ci-workflows/.github/workflows/terraform.yml@1.0.0
    with:
      directories: '["kind-cluster"]'
  secrets:
    uses: chanwit-devops-lab/ci-workflows/.github/workflows/secret-scan.yml@1.0.0
```

Set `upload_results: true` to send every finding to GitHub code scanning, where
DefectDojo collects them. The calling job must then grant `contents: read`,
`actions: read` and `security-events: write`. Do this on `main` only, so pull
requests do not change the recorded state.

Actions are pinned by commit and images by digest. Tags are `x.y.z`: a removed
or renamed input is a major change.
