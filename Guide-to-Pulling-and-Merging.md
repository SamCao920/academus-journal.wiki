Before you make any changes, make sure you have the latest version of the repository. To do so, run `git pull --ff-only`. This command will sync the new changes from the remote branch to the local branch. Note that the command will run successfully only if 

1. you have made no new changes but `origin/main` has
2. you have made no new changes and `origin/main` has made no new changes as well.

However, if `git pull --ff-only` fails, you have to resolve a merge conflict.

## Resolving Issues While Pulling

If you haven't made any changes you wish to push into the remote branch, just download the remote with `git reset --hard @{u}`. Here, `@{u}` reference the "upstream" branch. I.e. if you're working on local branch `main`, `@{u}` references `origin/main`.

If you do want to save your changes, run `git pull --rebase`, which basically downloads the latest version of the remote branch and attempts to apply your changes on top of it. If this also errors, work out the merge conflicts (VSCode should direct you to how to work out the conflicts).

## Making changes

When you want to merge into the main branch, run `git rebase origin/main`. Again, you will need to work out the merge conflicts if there are any (VSCode should direct you).
