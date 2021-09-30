# Create a new release

## Overview

The releases are created by using Github's Release method. Whenever a new release is created, the CI script picks it up and deploys it into [IAC releases folder](https://github.com/biomage-ltd/iac/tree/master/releases/production). Currently, before creating a release the testing will be conducted on `develop` environment so there is no need to stage anything else. The flow to make a releases is to first test everything in `develop` and check the integration tests. Once the testing is finished, just tag all the repos to be released. In the end, apply any available migrations. The `testing` repository should also be released with the rest of repositories as new tests might depend UI changes or UI / api changes might require test changes and only the last tagged changes of the `testing` repo are run during.

1. Make sure the integration tests **for the master branch** pass.
    1. If there are new merges since the last nightly test run the integration tests manually by:
    2. Go to https://github.com/biomage-ltd/testing/actions/workflows/run-e2e.yaml
    3. Trigger the workflow setting the branch to `master` and the environment to `staging`.
2. Test the `develop` environment (https://ui-default.scp-staging.biomage.net/) manually following [this document](https://docs.google.com/document/d/1i06fYeseTdjOhex-MVsdno8ReMbvksMBjIVIiZLWoWI/edit?usp=sharing)
3. If everything is OK proceed to release 
4. Next steps should be done for each repo **testing included**. UI repo is used as example.
5. Go to https://github.com/biomage-ltd/ui/releases
6. Click draft new release.
7. Decide a new release number following [semantic versioning](https://semver.org/)
8. Set both the `tag version` and `title` to the new release number.
9. Add a short description of the new release.
10. Publish the release. It will trigger a github workflow to deploy them into IAC. 
12. Go to https://github.com/biomage-ltd/ui/actions and check that every github workflow finishes correctly.
13. Check that the new release is available in https://github.com/biomage-ltd/iac/tree/master/releases/production
14. For the UI / API go to Lens & check that the pods are updated to the last release.