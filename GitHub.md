## Github command
### Delete git branch
- Delete Local Branch
```JSX
git branch -d <branch_name> //The -d option is an alias for --delete, which only deletes the branch if it has already been fully merged in its upstream branch.
git branch -D <branch_name> //The -D option is an alias for --delete --force, which deletes the branch "irrespective of its merged status." [Source: man git-branch]
```
- Delete Remote Branch
```JSX
$ git push <remote_name> --delete <branch_name>
```