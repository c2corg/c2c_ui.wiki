[![CI/CD](https://raw.githubusercontent.com/wiki/c2corg/c2c_ui/images/architecture/ci-cd.png)](https://c2corg.github.io/v6_api/architecture/ci-cd.html)

*Click a diagram to open its interactive version (zoom, search, details, links to the source code).* More diagrams: [[Architecture diagrams]].

A good project comes with a good continuous integration/deployment.

As now, CI/CD is not finished yet. Here is a list of task, unticked ones are not done.

* When a commit is made a made on branch {branch-name}
  * [x] lint checks
  * [x] [Codacy](https://app.codacy.com/projects) checks
  * [x] [LGTM](https://lgtm.com/) checks
  * [x] Github static code checks
  * [x] build and deploy on https://c2corg.github.io/c2c_ui/{branch-name}
* When a commit is made on `master` 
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
  
Note : a build list is available on https://c2corg.github.io/c2c_ui/. Only actives branches are shown, but all past branches are available.