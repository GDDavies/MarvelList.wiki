Release frequency

When to do a releases is determined by the unreleased changes in the codebase, so for example if there is a big new feature added to the codebase then we will create a new release for these changes. Or if there is a critical bug then we would create a new release for it. We don't create releases at arbitrary time intervals because updates to the codebase are too infrequent to make this worthwhile.

Once it has been decided that we will do a release to the App Store, the process should be as follows:

Code freeze

We want to isolate the necessary changes for the release so if, for example, we later discover that are regressions then we can more easily find and fix the root cause because we don't also have to look at any other unrelated changes. The simplest way to do this is to create a release branch. This release branch should be tagged with the release version. Prior to creating the release branch we should run tests and ensure they're all passing. If any tests fail then those should be fixed before creating the branch. Note that this shouldn't cause issues if we need to create a critical bug fix branch, because as documented later in the process, we will only create a release candidate once all tests are passing.

------------------- master ---------
             |
             |----- v1.1.0
                  |--------v1.1.1

Create initial build

Create the initial build using `fastlane`, download it (I would recommend Firebase App Distrution or App Center Distribute) and test it with a focus on the changes related to the release. It is also a good idea to do a general regression test, e.g. run through some of the most important flows to make sure everything still looks ok.

Release roll out

Releases should be rolled out in a [Phased Release](https://developer.apple.com/help/app-store-connect/update-your-app/release-a-version-update-in-phases/) so that if an issue is found we can pause the roll out to check/fix the issue and create a new release if required.

Feature flags

We should explore using feature flags to dynamically enable/disable features without requiring a new build. This can be achieved with [Firebase Remote Config](https://firebase.google.com/docs/remote-config) and will allow us to turn on features in a gradual way to minimise risk. As we already use Firebase in the project it wouldn't require many changes.

* Major, minor and patch
