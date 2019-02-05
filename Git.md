### New Repository
`mkdir reponame && cd reponame && git init`

### cloning a repo
`git clone /repo/dir` OR remote `git clone username@host:/repo/dir`

### editing and updating a repo
1. edit or create files in your working dir
2. add them to your index via
```git add <filename>` or `git add *```

3. to commit the edits(adding them to your head) use
  `git commit -m "Commit message"`

### pushing your head to a remote repo
- `git push origin master` #replace master for the branch you want to push
- if your repo is not cloned and you want to add it to a remote server use:
 `git remote add origin <server>` #now you can push it

### branching
- create a new branch and switch to it with
 `git checkout -b <branchname>`
- switch branches via[note: the default branch is 'master']
 `git checkout <branchname>`
- to delete a branch use
 `git branch -d <branchname>'
- to push the branch to your remote repo use
 `git push origin <branchname>