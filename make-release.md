# Make a release

* On `master` branch, run command `npm version (major|minor|patch)` to update `package(-lock).json` versions and create a tag.
* Push tag `git push origin <tagname>`
* CI/CD process will automatically create the release from tag and generate release notes.

In order to produce nice release notes:
* Assign labels to pull requests
* See [release.yml](https://github.com/c2corg/c2c_ui/blob/master/.github/release.yml) to define categories.