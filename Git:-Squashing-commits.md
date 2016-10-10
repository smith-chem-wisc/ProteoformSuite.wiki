### Problem
I made a bunch of commits for a single feature. I would like to squash them into a single commit before I make a pull request, so as to make the intent of the pull request clearer.

### Commands
If you are using Cygwin, please fix VIM with the commands in the "Fix VIM in Cygwin" page of this wiki.

`git fetch --all`  
`git checkout master`  
`git branch upstream_following upstream/master`  
`git rebase -i upstream_following`

This will open a VIM environment with the list of commits that differ from the upstream_following branch. The goal here to solve the problem is to "drop" the commits that have been squashed, and leave "pick" for the ones that you would like to make into a new pull request.

1. Press "i" to start inserting text  
2. The commits are listed earliest to latest. Delete "pick" from the first line, and replace with "drop." Repeat for all of the commits that were squashed. Leave the ones you want to add to upstream.  
3. Press escape to exit INSERT mode  
4. ":wq" and ENTER to save this file

The rebase will now do its work.