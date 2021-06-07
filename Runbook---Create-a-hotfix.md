# Create a hotfix

## Overview

Hotfixes are urgent fixes that need to be deployed asap. In order to do so, the idea is to bypass the whole releasing mechanism or merging into develop, creating a new release, etc...

To do so the user needs to create a branch named `hotfix/*` (replace * by the new version) and open a PR into `master`. Only branches matching the pattern `hotfix/*` are allowed to merge into master.

Follow these steps to create a hotfix `0.0.2` for the `ui`.

1. Create a branch named `hotfix/0.0.2`
2. Stage the PR with `biomage stage ui/hotfix-0.0.2` & test it [OPTIONAL]
3. Merge the hotfix into `master` branch by approving & merging the PR you opened.
    * This step will open PRs to merge `master` the branch back into `develop`.
4. Approve & merge those PRs named `Merge master into dev branch` to finish the hotfix by updating `develop`. 