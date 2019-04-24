A good project comes with a good continuous integration/deployment.

As now, CI/CD is not finished yet. Here is a list of task, unticked ones are not done.

* When a commit is made a made on branch {branch-name}
  * [x] lint checks
  * [x] [Codacy](https://app.codacy.com/projects) checks
  * [x] [LGTM](https://lgtm.com/) checks
  * [x] build and deploy on https://c2corg.github.io/c2c_ui/{branch-name}
  * [x] build&send a docker image
* When a commit is made on `master` 
  * [ ] Run `messages:extract` task and send `.po` translation file to transifex
  * [ ] deploy on www.demov6.camptocamp.org
* Once a day
  * [ ] load new translated strings from transifex, and create `translations-{lang}` branches + PR
* When a release is published on github
  * [ ] Add release description with git logs
  * [ ] deploy on www.camptocamp.org
  
Note : a build list is available on https://c2corg.github.io/c2c_ui/. Only actives branches are shown, but all past branches are available.