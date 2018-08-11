# Sync a github forked repository from original repository

assume that :

- Original Repository name : `org_project`
- Forked Repository name : `frk_project`

Process :

1. Clone forked repository `frk_project`
2. Go to local repository (clone of `frk_project`)
3. Add url of `org_project` to remote of local repository
4. Fetch `org_project` repository
5. Merge `org_project` to local repository
6. Push to `frk_project`

Command :

1. `git clone https://github.com/myname/frk_project.git`
2. `cd frk_project`
3. `git remote add upstream https://github.com/yourname/org_project.git`
4. `git remote -v`
5. `git fetch upstream`
6. `git merge upstream/master`
7. `git push origin master`
