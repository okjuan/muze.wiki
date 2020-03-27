### Prerequisites
* The `Procfile` in the repo is important: it tells Heroku how to start the app.
* Environment variables need to be set on the remote server (see [Heroku docs](https://devcenter.heroku.com/articles/config-vars))

### How to Deploy
Deploy the master branch (or would this do the current branch?):
```
$ git push staging master
```

Or if you've rebased and `staging master` has diverged from your local `master`:
```
$ git push --force-with-lease staging master
```

Deploy a specific branch:
```
$ git push staging specific_branch_name:master
```

### Logs
```
$ heroku logs --tail
```

### Notes
* Heroku app name: `muze-player` (see on CLI with `heroku apps`)
* Heroku remote git repos: (you can have [multiple heroku remotes](https://devcenter.heroku.com/articles/git) e.g. `dev`, `prod`, etc.)
  * `staging` -- the first one I created and the only one as of Sept 2019
