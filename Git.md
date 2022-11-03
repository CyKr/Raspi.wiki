### New Repository
`mkdir reponame && cd reponame && git init`

### cloning a repo
`git clone /repo/dir` OR remote `git clone username@host:/repo/dir`

### editing and updating a repo
1. edit or create files in your working dir
2. add them to your index/staging-area via\
  `git add <filename>` or `git add *`\
  unstage and keep files:`git restore --staged filename`\
  unstage and delete files:`git reset HEAD filename`
3. list uncommited changes\
 `git status`
4. to commit the edits(adding them to your head) use\
  `git commit -m "Commit message"` or `-eF msg.txt` (-e to edit the file)
5. add forgotten changes to your last commit. results in 1 commit\
 `git commit -m "first commit"`\
 `git add forgotten_file`\
 `git commit --amend`
6. Commit history\
  `git log`
7. remove local edits to a file. **!irreversible**\
 `git checkout -- <file>`

### pushing your head to a remote repo
- `git push origin master #replace master for the branch you want to push`
- if your repo is not cloned and you want to add it to a remote server use:\
 `git remote add origin <server>` now you can push it

### branching
- create a new branch and switch to it with\
 `git checkout -b <branchname>`
- list branches with: `git branch`
- pull a remote branch to your local branch: `git pull origin remotebranch[:localbranch]` you can omit localbranch if the branch names match 
- switch branches via\
 `git checkout <branchname>`
- to delete a branch use\
 `git branch -d <branchname>`
- to push the branch to your remote repo use\
 `git push origin <branchname>`

### update and merge
- update and merge your local repo with the newest commits made to the remote repo\
 `git pull`
- to merge another branch to your active branch use\
 `git merge <branchname>`
- preview changes resulting from merging use:\
 `git diff <source_branch> <target_branch>`

### rebase
- **!NOTE!**: Only rebase commits that weren't pushed to a remote repository
- rebases your branch under master. removes fork in commit history.
 `git checkout branchName; git rebase master; git checkout master; git merge branchName(; git branch -d branchName)`

### patch
- make changes to file locally (dont stage them), then run: `git diff [optional file] > 0001-hotfix.patch`
- to undo the changes made after creating the patchfile, run: `git clean -xf[d]`
> #-n Probelauf, -x remove ignored files, -f untracked files, -d include untracked dirs

### show older versions
- `git show REVISION:/path/to/file`
- `git show HEAD~4:file` #shows difference between HEAD and the previous 4 commits.

### tags
- `git tag v0.00.00 [-a -m "release tag for xxx"]` (-a adds a description to the tag)
- Tags are created locally. To push them to the remote repo run:\
  `git push origin <tag>` (--tags instead of <tag> pushes all your tags)
- `git tag` to list all tags

