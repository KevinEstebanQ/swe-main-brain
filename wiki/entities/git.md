---
title: Git
type: entity
tags: [git, version-control, devops]
sources: [git-notes]
created: 2026-04-14
updated: 2026-04-14
---

# Git

Distributed version control system (DVCS). Free and open-source (GNU GPL). See [[topics/sdlc]].

---

## Core Concepts

- **Repo** — project folder with `.git/` history
- **Fork** — copy of a repo under your account
- **Branch** — independent line of development
- **Commit** — snapshot of the current project state
- **Merge** — combine changes from one branch into another
- **Pull Request** — request for review/approval before merge
- **SSH** — secure protocol for remote auth

---

## Key Commands

```bash
# History & Status
git log                          # commit history
git diff                         # working dir vs last commit
git diff HEAD~1 HEAD             # last vs second-to-last commit
git diff branch-1 branch-2       # compare branches

# Staging & Committing
git add .                        # stage all in current dir
git add -A                       # stage all changes in working tree
git commit -m "message"

# Branching
git branch feature-x             # create branch
git checkout feature-x           # switch to branch
git switch feature-x             # modern alternative to checkout
git branch -d feature-x          # delete branch
git merge feature-x              # merge into current branch (run from target)

# Remote
git remote -v                    # list remotes
git remote add origin URL
git remote rename origin new-name
git push origin branch-name
git pull origin branch-name      # fetch + merge

# Undo
git reset --hard HEAD            # discard all uncommitted changes
git revert HEAD                  # new commit that undoes HEAD
git restore filename             # discard changes in working dir
git restore --staged filename    # unstage (keep changes)
git restore --source COMMIT file # restore file from specific commit

# Patches & Collaboration
git format-patch HEAD~3          # create patch files for last 3 commits
git am patch.patch               # apply a patch file
git request-pull origin/main myfork  # generate pull request summary email
git rerere                       # reuse recorded resolution of merge conflicts
```

---

## Config

```bash
git config --global user.email "your@email.com"
git config --global user.name "Your Name"
```

---

> [!gap] No notes on: `git rebase`, `git stash`, `git cherry-pick`, `git bisect`, or `.gitignore`. Also no notes on GitHub-specific workflows (Actions, branch protection rules).
