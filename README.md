# Deploy to EKS Composite Action

This composite action provides a standardized workflow for deploying services to an Amazon EKS cluster using Helm. It integrates with a centralized Helm values repository to manage environment-specific configurations.

## Features

- **Standardized Deployments:** Enforces a consistent deployment process across all services.
- **Centralized Configuration:** Uses a separate repository for Helm values, promoting consistency and easier management.
- **AWS Integration:** Assumes an IAM role and logs into ECR automatically.
- **Optional API Docs Update:** Can trigger a workflow to update API documentation after a successful deployment.

## Usage

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write # Required for AWS OIDC
    steps:
      - name: Deploy to Staging
        uses: zimran/zimran-actions@v1
        with:
          service_name: 'my-service'
          environment: 'staging'
          helm_version: '1.2.3'
          k8s_namespace: 'my-namespace'
          image_name: ${{ steps.docker-build.outputs.image-name }}
          product_name: 'my-product'
          values_repository: 'my-org/my-helm-values'
          aws_role: 'arn:aws:iam::123456789012:role/my-deploy-role'
          aws_region: 'us-east-1'
          cluster_name: 'my-eks-cluster'
          github_pat: ${{ secrets.MY_PAT }} # If values repo is private
```

## Inputs

| Input               | Description                                                                                                   | Required | Default                             |
|---------------------|---------------------------------------------------------------------------------------------------------------|----------|-------------------------------------|
| `service_name`      | The name of the service to deploy. Must match the service name in the values repository.                      | `true`   | `N/A`                               |
| `environment`       | The deployment environment (e.g., 'staging', 'production').                                                   | `true`   | `N/A`                               |
| `helm_version`      | The version of the Helm chart to deploy.                                                                      | `true`   | `N/A`                               |
| `k8s_namespace`     | The Kubernetes namespace to deploy into.                                                                      | `true`   | `N/A`                               |
| `image_name`        | The name of the Docker image to deploy.                                                                       | `true`   | `N/A`                               |
| `product_name`      | The name of the product for documentation purposes.                                                           | `true`   | `N/A`                               |
| `values_repository` | The centralized repository for Helm values (e.g., 'your-org/product-helm-values').                            | `false`  | `'your-org/product-helm-values'`    |
| `aws_role`          | The AWS IAM role to assume for deployment.                                                                    | `true`   | `N/A`                               |
| `aws_region`        | The AWS region of the EKS cluster.                                                                            | `true`   | `N/A`                               |
| `cluster_name`      | The name of the EKS cluster.                                                                                  | `true`   | `N/A`                               |
| `debug_enabled`     | Enable debug output for Helm.                                                                                 | `false`  | `'false'`                           |
| `update_api_docs`   | Set to 'true' to trigger the API documentation update workflow.                                               | `false`  | `'false'`                           |
| `github_pat`        | GitHub Personal Access Token for checking out the values repository. Using `GITHUB_TOKEN` is recommended.     | `false`  | `${{ github.token }}`               |

## Security Reusable Workflow

`.github/workflows/security.yml` runs the security checks of a repository from one place. Each check is a job of its own:

| Job | What it does | Fails the job |
|-----|--------------|---------------|
| `secret-scan` | [Gitleaks](https://github.com/gitleaks/gitleaks) on the new commits of a pull request or a push | When it finds a secret |
| `dependency-scan` | [OSV-Scanner](https://github.com/google/osv-scanner) on the lockfiles of the pull request head or the pushed commit | Never for now: report only |
| `sbom` | [Syft](https://github.com/anchore/syft) CycloneDX SBOM of the source tree, on pushes to the default branch | Only when Syft fails |

There are no inputs: callers cannot change tool versions, rules or which checks run. Every job only needs `contents: read` and no secrets. Only `pull_request` and `push` events are supported: on any other event `secret-scan` fails and the other jobs are skipped.

### Usage

```yaml
name: Security

on:
  pull_request:
  push:
    branches: [main]  # the repository's default branch

permissions:
  contents: read

jobs:
  security:
    uses: zimran-tech/zimran-actions/.github/workflows/security.yml@<commit sha>  # security-v1
```

The checks appear as `security / secret-scan`, `security / dependency-scan` and `security / sbom` (caller job / called job). Require `security / secret-scan` in a ruleset to block merging when a secret is found. Renaming the caller job changes the check names.

### Secret Scan

- **Rules From the Default Branch:** `.gitleaks.toml` and `.gitleaksignore` are read from the repository's default branch. The copies in the pull request are ignored, so a pull request cannot loosen the scan it is checked against.
- **Only New Commits:** A pull request is scanned from its base to its head, a push from the previous commit to the pushed one. Older history is not reported again.
- **No Self-Approval:** Inline `gitleaks:allow` comments are ignored.
- **Pinned Gitleaks:** The Gitleaks image is pinned by digest and runs without network on a read-only copy of the repository. Pull request code is only read, never executed.

### Dependency Scan

- **Report Only:** Known vulnerabilities are listed in the job summary (counts by severity, the most severe findings with their fixed versions) and the full OSV-Scanner JSON is uploaded as the `security-dependency-scan` artifact. The job does not fail on findings or on a scanner error. The plan is to fail it when a pull request adds a CRITICAL vulnerability that already has a fix, and then to require it.
- **Lockfiles Only:** The scan reads lockfiles such as `package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`, `uv.lock`, `poetry.lock`, `requirements*.txt`, `gradle.lockfile`, `Package.resolved` and `Gemfile.lock`, in every directory. Requirements in a `requirements/` directory (`base.txt`, `dev.txt`) are included. A `pyproject.toml` or `build.gradle.kts` without a lockfile gives nothing to scan, and a requirement without an exact `==` version cannot be checked precisely.
- **Network:** OSV-Scanner sends package names and versions to the OSV API (`api.osv.dev`). Nothing else leaves the runner: transitive resolution and call analysis are turned off, and no token or secret is passed to the scanner.
- **Nothing Runs:** The pinned OSV-Scanner image only parses files on a read-only copy of the repository. No package manager or build tool is started.
- **Ignores From the Default Branch:** Only the top-level `osv-scanner.toml` of the default branch is used. Copies in the pull request, at any depth, are ignored. Files matched by `.gitignore` are scanned too.

### SBOM

- **Default Branch Only:** Each push to the default branch gets a CycloneDX SBOM of its source tree, kept for 90 days as the `security-sbom` artifact. Pull requests skip the job.
- **Pinned Syft:** The Syft image is pinned by digest and runs without network on a read-only copy of the repository.

### Releasing

Callers pin the full commit SHA of a reviewed `develop` commit, with the `security-v1` tag named in a comment. This repository has no tag or branch protection yet, so a tag pin would let anyone with write access move it and change the checks in every repository at once; a SHA cannot move.

Once a tag ruleset on `refs/tags/security-v*` restricts creations, updates and deletions to organization admins (no bypass for Actions, apps or deploy keys), callers can switch to `@security-v1`. From then on a change here reaches every repository by moving the tag to a reviewed commit, with no change in the callers. Until then, every change here is rolled out by bumping the SHA in each caller.

Require `security / secret-scan` in a ruleset that targets exactly the repositories that call this workflow, not in an organization-wide ruleset: a repository without the caller never reports that check and would be blocked from merging.

## Contributing

Contributions are welcome! Please open an issue or submit a pull request. 