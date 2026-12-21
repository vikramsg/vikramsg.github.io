---
name: branch
description: Commit, push, and publish with /branch merge, or just commit and push with /branch commit.
disable-model-invocation: true
---

# Blog workflow

Invocation arguments: `$ARGUMENTS`

The first argument must be `commit` or `merge`. If it is missing or unknown, reply with `Usage: /branch {commit|merge} [notes]` and do not run any commands. Treat any remaining text as notes for the selected action. Both actions require a checked-out branch other than `main`.

## Commit and push (both actions)

1. Review the working tree and the changes already on the branch. Commit the work the user intends to include, including drafts that are part of that work. Leave unrelated changes untouched, even if they’re staged. Preserve the post’s draft status unless the user asks to change it. Do not make an empty commit.
2. Review what will be pushed and leave out work the user wants excluded. Push the current branch to `origin`, setting its upstream if needed. After rebasing any branch other than `main`, use `git push --force-with-lease` when the rebase makes a normal push non-fast-forward. No additional confirmation is required. Never force-push `main` or use plain `--force`.
3. If the action is `commit`, report the result and stop. Do not open or merge a pull request, deploy, or switch branches. If the action is `merge`, continue directly; the user does not need to invoke `/branch commit` first.

## Merge and deploy (`/branch merge` only)

1. Record the current branch name and commit, and verify that the commit matches the branch on `origin`. If there are no changes to merge into `main`, report that and stop. Unrelated local changes that were left out of the commit do not block the PR.
2. Merge the pushed branch into `main`. Use its pull request targeting `main` if one exists, or open one if needed. Make sure the pull request is still at the verified commit before merging. Do not bypass required checks.
3. Fetch `origin` and fast-forward local `main` to `origin/main` without discarding local commits or changes. Refresh `main` before waiting on deployment so it stays current even if the deploy fails.
4. Monitor the `Deploy Hugo site to Pages` workflow for the commit that landed on `main`, not a run from the snack branch or an older deployment. Use `gh run list --workflow hugo.yml --branch main --commit <merge-sha>` to find the run, then `gh run watch <run-id> --exit-status`.
   - If the PR adds or edits a post or snack with nonblank `tweet` front matter, after a successful deployment read the `Show Post on X links` step with `gh run view <run-id> --log`. Match the entries to the posts or snacks in the PR by their published URLs. Include each prefilled **Post on X** link in your reply so the user can open it and post manually. If the run didn't provide a link for an opted-in post or snack, say so.
5. Only after a successful deploy, switch this worktree to a new branch from `origin/main`. Use the next unused `b<number>` name (for example, `b6` after `b5`), checking both local and remote branches. Use a normal, non-forced switch so unrelated local changes are preserved. If Git refuses the switch because of local changes, report that and leave them untouched.
6. After the switch succeeds, delete only the old local branch. Confirm it still points to the exact head of the merged PR, the PR's merge commit is on `origin/main`, and the old branch isn't checked out in another worktree. Try `git branch -d -- <old-branch>` first. A squash merge can leave the PR head outside `main`'s history; if Git refuses for that reason alone, use `git branch -D -- <old-branch>` only with those same checks still satisfied. If any check fails, leave the branch in place and report why. Do not delete the remote branch or any other local branch.

If any step fails or is blocked, report what happened and stop. Do not switch to a new branch after a failed or unverified deployment.
