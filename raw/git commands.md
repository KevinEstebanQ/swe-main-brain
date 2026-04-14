[[Git and Github]]
1. [git log]: review previous history of commits
2. [git add]:  "." <-all files in cur directory.  "-A" <- all changes in the entire working tree
3. [git Branch]: 
	1. [git branch + name]: creates a new branch from repo
	2. [git branch -d name]: delete the named branch
4. [git checkout + name]:switches to the named branch
5. [git merge + (branch-name)]: done in main or parent branch to merge branches into 1

6. [git reset]: resets changes in cwd, if used with "- - hard HEAD" resets to the last commit
7. [git pull (remote-name) (branch-name)]: fetches changes from remote repo and merges to local "''branch''"
8. [git push (remote-name) (branch-name)]: uploads local branched repo to remote repo.

9. [git diff]: shows the difference between the working directory and the last commit)
	1. [git diff HEAD~1 HEAD] (shows the difference between the last and second-last commits)
	2. [git diff  branch-1 branch-2] (compares the specified branches)
10. [git revert HEAD]: creates a new commit that undoes the changes made 
11. [git config]:
	1. [-global user.email Your GitHub Email]
	2. [–global user.name Your GitHub Username]

12. [git remote]: lists the names of all remote repos associated
	1. [-v]:lists all remote repos local is connected to
	2. [add remote-name URL]: git remote add origin URL adds remote repo named origin with the specified URL
	3. [rename (remote-name) (new-name)]: renames the remote to new-name
	4. [rm  (remote-name)]: 
13. [git format-patch HEAD] : formats the patch for head, if used HEAD~3 creates 3 logs for the last 3 commits
14. 3. [git request-pull]  It generates a summary of pending changes for an email request. It helps communicate the changes made in a branch or fork to the upstream repository maintainer.  git request-pull (origin/main) (myfork or branch_name)
15. [git am .patch-File] : install  a patch file to the repo
16. [git rerere]: git rerere It reuses recorded resolution of previously resolved merge conflicts
17. [git switch (branch-name)]:  It allows you to move between branches or even create and switch to a new branch in a simple way.
18. [git restore] :It discards or resets changes in files by restoring them either from the staging area or from a specific commit.
	1. [git restore file-name]
    2.  [git restore –staged file-name]: To unstage a file (remove from staging area):
    3. [git restore –source (commit) (file-name)]: To restore from a specific commit: