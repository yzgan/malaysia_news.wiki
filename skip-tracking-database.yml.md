Each local machine has local database setup for e.g. `database.yml` in rails.

Conventially we need to exclude and checkout changes in `database.yml` in commits before pushing to branches. 

To skip tracking local tracked file for e.g. `database.yml`, 
```sh
git update-index --skip-worktree config/database.yml
```
To view files with skipped flagged,
```sh
git ls-files -v
```
Any files skipped will have character `S` marked in the result.

To undo skipped worktree
```sh
git update-index --no-skip-worktree config/database.yml