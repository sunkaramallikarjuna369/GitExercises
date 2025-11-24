# Remote Repositories - Working with Remote Git Servers

## Overview
This module covers working with remote repositories, including GitHub, GitLab, Bitbucket, and self-hosted Git servers. Learn to push, pull, fetch, and collaborate effectively.

## Learning Objectives
- Understand remote repository concepts
- Add and manage remote repositories
- Push and pull changes
- Fetch and track remote branches
- Work with multiple remotes
- Handle remote repository operations

## Prerequisites
- Completed Modules 01-08
- Understanding of branching and merging
- Git configured with credentials

## Understanding Remotes

### What is a Remote Repository?

A remote repository is a version of your project hosted on a server (GitHub, GitLab, etc.) that enables collaboration.

### Exercise 1: Viewing Remotes

```bash
# Clone a repository (creates 'origin' remote)
git clone https://github.com/user/repo.git
cd repo

# View remotes
git remote

# View remotes with URLs
git remote -v

# Show detailed remote information
git remote show origin

# List all remote branches
git branch -r

# List all branches (local and remote)
git branch -a
```

### Exercise 2: Adding Remotes

```bash
# Initialize local repository
mkdir my-project
cd my-project
git init

# Create initial commit
echo "# My Project" > README.md
git add README.md
git commit -m "Initial commit"

# Add remote repository
git remote add origin https://github.com/user/my-project.git

# Verify remote
git remote -v

# Add additional remote
git remote add upstream https://github.com/original/project.git

# View all remotes
git remote -v
```

### Exercise 3: Renaming and Removing Remotes

```bash
# Rename remote
git remote rename origin github

# Verify
git remote -v

# Rename back
git remote rename github origin

# Remove remote
git remote remove upstream

# Or use rm
git remote rm upstream

# Verify
git remote -v
```

## Pushing to Remotes

### Exercise 4: Basic Push Operations

```bash
# Push to remote (first time)
git push -u origin main

# -u sets upstream tracking
# Now you can just use:
git push

# Push specific branch
git push origin feature-branch

# Push all branches
git push --all origin

# Push tags
git push --tags origin

# Push branch and tags
git push --follow-tags origin
```

### Exercise 5: Push with Upstream Tracking

```bash
# Create new branch
git checkout -b feature/new-feature

# Make changes
echo "New feature" > feature.js
git add feature.js
git commit -m "Add new feature"

# Push and set upstream
git push -u origin feature/new-feature

# Now push without arguments
echo "Update" >> feature.js
git add feature.js
git commit -m "Update feature"
git push  # Automatically pushes to origin/feature/new-feature

# View tracking information
git branch -vv
```

### Exercise 6: Force Push (Use with Caution)

```bash
# Create commits
echo "Commit 1" > file.txt
git add file.txt
git commit -m "Commit 1"
git push -u origin main

# Amend commit (changes history)
echo "Commit 1 - amended" > file.txt
git add file.txt
git commit --amend -m "Commit 1 (amended)"

# Normal push fails (history diverged)
git push

# Force push (dangerous on shared branches!)
git push --force origin main

# Safer: force with lease (fails if remote changed)
git push --force-with-lease origin main
```

### Exercise 7: Deleting Remote Branches

```bash
# Create and push branch
git checkout -b temp-branch
echo "Temp" > temp.txt
git add temp.txt
git commit -m "Temp commit"
git push -u origin temp-branch

# Delete local branch
git checkout main
git branch -d temp-branch

# Delete remote branch
git push origin --delete temp-branch

# Alternative syntax
git push origin :temp-branch

# Verify deletion
git branch -r
```

## Fetching from Remotes

### Exercise 8: Fetch vs Pull

```bash
# Fetch downloads changes but doesn't merge
git fetch origin

# View fetched branches
git branch -r

# View changes without merging
git log origin/main

# Compare with local
git diff main origin/main

# Pull = fetch + merge
git pull origin main

# Pull with rebase
git pull --rebase origin main
```

### Exercise 9: Fetching Specific Branches

