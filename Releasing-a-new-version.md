# Releasing a Snapshot
Snapshot builds are automatically published to https://oss.jfrog.org/artifactory/oss-snapshot-local with every build on the `master` branch.

# Releasing a new Version
Releases are automatically published to JCenter with every build on the `release` branch. So, if you want to release a new version, merge the current `master` into `release`. 

Don't forget to increment the version number in `build.gradle` directly after a merge into `release`.