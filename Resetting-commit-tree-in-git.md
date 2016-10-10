## Resetting commit tree after pull request is squashed and accepted

Problem: My pull request was just accepted and squashed in GitHub. I would like to force my local branch to accept that squash.

`git fetch --all`

`git log upstream/master --`

Use this log to inspect that your recently accepted pull request is in that tree. The "--" afterwards ensures that it's looking at the remote, not just the remote tracking branch (although the fetch should make sure that is also up to date).

Type "q" to exit the log.

`git reset --hard upstream/master --`

`git push -f origin master`