```bash
# Fetch all branches
git fetch origin

# Fetch specific branch
git fetch origin feature-branch

# Fetch all remotes
git fetch --all

# Fetch and prune deleted branches
git fetch --prune origin

# Or
git fetch -p origin

# View what was fetched
git log HEAD..origin/main
```

### Exercise 10: Tracking Remote Branches

```bash
# List remote branches
git branch -r

# Create local branch tracking remote
git checkout -b feature origin/feature

# Or with Git 2.23+
git switch feature  # Automatically creates and tracks

# Set upstream for existing branch
git branch --set-upstream-to=origin/main main

# View tracking information
git branch -vv

# Unset upstream
git branch --unset-upstream
```

## Pulling from Remotes

### Exercise 11: Basic Pull Operations

```bash
# Pull from current branch's upstream
git pull

# Pull from specific remote and branch
git pull origin main

# Pull with rebase instead of merge
git pull --rebase origin main

# Pull all branches
git pull --all

# Configure default pull behavior
git config --global pull.rebase false  # Merge (default)
git config --global pull.rebase true   # Rebase
git config --global pull.ff only       # Fast-forward only
```

### Exercise 12: Handling Pull Conflicts

```bash
# Make local changes
echo "Local change" > file.txt
git add file.txt
git commit -m "Local change"

# Simulate remote changes (in another clone)
# Remote has: "Remote change"

# Pull (conflict occurs)
git pull origin main

# Resolve conflict
echo "Merged change" > file.txt
git add file.txt
git commit -m "Merge remote changes"

# Or abort
git merge --abort
```

### Exercise 13: Pull with Autostash

```bash
# Make uncommitted changes
echo "Work in progress" > wip.txt

# Pull with autostash (stashes, pulls, then applies stash)
git pull --autostash origin main

# Configure as default
git config --global pull.rebase true
git config --global rebase.autoStash true
```

## Working with Multiple Remotes

### Exercise 14: Fork Workflow

```bash
# Fork a repository on GitHub (via web interface)

# Clone your fork
git clone https://github.com/your-username/forked-repo.git
cd forked-repo

# Add upstream remote
git remote add upstream https://github.com/original/repo.git

# Verify remotes
git remote -v
# origin    https://github.com/your-username/forked-repo.git
# upstream  https://github.com/original/repo.git

# Fetch from upstream
git fetch upstream

# Merge upstream changes
git checkout main
git merge upstream/main

# Push to your fork
git push origin main

# Create feature branch
git checkout -b feature/my-feature

# Push feature to your fork
git push -u origin feature/my-feature

# Create pull request (via web interface)
```

### Exercise 15: Multiple Remote Workflow

```bash
# Add multiple remotes
git remote add github https://github.com/user/repo.git
git remote add gitlab https://gitlab.com/user/repo.git
git remote add bitbucket https://bitbucket.org/user/repo.git

# View all remotes
git remote -v

# Fetch from all
git fetch --all

# Push to specific remote
git push github main
git push gitlab main
git push bitbucket main

# Push to all remotes
git remote | xargs -L1 git push --all
```

### Exercise 16: Mirror Repository

```bash
# Clone as mirror
git clone --mirror https://github.com/original/repo.git repo-mirror.git
cd repo-mirror.git

# Add new remote
git remote add new-origin https://gitlab.com/user/repo.git

# Push mirror to new remote
git push --mirror new-origin

# Update mirror
git fetch -p origin
git push --mirror new-origin
```

## Remote Branch Management

### Exercise 17: Remote Branch Operations

```bash
# List remote branches
git branch -r

# List all branches with tracking info
git branch -vv

# Show branches merged into remote main
git branch -r --merged origin/main

# Show branches not merged
git branch -r --no-merged origin/main

# Delete remote tracking branch locally
git branch -rd origin/old-branch

# Prune stale remote branches
git remote prune origin

# Or during fetch
git fetch --prune origin
```

### Exercise 18: Pushing New Branches

```bash
# Create local branch
git checkout -b feature/new-feature

# Make changes
echo "New feature" > feature.js
git add feature.js
git commit -m "Add feature"

# Push to remote (creates remote branch)
git push -u origin feature/new-feature

# Verify
git branch -vv

# Push to remote with different name
git push -u origin feature/new-feature:different-name

# Verify
git branch -r
```

