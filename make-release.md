# Make a release

* On `master` branch, run command `npm version (major|minor|patch)` to update `package(-lock).json` versions and create a tag.
* Push tag
* CI/CD process will automatically create the release from tag.
* Once the release is published, edit it and use GitHub autogeneration.

In order to produce nice release notes:
* Assign labels to pull requests
* See [release.yml](https://github.com/c2corg/c2c_ui/blob/master/.github/release.yml) to define categories.