How to


Start developing in a new branch

```
git checkout master 
git pull 
git checkout -b [name_of_your_new_branch] 
git push origin [name_of_your_new_branch]

# After finish developing the branch 
# push it to remote upstream and do pull request 
# After branch is merged, delete local branch with the following 
git checkout master 
git branch -d [name_of_your_new_branch]
```


Checkout a remote branch

```
git checkout -b [local branch name] <name of remote>/[remote branch name]`
```
or 
```
git checkout -t <name of remote>/test
```


Revert change of unstaged file

```
git checkout -- path/to/file/to/revert
```


Remove a commit

```
git reset <mode> HEAD~1
```

For which mode to use, see
https://stackoverflow.com/questions/3528245/whats-the-difference-between-git-reset-mixed-soft-and-hard



Commit dry run

```
git commit --dry-run -a
```


Merge change of a single file

Merge file F from branch B to branch A
```
git checkout A 
git checkout --patch B f
```

If F doesn't exit in A, omit the `--patch` option


Rename

- Rename folder
```
git mv <old_folder_name> <new_folder_name>
```
- Rename branch
```
git branch -m <old_name> <new_name> // change local branch name 
git push origin -u <new_name> // push local branch with new name 
git push origin :<old_name> // delete old remote branch
```
