# Play with git branches

## Add the remote repository
First, the repository of Randy should be set as a remote repository: 
```
$ git remote add rmackay9 https://github.com/rmackay9/rmackay9-ardupilot.git
```
Then fetch the data from the newly imported repository.
```
$ git fetch rmackay9
```

## Create mirror branches
In order to mirror the status of the `ap-telemetry1` on the remote Randy's repository, a new branch is created with the remote repository as upstream.
```
$ git checkout -b ap-telemetry1 rmackay9/ap-telemetry1
```
On local development environment, a new branch is created to add future local changes.
```
$ git checkout -b ap-telemetry2
```

## Confirm settings
The current status of the `ap-telemetry1` branch should be:
```
$ git checkout ap-telemetry1
> Switched to branch 'ap-telemetry1'
> Your branch is up-to-date with 'rmackay9/ap-telemetry1'.
```
And the status of the `ap-telemetry2` branch should be:
```
$ git checkout ap-telemetry2
> Switched to branch 'ap-telemetry2'
> Your branch is up-to-date with 'origin/ap-telemetry2'.
```

## Update branches
When new features should be added from local environment into `aptj-dev` repository. 
```
$ git checkout LOCAL_BRANCH
$ git rebase ap-telemetry2
$ git checkout ap-telemetry2
$ git merge LOCAL_BRANCH
$ git push
```

When new features should be added from Randy's repository into 'aptj-dev'.
```
$ git checkout ap-telemetry1
$ git pull
$ git rebase ap-telemetry2
$ git checkout ap-telemetry2
$ git merge ap-telemetry1
$ git push
```