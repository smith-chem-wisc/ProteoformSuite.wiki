1. Resetting commit tree after pull request is squashed and accepted

git fetch --all

git log upstream/master --

_Note: Use the log to inspect that your commit is in that tree. The "--" afterwards ensures that it's looking at the remote, not just the remote tracking branch (although the fetch should make sure that is also up to date)._

Type "q" to exit the log.

git reset --hard upstream/master --

git push -f origin master