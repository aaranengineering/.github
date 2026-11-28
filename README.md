# Aaran Engineering `.github`

This repository contains shared GitHub configuration for the
[aaranengineering](https://github.com/aaranengineering) organization.

It is intended to hold organization-wide resources such as reusable GitHub Actions
workflows, community health files, and repository templates.

## Reusable workflows

Reusable workflows belong in `.github/workflows/` and must include a
`workflow_call` trigger.

Repositories in this organization can call a workflow with:

```yaml
jobs:
  shared:
    uses: aaranengineering/.github/.github/workflows/<workflow>.yml@main
```

Refer to each workflow's file for its required inputs and secrets.

## Repository structure

```text
.github/
  workflows/  # Reusable and organization-level workflows
```