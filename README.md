# Shared GitHub Actions

## Configure a caller repository

1. Open `https://github.com/yuokada/<repo>/settings/actions`
1. Use the settings shown below.

![image](https://github.com/yuokada/shared-github-actions/assets/387284/07a7f7e1-f9cd-4566-a907-37ecdb18658a)

## Automatically approve or merge dependency updates

`dependency-updates.yml` approves minor and patch updates from Dependabot and Mend Renovate (`renovate[bot]`). A Renovate pull request qualifies when its standard update table has an `Update` column and every row is marked `minor` or `patch`.

In the caller repository, enable **Allow GitHub Actions to create and approve pull requests** and add the workflow below.

```yaml
name: Approve dependency updates

on:
  pull_request_target:
    types: [opened, synchronize, reopened]

jobs:
  approve:
    permissions:
      pull-requests: write
    uses: yuokada/shared-github-actions/.github/workflows/dependency-updates.yml@master
    with:
      actor: ${{ github.actor }}
```

Approval is enabled by default. To also squash merge eligible Dependabot pull requests with administrator privileges, set `merge: true` under `with` and grant `contents: write` alongside `pull-requests: write`. For merge-only calls, also set `approve: false`. Renovate pull requests are eligible for approval only.

Existing callers can continue using `autoapprove-dependabot.yml` and `automerge-dependabot.yml`. To combine two existing calls into one, use `dependency-updates.yml` with `merge: true` and both write permissions.

## Documentation

- [Reusing workflows in GitHub Docs](https://docs.github.com/en/actions/using-workflows/reusing-workflows)
  - [Japanese version](https://docs.github.com/ja/actions/using-workflows/reusing-workflows)
