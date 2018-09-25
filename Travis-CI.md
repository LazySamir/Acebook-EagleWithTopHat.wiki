## Travis CI

Travis is a continuous integration service. It builds and then tests software projects that are hosted on GitHub.

Sign up:

```
https://travis-ci.org/
```

As long as we were collaborators on the projects we had access to the repo connection on the travis site.

The next thing that needed to be done was to create a ```
.travis.yml
```
file in the root. The file contains information what language the project is in (ruby), information on services used (postgresql) and the script to run as console commands.

By adding the file into the project, travis automatically runs on every pull request. This is very helpful as it means that the person making the pull request can get automatic feedback before anyone else needs to review it. 

The complete build and tests are currently taking around 2 minutes.