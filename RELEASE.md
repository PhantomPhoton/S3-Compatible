# Release Process

* Create a new GitHub release. The associated tag triggers the **Version bump** workflow, which opens or updates a pull request to increment the patch version in `custom_components/s3_compatible/manifest.json`.
* For a major or minor version bump, run **Actions → Version bump → Run workflow** and enter the desired higher `X.Y.Z` version.
* Merge the version bump pull request before creating the next release.
