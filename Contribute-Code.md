### We use rebase based workflow: 
Quick presentation: http://emmajane.github.io/rebasing-workflow/#/0/43

How to rebase: https://help.github.com/articles/using-git-rebase/

####generalcommit process
1. Create branch
2. Work on branch
3. Get your branch up to date: `git rebase master`
4. Squash commits: 
`git rebase -i HEAD~5`
squash and add `PR-URL` and (sometimes) `Fixes` to the remaining commits.
`PR-URL` and `Fixes` should be full links to relevant GitHub PR and Issues accordingly.
5. Create pull request
6. Update code according to review
7. Add `Reviewed-By: <reviewer-name>` to the commits 
8. Push new code and add code: `git push -f origin <mybranch>`
9. Land the commit on master -- someone else should describe this process better

####commit requirements:
* The Travis CI checks should pass.
* ...

####merging

1. Create new branch
2a. Rebase commits from relevant fork to branch using: `git rebase -i fork-branch` (delete unwanted commits)
2b. Cherry pick individual commits: `git cherrypick commit`
3. create pull request as before



