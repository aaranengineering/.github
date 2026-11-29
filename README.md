# Aaran Engineering `.github`

Shared GitHub configuration and reusable workflows for the Aaran Engineering
organization.

## Reusable workflows

Workflows in `.github/workflows/` are called from a repository's own workflow.
Ready-to-copy caller examples are in
[`.github/workflow-templates/`](.github/workflow-templates/).

| Workflow | Purpose | Credentials |
| --- | --- | --- |
| `terraform-plan.yml` | Terraform init, validate, and plan for pull requests. Fork pull requests are skipped because they do not have access to caller secrets. | Optional backend token and GitHub App credentials, depending on the repository configuration. |
| `terraform-deploy.yml` | Plan on the default branch, then apply that exact plan after the caller repository's deployment environment is approved. | Optional backend token and GitHub App credentials, depending on the repository configuration. |
| `tflint.yml` | Run TFLint in a Terraform directory. | None. |
| `checkov.yml` | Scan Terraform configuration with Checkov. | None. |
| `python-audit.yml` | Run Ruff, Bandit, and pip-audit against a Python project and its requirements file. | None. |
| `python-test.yml` | Install a Python requirements file and run pytest. | None. |

### Terraform credentials and approval

Pass only the credentials required by the calling repository:

| Name | Type | When it is needed |
| --- | --- | --- |
| `GITLAB_TF_TOKEN` | Actions secret | When the Terraform HTTP backend uses GitLab. Grant it permission to read and write/lock state in the relevant GitLab project. It is optional for other backends. |
| `GH_APP_ID` | Actions variable | Set this as `github_app_id` when Terraform needs GitHub API access beyond the caller's `GITHUB_TOKEN` permissions. |
| `GH_APP_PRIVATE_KEY` | Actions secret | Pass this when `github_app_id` is set. The GitHub App must be installed for the target owner and have the permissions Terraform needs; the templates request repository administration write access. |

The GitHub App token action resolves the installation from the owner, so a
separate installation ID is not needed.

When no App ID is supplied, Terraform receives the workflow's built-in
`GITHUB_TOKEN`. Set any additional token permissions in the calling workflow;
the reusable workflows do not request elevated permissions.

The deploy workflow applies only after its `plan` job succeeds and reports
changes. Its `deploy` job targets the named GitHub Actions environment (default:
`production`). Configure required reviewers and any other protection rules on
that environment in each consuming repository. The plan is printed in the plan
job log before the approval gate; the binary plan is passed to the deploy job as
a seven-day workflow artifact. The exact Terraform version used to plan is used
to apply the plan. Treat plan logs and artifacts as sensitive.

### Calling a workflow

```yaml
jobs:
  terraform-plan:
    uses: aaranengineering/.github/.github/workflows/terraform-plan.yml@main
    with:
      working_directory: infra
    secrets:
      GITLAB_TF_TOKEN: ${{ secrets.GITLAB_TF_TOKEN }}
```

The inputs and secrets for each reusable workflow are declared in its file.
Templates use `@main` to make updates easy to adopt; pin calls to a reviewed tag
or commit SHA when you need immutable workflow versions.

## Workflow templates

The templates directory contains caller workflows that can be copied into a
repository's `.github/workflows/` directory:

- `terraform-plan.yml`: Terraform plan on pull requests.
- `terraform-deploy.yml`: Plan on `main`, then apply after environment approval.
- `tflint.yml`: TFLint for the Terraform directories.
- `checkov.yml`: Checkov scan for Terraform.
- `python-audit.yml`: Ruff, Bandit, and dependency audit for Python.
- `python-test.yml`: pytest for Python.

Update the paths (including the Python source directory, default `src/`),
Python version, requirements file, and Terraform directory in the caller
workflow to match the consuming repository.

## Checkov exceptions

The reusable Checkov workflow uses the [`.checkov.yml`](.checkov.yml) config
from this shared repository, so consuming repositories do not need to copy it.
Add Checkov IDs under `skip-check` to disable those checks across all
repositories using the workflow. This is a global exemption and does not record
a reason in Checkov's results. For an exception limited to one Terraform
resource, prefer an inline comment with a reason:

```hcl
#checkov:skip=CKV_AWS_20:Explain why this exception is acceptable
resource "aws_s3_bucket" "example" {
  # ...
}
```