### Exercise 19: Syncing with Remote

```bash
# Fetch latest changes
git fetch origin

# View what changed
git log HEAD..origin/main --oneline

# Merge changes
git merge origin/main

# Or rebase
git rebase origin/main

# Or pull (fetch + merge/rebase)
git pull origin main

# Update all tracking branches
git fetch --all
git pull --all
```

## Remote Repository Protocols

### Exercise 20: HTTPS vs SSH

```bash
# HTTPS (requires username/password or token)
git clone https://github.com/user/repo.git

# SSH (requires SSH key setup)
git clone git@github.com:user/repo.git

# Change remote URL from HTTPS to SSH
git remote set-url origin git@github.com:user/repo.git

# Change from SSH to HTTPS
git remote set-url origin https://github.com/user/repo.git

# View current URL
git remote get-url origin

# Add multiple URLs for same remote
git remote set-url --add origin https://gitlab.com/user/repo.git
git remote -v
```

## Advanced Remote Operations

### Exercise 21: Shallow Clone and Deepen

```bash
# Shallow clone (only recent history)
git clone --depth 1 https://github.com/user/repo.git
cd repo

# Check if shallow
git rev-parse --is-shallow-repository

# Deepen history
git fetch --deepen=10  # Fetch 10 more commits

# Unshallow (fetch full history)
git fetch --unshallow

# Verify
git rev-parse --is-shallow-repository
```

### Exercise 22: Partial Clone

```bash
# Clone without blobs (files fetched on demand)
git clone --filter=blob:none https://github.com/user/repo.git

# Clone without large blobs
git clone --filter=blob:limit=1m https://github.com/user/repo.git

# Fetch missing objects
git fetch --filter=blob:none

# Check object availability
git rev-list --objects --all --missing=print
```

### Exercise 23: Remote Refs and Refspecs

```bash
# View refspec
git config --get remote.origin.fetch

# Default refspec:
# +refs/heads/*:refs/remotes/origin/*

# Custom refspec (fetch only main)
git config remote.origin.fetch "+refs/heads/main:refs/remotes/origin/main"

# Add additional refspec
git config --add remote.origin.fetch "+refs/heads/develop:refs/remotes/origin/develop"

# Fetch with custom refspec
git fetch origin +refs/heads/feature:refs/remotes/origin/feature

# Push with custom refspec
git push origin main:refs/heads/production
```

### Exercise 24: Remote Tags

```bash
# Fetch tags
git fetch --tags origin

# Push tags
git push --tags origin

# Push specific tag
git tag v1.0.0
git push origin v1.0.0

# Delete remote tag
git push origin --delete v1.0.0

# Or
git push origin :refs/tags/v1.0.0

# Fetch and update tags
git fetch --tags --force origin
```

## Collaboration Workflows

### Exercise 25: Feature Branch Workflow

```bash
# Update main
git checkout main
git pull origin main

# Create feature branch
git checkout -b feature/user-login

# Work on feature
echo "Login feature" > login.js
git add login.js
git commit -m "feat: Add login feature"

# Push feature branch
git push -u origin feature/user-login

# Create pull request (via web interface)

# After review, merge via web or:
git checkout main
git pull origin main
git merge feature/user-login
git push origin main

# Delete feature branch
git branch -d feature/user-login
git push origin --delete feature/user-login
```

### Exercise 26: Keeping Fork Updated

```bash
# In your fork
git remote add upstream https://github.com/original/repo.git

# Fetch upstream
git fetch upstream

# Update main
git checkout main
git merge upstream/main

# Push to your fork
git push origin main

# Update feature branch with upstream changes
git checkout feature-branch
git rebase upstream/main
git push -f origin feature-branch
```

### Exercise 27: Collaborative Development

