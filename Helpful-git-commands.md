## Drop commits to reflect a pull request that was squashed and accepted
First, create a branch that follows upstream:
`git branch upstream_following upstream/master`

Then, rebase your master branch on the upstream following branch:
`git checkout master`
`git rebase -i upstream_following`

This will open VIM, a commandline text editor. From here, you can change how your newest commits should be stacked on the upstream_following branch. In this instance, you will want to 
1. The list goes earliest -> latest from top -> bottom.
2. Replace "pick" with "drop" for all of the commits that were squashed and accepted with the previous pull request.
3. First, press "i" to start inserting text
4. 


## Resetting commit tree after pull request is squashed and accepted

Problem: My pull request was just accepted and squashed in GitHub. I would like to force my local branch to accept that squashing.

`git fetch --all`

`git log upstream/master --`

Use this log to inspect that your recently accepted pull request is in that tree. The "--" afterwards ensures that it's looking at the remote, not just the remote tracking branch (although the fetch should make sure that is also up to date).

Type "q" to exit the log.

`git reset --hard upstream/master --`

`git push -f origin master`