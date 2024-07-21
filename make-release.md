# Make a release

* On `master` branch, run command `npm version (major|minor|patch)` to update `package(-lock).json` versions and create a tag.
* Push tag
* CI/CD process will automatically create the release from tag and generate release notes.

In order to produce nice release notes:
* Assign labels to pull requests
* See [release.yml](https://github.com/c2corg/c2c_ui/blob/master/.github/release.yml) to define categories.

To make a release from https://github.com, you can follow this doc : https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository without forgetting to click "Generate release notes" so it fills the description with all the changes made from the latest release and mention contributors.
