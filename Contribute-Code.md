### We use reabase based workflow: 
quick introduction: http://emmajane.github.io/rebasing-workflow/#/0/43
how to rebase: https://help.github.com/articles/using-git-rebase/

####generalcommit process
1. create branch
2. work on branch
3. get your branch up to date: `git rebase master`
4. squash commits: 
`git rebase -i HEAD~5`
squash and add `PR-URL` and (sometimes) `Fixes` to the remaining commits.
`PR-URL` and `Fixes` should be full links to relevant GitHub PR and Issues accordingly.
5. create pull request
6. update code according to review
7. add `Reviewed-By: <reviewer-name>` to the commits 
8. push new code and add code: `git push -f origin <mybranch>`
9. Land the commit on master -- someone else should describe this process better

####commit requirements:
* The Travis CI checks should pass.
* ...

####merging

1. create new branch
2a. rebase commits from relevant fork to branch using: `git rebase -i fork-branch`
2b. cherry pick relevant commits: `git cherrypick commit`



