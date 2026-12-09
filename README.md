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
| `image-secret-scan` | Builds the repository's image and runs the [Trivy](https://github.com/aquasecurity/trivy) secret scanner on its layers and config, on pull requests and pushes to the default branch | On a CRITICAL or HIGH finding (see `IMAGE_SECRET_SCAN_MODE`) |

The only inputs say where to store the SBOM (see [SBOM in S3](#sbom-in-s3)): callers cannot change tool versions, rules or which checks run. No job needs a secret. `secret-scan` and `dependency-scan` set `contents: read` themselves; `sbom` takes the permissions of the caller job, so the caller grants `contents: read`, plus `id-token: write` only when it stores the SBOM in S3. Only `pull_request` and `push` events are supported: on any other event `secret-scan` fails and the other jobs are skipped.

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

The checks appear as `security / secret-scan`, `security / dependency-scan`, `security / sbom` and `security / image-secret-scan` (caller job / called job). Require `security / secret-scan` in a ruleset to block merging when a secret is found. Renaming the caller job changes the check names.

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

### SBOM in S3

Optional, for repositories whose SBOMs are kept past the 90 days of the artifact. With both inputs set, each push to the default branch also writes the SBOM to S3:

```
s3://<bucket>/github/<repo>/<YYYY>/<MM>/<sha>.cdx.json   # UTC month of the run
s3://<bucket>/github/<repo>/latest.cdx.json
```

| Input | Description | Default |
|-------|-------------|---------|
| `sbom-aws-role-arn` | IAM role the `sbom` job assumes through GitHub OIDC | `""` (no upload) |
| `sbom-s3-bucket` | Bucket for the SBOM, owned by the role's account | `""` (no upload) |
| `sbom-aws-region` | Region of the bucket | `us-east-1` |

Set both or neither: only one of them fails the `sbom` job. The caller job must also grant `id-token: write`:

```yaml
jobs:
  security:
    permissions:
      contents: read
      id-token: write  # only the sbom job gets it; the other jobs drop it
    uses: zimran-tech/zimran-actions/.github/workflows/security.yml@<commit sha>  # security-v1
    with:
      sbom-aws-role-arn: arn:aws:iam::123456789012:role/github-sbom-upload
      sbom-s3-bucket: my-sbom-bucket
```

- **Caller Grants the Token:** GitHub checks the permissions of every job of a called workflow when the run starts, before any `if:`. If the `sbom` job asked for `id-token: write` itself, every caller that grants only `contents: read` would fail to start, `secret-scan` included. So the job has no permissions block and takes the caller job's. Callers that do not upload keep `contents: read` and see no change; no caller should grant more.
- **No Stored Keys:** The job gets 15-minute credentials of the role through GitHub OIDC (`aws-actions/configure-aws-credentials`, pinned by SHA), after Syft has run. They are masked, never set as outputs, and removed when the job ends.
- **Narrow Role:** The role's trust policy should accept only the caller repository, its default branch (`sub`) and this workflow (`job_workflow_ref` = `zimran-tech/zimran-actions/.github/workflows/security.yml@...`), so no other workflow of the repository can use it. The job calls only `s3:PutObject`; with an SSE-KMS bucket the role also needs `kms:GenerateDataKey` on the bucket key. Encryption is the bucket's default: the job sends no encryption headers.
- **Right Bucket:** Uploads carry `--expected-bucket-owner` with the account of the role, so a bucket of the same name in another account is refused.
- **Failures Show:** A failed upload fails the `sbom` job. The artifact is uploaded before, so the SBOM is not lost.

### Image Secret Scan

- **What Is Scanned:** the image the repository builds. Dockerfiles are found in the repository: `docker/Dockerfile` and `Dockerfile` with the repository root as context, as the deploy workflows build them; if neither exists, each tracked `<dir>/Dockerfile` with `<dir>` as context. No Dockerfile: nothing to scan, the job passes.
- **How:** the image is built from the checked-out commit without build args or secrets, saved to a tarball, and Trivy, pinned by digest, reads the tarball without network: every layer plus the image config (ENV, build history).
- **Platform:** the image is built for the platform the repository deploys: the first `platforms: linux/...` (or `--platform linux/...`) in its workflows, otherwise the runner's. When that differs from the runner (`linux/arm64` on x86 runners), QEMU is installed first (`tonistiigi/binfmt`, pinned by digest), as the deploy workflows do with `docker/setup-qemu-action`. Base images published for one architecture only still resolve.
- **Values Stay Hidden:** the log, the job summary and the `security-image-secret-scan` artifact show the rule, severity, file and line only.
- **Mode:** the repository or organization variable `IMAGE_SECRET_SCAN_MODE`: `enforce` (default) fails on a CRITICAL or HIGH finding, `report` never fails, `off` skips the job. Changing it needs no new pin.
- **Exceptions:** `.trivyignore.yaml` and `trivy-secret.yaml` are read from the default branch only, so a pull request cannot allow its own leak.
- **Private Base Images:** with `image-scan-aws-role-arn` set (and `id-token: write` on the caller job), the job logs Docker in to that account's ECR with 15-minute credentials before building. The role should only pull the base image repositories and trust only this workflow (`job_workflow_ref`). A Dockerfile that does not build here is reported as not scanned, with a warning.

```yaml
permissions:
  contents: read
  id-token: write  # only sbom and image-secret-scan get it; the other jobs drop it

jobs:
  security:
    uses: zimran-tech/zimran-actions/.github/workflows/security.yml@<commit sha>  # security-v1
    with:
      image-scan-aws-role-arn: arn:aws:iam::123456789012:role/github-image-scan-pull
```

### Releasing

Callers pin the full commit SHA of a reviewed `develop` commit, with the `security-v1` tag named in a comment. This repository has no tag or branch protection yet, so a tag pin would let anyone with write access move it and change the checks in every repository at once; a SHA cannot move.

Once a tag ruleset on `refs/tags/security-v*` restricts creations, updates and deletions to organization admins (no bypass for Actions, apps or deploy keys), callers can switch to `@security-v1`. From then on a change here reaches every repository by moving the tag to a reviewed commit, with no change in the callers. Until then, every change here is rolled out by bumping the SHA in each caller.

Require `security / secret-scan` in a ruleset that targets exactly the repositories that call this workflow, not in an organization-wide ruleset: a repository without the caller never reports that check and would be blocked from merging.

## Contributing

Contributions are welcome! Please open an issue or submit a pull request. 