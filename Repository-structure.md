> [Wiki](Home) ▸ [[Developer Documentation]] ▸ **Repository structure**

We try to maintain a repository structure that mimics [git-flow](http://nvie.com/posts/a-successful-git-branching-model/).

* The `master` branch should always contain code that is "production-ready" (or as close to that as is reasonable before an official stable release is announced).
* The `develop` branch contains the latest integrated code.
* The `trunk` branch is an exact mirror of [this project's WordPress.org-hosted repository](https://plugins.trac.wordpress.org/browser/buoy). (This mirrors an SVN repository.)

Every push or pull request to [these branches](https://github.com/meitar/better-angels/blob/a22757523c767236755bd9f6d4eb4e1d8492b48f/.travis.yml#L14) is automatically built and tested by [Travis-CI](https://travis-ci.org/meitar/better-angels) against the ([PHPUnit](http://phpunit.de/)) unit tests defined in the repository's `tests/` directory.
