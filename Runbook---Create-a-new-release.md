# Create a new release

## Overview

Follow these steps to create a new release. The high-level flow of a release is as follows:

1. Create a release branch & PR for each system
2. Stage the release candidate
3. Run integration tests
4. Test the release candidate manually
5. Any fixes should branch from & be merged into the `release` branch **not** `develop`. Otherwise, the staged release environment won't be updated.
5. Merge the release into `master` branch by approving & merging **with rebase** the release candidates' PRs.
    * This step will open PRs to merge `master` the branch back into `develop`.
6. Approve & merge those PRs named `Merge master into dev branch` **with rebase** to finish the release by updating `develop`. 

## Detailed steps

Follow these steps to create sample `0.0.1` release. Replace version `0.0.1` accordingly to create other versions. Release version numbers should follow [semantic versioning](https://semver.org/)

1. For every system (`ui`, `api`, `pipeline` & `worker`) trigger the gitHub action **Create a new release** with version parameter `0.0.1`
2. Wait for all PRs to be available in `iac` then:
    * Run `biomage stage ui/release-0.0.1 api/release-0.0.1 pipeline/release-0.0.1 worker/release-0.0.1`
    * Name the staging env `v001` so the rc is available under `https://ui-v001.scp-staging.biomage.net/`
3. TBD
4. Go to `https://ui-0.0.1.scp-staging.biomage.net/`
5. For every system approve & **rebase & merge** the PRs called `Release version 0.0.1`
6. For every system approve & **rebase & merge** the PRs called `Merge master into dev branch`

