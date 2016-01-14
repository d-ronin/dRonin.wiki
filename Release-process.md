* Prepare the tag
```
    git fetch upstream
    git checkout upstream/next
    git tag -a release-YYYYDDMM       [date in UTC, give an appropriate descriptive message]
    git push upstream release-YYYYDDMM
```
* Trigger the build

>    http://jar.lyle.org:8080/job/dronin/build?delay=0sec

> Specify the tag for the githash

* Write the release notes for the tag on Github

>     https://github.com/d-ronin/dRonin/releases

* Download and upload the artifacts (yuck)

* Confirm artifacts, etc.

* Push the tag to master
```
    git push upstream HEAD:master
```