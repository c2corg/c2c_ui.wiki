# Make a release

* On an up-to-date `master` branch, run command `npm version (major|minor|patch)` to update `package(-lock).json` versions, commit them and create a tag.
* Push the commit and the tag: `git push origin master --follow-tags`
* Do not push a tag made by hand: CI fails a release whose tag does not match the `package.json` version (it is the version `/health.json` reports).
* CI/CD process will automatically create the release from tag and generate release notes.

In order to produce nice release notes:
* Assign labels to pull requests
* See [release.yml](https://github.com/c2corg/c2c_ui/blob/master/.github/release.yml) to define categories.