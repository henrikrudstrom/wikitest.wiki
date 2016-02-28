Key points:
 1. The commits should have `PR-URL`, `Reviewed-By`, and (sometimes) `Fixes` fields.
 2. `PR-URL` and `Fixes` should be full links to relevant GitHub PR and Issues accordingly.
 3. Fast-forward is preferred instead of merges to reduce commit noise. **Edit:** I'm not sure about this, especially for the PRs with many commits, and perhaps we should discuss this =).
 4. This is lower priority, but if possible — we should get nice badges at the PRs to make it clear that those were merged.
 5. The Travis CI checks should pass.
 6. AUTHORS should contain a full list of all contributors.

How to achieve this:
 1. Rebase the commits that you are merging against current master.
 2. Add header fields (`PR-URL`, `Reviewed-By`, `Fixes`) to them.

 This and step 1 could be done together, using `git rebase -i master` and marking all commits with an `e` to amend them.
 3. If possibble — force-push to the branch that is being merged, this way the PR will be marked as `Merged` afterwards.
 4. Wait around two minutes for Travis CI tests to complete and make sure that those are green.

 _Note to self:_ I was not waiting for them at this point, and this is why we got red Travis statuses on the closed pull requests, because the merge itself failed.
 5. Land the commits on `master` and push.