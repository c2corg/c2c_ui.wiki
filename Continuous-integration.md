[![CI/CD](https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/architecture/ci-cd.png)](https://c2corg.github.io/v6_api/architecture/ci-cd.html)

*Click a diagram to open its interactive version (zoom, search, details, links to the source code).* More diagrams: [[Architecture diagrams]].

A good project comes with a good continuous integration/deployment.

As now, CI/CD is not finished yet. Here is a list of task, unticked ones are not done.

* When a commit is made a made on branch {branch-name}
  * [x] lint checks
  * [x] [Codacy](https://app.codacy.com/projects) checks
  * [x] [LGTM](https://lgtm.com/) checks
  * [x] Github static code checks
  * [x] build and deploy a test version on https://c2corg.github.io/c2c_ui/{branch-name}/ (see [Test versions](#test-versions-github-pages) below)
* When a commit is made on `master` 
  * [x] build and deploy on https://c2corg.github.io/c2c_ui/master/
  * [x] Run `messages:extract` task and send `.po` translation file to transifex
  * [ ] deploy on www.demov6.camptocamp.org
* Once a day
  * [x] load new translated strings from transifex, and create `translations-{lang}` branches + PR
* When a release is published on github
  * [x] build&send a docker image
    * It's actually an overkill : docker image is sent on each PR...
  * [x] complete release description with git logs
* When an release image is available on docker
  * [ ] deploy on www.camptocamp.org
  * [ ] Send a message on camptocamp forum
  
## Test versions (GitHub Pages)

Each branch, pull request and release tag is built and published on GitHub Pages, so a change can be tried without installing anything:

* **`master`**: https://c2corg.github.io/c2c_ui/master/
* **A pull request**: `https://c2corg.github.io/c2c_ui/<branch-name>/`, the first `/` of the branch name being replaced by `-` (`feat/user-removal-requests` gives `feat-user-removal-requests`).
* **The list of the available builds**: https://c2corg.github.io/c2c_ui/

How it works:

* The deployment of a pull request waits for the approval of a maintainer (GitHub environment `pr-preview`), since it publishes code that is not reviewed yet. Pushes on `master` and tags are deployed without approval.
* No preview for pull requests from forks and for Dependabot.
* The preview is removed when the pull request is merged or closed.
* GitHub Pages is static: the URLs are not "pretty" (no server redirection), and the backend can be chosen from the navigation bar.

Workflows: `.github/workflows/ci.yml` (job `github-pages`) and `.github/workflows/gh-pages-cleanup.yml`.
