# Shared GitHub Actions

## Configure a caller repository

1. Open `https://github.com/yuokada/<repo>/settings/actions`
1. Use the settings shown below.

![image](https://github.com/yuokada/shared-github-actions/assets/387284/07a7f7e1-f9cd-4566-a907-37ecdb18658a)

## Automatically approve Dependabot and Renovate pull requests

`autoapprove-dependabot.yml` approves minor and patch updates from Dependabot and Mend Renovate (`renovate[bot]`). A Renovate pull request qualifies when its standard update table has an `Update` column and every row is marked `minor` or `patch`.

In the caller repository, enable **Allow GitHub Actions to create and approve pull requests** and add the workflow below. If an existing caller filters for Dependabot, update its condition to also allow `renovate[bot]`.

```yaml
name: Approve dependency updates

on:
  pull_request_target:
    types: [opened, synchronize, reopened]

jobs:
  approve:
    permissions:
      pull-requests: write
    uses: yuokada/shared-github-actions/.github/workflows/autoapprove-dependabot.yml@master
    with:
      actor: ${{ github.actor }}
```

## Documentation

- [Reusing workflows in GitHub Docs](https://docs.github.com/en/actions/using-workflows/reusing-workflows)
  - [Japanese version](https://docs.github.com/ja/actions/using-workflows/reusing-workflows)
