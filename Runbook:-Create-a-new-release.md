# Create a new release

## Overview

The releases are created by using Github's Release method. Whenever a new release is created, the CI script picks it up and deploys it into [IAC releases folder](https://github.com/parsebio/releases/tree/master/production). The flow to make a releases is to first test everything in `develop` (https://ui-default.staging.trailmaker.parsebiosciences.com/). Once the testing is finished, just tag all the repos to be released. In the end, apply any available migrations.

2. Test the `develop` environment (https://ui-default.staging.trailmaker.parsebiosciences.com//) manually.
3. If everything is OK proceed to release .
4. Next steps should be done for each repo **testing included**. UI repo is used as example.
5. Go to https://github.com/parsebio/ui/releases
6. Click draft new release.
7. Decide a new release number following [semantic versioning](https://semver.org/)
8. Set both the `tag version` and `title` to the new release number.
9. Add a short description of the new release.
10. Publish the release. It will trigger a github workflow to deploy them into IAC. 
12. Go to https://github.com/parsebio/ui/actions and check that every github workflow finishes correctly.
13. Check that the new release is available in https://github.com/parsebio/releases/tree/master/production
14. For the UI / API go to Lens & check that the pods are updated to the last release.