```bash
# Developer 1: Push changes
git checkout main
git pull origin main
git checkout -b feature/feature-a
echo "Feature A" > featureA.js
git add featureA.js
git commit -m "Add feature A"
git push -u origin feature/feature-a

# Developer 2: Work on different feature
git checkout main
git pull origin main
git checkout -b feature/feature-b
echo "Feature B" > featureB.js
git add featureB.js
git commit -m "Add feature B"
git push -u origin feature/feature-b

# Developer 1: Merge feature A
git checkout main
git pull origin main
git merge feature/feature-a
git push origin main

# Developer 2: Update and merge feature B
git checkout main
git pull origin main  # Gets feature A
git checkout feature/feature-b
git rebase main  # Rebase onto updated main
git checkout main
git merge feature/feature-b
git push origin main
```

## Troubleshooting Remote Operations

### Common Issues and Solutions

```bash
# Issue: Push rejected (non-fast-forward)
# Solution: Pull first, then push
git pull --rebase origin main
git push origin main

# Issue: Authentication failed
# Solution: Check credentials
git config --global credential.helper manager
git push origin main  # Will prompt for credentials

# Issue: Remote branch deleted but still showing
# Solution: Prune remote branches
git fetch --prune origin
git remote prune origin

# Issue: Wrong remote URL
# Solution: Update remote URL
git remote set-url origin <correct-url>

# Issue: Large push failing
# Solution: Increase buffer size
git config --global http.postBuffer 524288000

# Issue: SSL certificate problem
# Solution: Update certificates or configure
git config --global http.sslVerify true
git config --global http.sslCAInfo /path/to/cert.pem
```

## Best Practices

### Remote Repository Best Practices

1. **Always pull before push**: Avoid conflicts
2. **Use SSH for private repos**: More secure
3. **Set upstream tracking**: Simplifies push/pull
4. **Prune regularly**: Remove stale branches
5. **Use meaningful branch names**: Clear purpose
6. **Don't force push shared branches**: Causes problems
7. **Keep fork updated**: Sync with upstream regularly
8. **Use pull requests**: Enable code review

### Push/Pull Best Practices

1. **Pull with rebase for feature branches**: Cleaner history
2. **Pull with merge for main branch**: Preserve context
3. **Always review before pushing**: Check what you're pushing
4. **Use --force-with-lease**: Safer than --force
5. **Fetch regularly**: Stay updated
6. **Configure autostash**: Avoid stash/unstash manually

## Validation Checklist

Before proceeding to the next module, ensure you can:

- ✓ Add and manage remote repositories
- ✓ Push changes to remote
- ✓ Pull changes from remote
- ✓ Fetch without merging
- ✓ Track remote branches
- ✓ Work with multiple remotes
- ✓ Handle push/pull conflicts
- ✓ Delete remote branches
- ✓ Use fork workflow
- ✓ Sync with upstream
- ✓ Troubleshoot remote issues

## Quick Reference

```bash
# Remotes
git remote -v                   # List remotes
git remote add <name> <url>     # Add remote
git remote remove <name>        # Remove remote
git remote rename <old> <new>   # Rename remote

# Push
git push <remote> <branch>      # Push branch
git push -u <remote> <branch>   # Push and set upstream
git push --all                  # Push all branches
git push --tags                 # Push tags
git push --force-with-lease     # Safe force push

# Fetch
git fetch <remote>              # Fetch from remote
git fetch --all                 # Fetch all remotes
git fetch --prune               # Prune deleted branches

# Pull
git pull <remote> <branch>      # Pull and merge
git pull --rebase               # Pull and rebase
git pull --autostash            # Stash, pull, unstash

# Branches
git branch -r                   # List remote branches
git branch -vv                  # Show tracking info
git push origin --delete <branch>  # Delete remote branch
```

## Next Steps

Once you've completed all exercises in this module, proceed to:
- **10-collaboration-workflows**: Advanced team collaboration patterns

## Resources

- Git Remote Documentation: https://git-scm.com/docs/git-remote
- GitHub Guides: https://guides.github.com/
- GitLab Documentation: https://docs.gitlab.com/

---

**Completion Time**: 3-4 hours  
**Difficulty Level**: Intermediate  
**Prerequisites**: Modules 01-08 completed
