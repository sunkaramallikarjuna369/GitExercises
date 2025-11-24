# Troubleshooting - Common Git Issues and Solutions

## Overview
This module covers common Git problems, error messages, and troubleshooting techniques to help you diagnose and resolve issues quickly in enterprise environments.

## Learning Objectives
- Diagnose common Git issues
- Resolve merge conflicts effectively
- Fix repository corruption
- Recover from mistakes
- Debug performance issues
- Prevent common problems

## Prerequisites
- Completed Modules 01-27
- Understanding of Git internals
- Experience with Git workflows
- Familiarity with command line

## Common Issues and Solutions

### Exercise 1: Merge Conflicts

```bash
# Issue: Merge conflict
git merge feature-branch
# CONFLICT (content): Merge conflict in file.txt

# Solution 1: Manual resolution
git status  # See conflicted files
cat file.txt  # View conflict markers

# Edit file to resolve
# Remove conflict markers (<<<<<<, ======, >>>>>>)
# Keep desired changes

git add file.txt
git commit -m "Resolve merge conflict"

# Solution 2: Use merge tool
git mergetool

# Solution 3: Choose one side
git checkout --ours file.txt    # Keep our version
git checkout --theirs file.txt  # Keep their version
git add file.txt
git commit

# Solution 4: Abort merge
git merge --abort
```

### Exercise 2: Detached HEAD State

```bash
# Issue: Detached HEAD
git checkout abc1234
# You are in 'detached HEAD' state

# Solution 1: Create branch
git checkout -b new-branch

# Solution 2: Return to branch
git checkout main

# Solution 3: Save work from detached HEAD
git branch temp-branch  # Create branch at current position
git checkout main
git merge temp-branch

# Prevention: Always work on branches
git checkout -b feature-branch
```

### Exercise 3: Accidentally Committed to Wrong Branch

```bash
# Issue: Committed to main instead of feature branch
git checkout main
echo "Change" > file.txt
git add file.txt
git commit -m "Oops, wrong branch"

# Solution 1: Move commit to new branch
git branch feature-branch  # Create branch at current commit
git reset --hard HEAD~1    # Remove commit from main
git checkout feature-branch

# Solution 2: Cherry-pick to correct branch
git checkout feature-branch
git cherry-pick main
git checkout main
git reset --hard HEAD~1

# Solution 3: If already pushed
git checkout main
git revert HEAD
git push origin main
git checkout feature-branch
git cherry-pick HEAD~1
```

### Exercise 4: Pushed Sensitive Data

```bash
# Issue: Committed and pushed secrets
echo "API_KEY=secret123" > .env
git add .env
git commit -m "Add config"
git push origin main

# Solution 1: Remove from history (DESTRUCTIVE)
# 1. Rotate the secret immediately!
# 2. Remove from history
git filter-repo --path .env --invert-paths

# 3. Force push (coordinate with team!)
git push origin --force --all

# Solution 2: Use BFG Repo-Cleaner
java -jar bfg.jar --delete-files .env
git reflog expire --expire=now --all
git gc --prune=now --aggressive
git push origin --force --all

# Prevention: Use pre-commit hooks
# See module 17-git-hooks
```

### Exercise 5: Large File Committed

```bash
# Issue: Accidentally committed large file
git add large-file.bin  # 500MB file
git commit -m "Add file"
git push origin main
# error: file too large

# Solution 1: Remove from last commit
git reset --soft HEAD~1
git reset HEAD large-file.bin
git commit -m "Add files (without large file)"

# Solution 2: Remove from history
git filter-repo --path large-file.bin --invert-paths
git push origin --force main

# Solution 3: Use Git LFS
git lfs install
git lfs track "*.bin"
git add .gitattributes
git add large-file.bin
git commit -m "Add large file with LFS"
git push origin main

# Prevention: Use .gitignore
echo "*.bin" >> .gitignore
```

## Repository Issues

### Exercise 6: Corrupted Repository

```bash
# Issue: Repository corruption
git status
# error: object file .git/objects/xx/xxxxx is empty
# fatal: loose object xxxxx is corrupt

# Solution 1: Verify and repair
git fsck --full

# Solution 2: Recover from reflog
git reflog
git reset --hard HEAD@{1}

# Solution 3: Re-clone
cd ..
git clone https://github.com/user/repo.git repo-new
cd repo-new

# Solution 4: Recover from backup
cp -r .git.backup .git

# Prevention: Regular backups
cp -r .git .git.backup
```

### Exercise 7: Cannot Push - Non-Fast-Forward

```bash
# Issue: Push rejected
git push origin main
# error: failed to push some refs
# hint: Updates were rejected because the tip of your current branch is behind

# Solution 1: Pull and merge
git pull origin main
# Resolve conflicts if any
git push origin main

# Solution 2: Pull with rebase
git pull --rebase origin main
git push origin main

# Solution 3: Force push (DANGEROUS)
# Only if you're sure!
git push --force origin main

# Solution 4: Force with lease (safer)
git push --force-with-lease origin main

# Prevention: Pull before push
git pull origin main
# Make changes
git push origin main
```

### Exercise 8: Diverged Branches

```bash
# Issue: Branches have diverged
git pull origin main
# Your branch and 'origin/main' have diverged

# Solution 1: Merge
git pull origin main
# Creates merge commit

# Solution 2: Rebase
git pull --rebase origin main
# Replays your commits on top

# Solution 3: Reset to remote
git fetch origin
git reset --hard origin/main
# Loses local commits!

# Solution 4: Create new branch
git branch backup-branch
git reset --hard origin/main
git cherry-pick backup-branch

# Prevention: Frequent pulls
git pull origin main  # Daily or before starting work
```

### Exercise 9: Untracked Files Blocking Checkout

```bash
# Issue: Cannot checkout due to untracked files
git checkout feature-branch
# error: The following untracked working tree files would be overwritten

# Solution 1: Stash untracked files
git stash --include-untracked
git checkout feature-branch
git stash pop

# Solution 2: Remove untracked files
git clean -fd  # Remove untracked files and directories
git checkout feature-branch

# Solution 3: Force checkout
git checkout -f feature-branch

# Prevention: Use .gitignore
echo "build/" >> .gitignore
echo "*.log" >> .gitignore
```

### Exercise 10: Lost Commits

```bash
# Issue: Commits seem lost after reset
git reset --hard HEAD~5
# 5 commits gone!

# Solution: Use reflog
git reflog
# Find lost commits
git reset --hard HEAD@{5}

# Or create branch from lost commit
git branch recovered abc1234

# Or cherry-pick specific commits
git cherry-pick abc1234 def5678

# Prevention: Create backup branch
git branch backup-before-reset
git reset --hard HEAD~5
# If needed: git reset --hard backup-before-reset
```

## Performance Issues

### Exercise 11: Slow Git Operations

```bash
# Issue: Git commands are slow

# Diagnosis
time git status
time git log
time git diff

# Solution 1: Garbage collection
git gc --aggressive --prune=now

# Solution 2: Repack repository
git repack -Ad

# Solution 3: Clean up reflog
git reflog expire --expire=30.days --all
git gc --prune=now

# Solution 4: Reduce repository size
git filter-repo --strip-blobs-bigger-than 10M

# Solution 5: Use shallow clone
git clone --depth 1 https://github.com/user/repo.git

# Solution 6: Use sparse checkout
git sparse-checkout init --cone
git sparse-checkout set src/

# Prevention: Regular maintenance
git gc --auto
```

### Exercise 12: Large Repository

```bash
# Issue: Repository is too large

# Diagnosis
du -sh .git
git count-objects -vH

# Solution 1: Find large files
git rev-list --objects --all | \
  git cat-file --batch-check='%(objecttype) %(objectname) %(objectsize) %(rest)' | \
  awk '/^blob/ {print substr($0,6)}' | sort -n -k2 | tail -20

# Solution 2: Remove large files from history
git filter-repo --strip-blobs-bigger-than 10M

# Solution 3: Use Git LFS
git lfs migrate import --include="*.zip,*.bin"

# Solution 4: Split repository
# Extract subdirectory to new repo
git filter-repo --path src/module-a/

# Prevention: Use .gitignore and Git LFS
echo "*.zip" >> .gitignore
git lfs track "*.bin"
```

### Exercise 13: Slow Network Operations

```bash
# Issue: Clone/fetch/push is slow

# Solution 1: Use shallow clone
git clone --depth 1 https://github.com/user/repo.git

# Solution 2: Use partial clone
git clone --filter=blob:none https://github.com/user/repo.git

# Solution 3: Increase buffer size
git config --global http.postBuffer 524288000

# Solution 4: Use SSH instead of HTTPS
git remote set-url origin git@github.com:user/repo.git

# Solution 5: Use compression
git config --global core.compression 9

# Solution 6: Use delta compression
git config --global pack.window 1
```

## Authentication Issues

### Exercise 14: Authentication Failed

```bash
# Issue: Authentication failed
git push origin main
# fatal: Authentication failed

# Solution 1: Update credentials
git config --global credential.helper cache
git push origin main
# Enter new credentials

# Solution 2: Use SSH
ssh-keygen -t ed25519 -C "your.email@example.com"
cat ~/.ssh/id_ed25519.pub
# Add to GitHub/GitLab
git remote set-url origin git@github.com:user/repo.git

# Solution 3: Use personal access token
# Generate token on GitHub/GitLab
git push origin main
# Username: your-username
# Password: ghp_token123...

# Solution 4: Clear cached credentials
git credential-cache exit
git credential-osxkeychain erase
# host=github.com
# protocol=https
# [Press Enter twice]
```

### Exercise 15: Permission Denied

```bash
# Issue: Permission denied (publickey)
git push origin main
# Permission denied (publickey)

# Solution 1: Check SSH key
ssh -T git@github.com

# Solution 2: Add SSH key to agent
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519

# Solution 3: Check SSH config
cat ~/.ssh/config
# Should have:
# Host github.com
#   HostName github.com
#   User git
#   IdentityFile ~/.ssh/id_ed25519

# Solution 4: Generate new SSH key
ssh-keygen -t ed25519 -C "your.email@example.com"
cat ~/.ssh/id_ed25519.pub
# Add to GitHub/GitLab

# Solution 5: Use HTTPS instead
git remote set-url origin https://github.com/user/repo.git
```

## Advanced Troubleshooting

### Exercise 16: Debugging Git Commands

```bash
# Enable verbose output
GIT_TRACE=1 git push origin main

# Debug specific subsystems
GIT_TRACE_PACKET=1 git push  # Network packets
GIT_TRACE_PERFORMANCE=1 git status  # Performance
GIT_CURL_VERBOSE=1 git push  # HTTP details

# Debug environment
git config --list --show-origin
git config --list --show-scope

# Check Git version
git --version

# Verify repository
git fsck --full
git fsck --connectivity-only
```

### Exercise 17: Fixing Broken References

```bash
# Issue: Broken references
git fsck
# error: refs/heads/feature: invalid sha1 pointer

# Solution 1: Remove broken reference
rm .git/refs/heads/feature

# Solution 2: Recreate from reflog
git reflog show feature
git update-ref refs/heads/feature abc1234

# Solution 3: Prune broken references
git remote prune origin
git gc --prune=now

# Solution 4: Re-fetch
git fetch origin
git branch -D feature
git checkout -b feature origin/feature
```

### Exercise 18: Submodule Issues

```bash
# Issue: Submodule problems
git submodule update
# fatal: not a git repository

# Solution 1: Re-initialize
git submodule deinit -f submodule-name
git submodule update --init

# Solution 2: Sync URLs
git submodule sync
git submodule update --init

# Solution 3: Clean and reset
rm -rf .git/modules/submodule-name
rm -rf submodule-name
git submodule update --init

# Solution 4: Update submodule URL
git config -f .gitmodules submodule.name.url https://new-url.git
git submodule sync
git submodule update --init
```

### Exercise 19: Line Ending Issues

```bash
# Issue: Line ending problems
git diff
# warning: LF will be replaced by CRLF

# Solution 1: Configure line endings
git config --global core.autocrlf true   # Windows
git config --global core.autocrlf input  # Mac/Linux

# Solution 2: Use .gitattributes
cat > .gitattributes << 'EOF'
* text=auto
*.sh text eol=lf
*.bat text eol=crlf
*.jpg binary
*.png binary
EOF

# Solution 3: Normalize repository
git add --renormalize .
git commit -m "Normalize line endings"

# Solution 4: Disable warning
git config --global core.safecrlf false
```

### Exercise 20: Hooks Not Running

```bash
# Issue: Git hooks not executing

# Diagnosis
ls -la .git/hooks/
# Check if executable

# Solution 1: Make executable
chmod +x .git/hooks/pre-commit

# Solution 2: Check shebang
head -1 .git/hooks/pre-commit
# Should be: #!/bin/bash or #!/usr/bin/env bash

# Solution 3: Test hook manually
.git/hooks/pre-commit

# Solution 4: Check hook errors
bash -x .git/hooks/pre-commit

# Solution 5: Bypass if needed
git commit --no-verify
```

## Preventive Measures

### Exercise 21: Repository Health Checks

```bash
# Create health check script
cat > tools/git-health-check.sh << 'EOF'
#!/bin/bash

echo "Git Repository Health Check"
echo "==========================="

# Check repository integrity
echo "Checking repository integrity..."
git fsck --full --no-dangling

# Check for large files
echo "Checking for large files..."
git rev-list --objects --all | \
  git cat-file --batch-check='%(objecttype) %(objectname) %(objectsize) %(rest)' | \
  awk '/^blob/ {if ($3 > 10485760) print substr($0,6)}' | \
  head -10

# Check repository size
echo "Repository size:"
du -sh .git

# Check for uncommitted changes
echo "Checking for uncommitted changes..."
git status --short

# Check branch status
echo "Checking branch status..."
git branch -vv

# Check remote status
echo "Checking remote status..."
git remote -v

# Check for stale branches
echo "Checking for stale branches..."
git branch -r --merged main | grep -v main

# Performance metrics
echo "Performance metrics:"
time git status > /dev/null
time git log -1 > /dev/null

echo "Health check complete!"
EOF

chmod +x tools/git-health-check.sh
./tools/git-health-check.sh
```

### Exercise 22: Backup Strategy

```bash
# Create backup script
cat > tools/git-backup.sh << 'EOF'
#!/bin/bash

BACKUP_DIR="$HOME/git-backups"
REPO_NAME=$(basename $(git rev-parse --show-toplevel))
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
BACKUP_PATH="$BACKUP_DIR/${REPO_NAME}_${TIMESTAMP}"

echo "Creating backup: $BACKUP_PATH"

# Create backup directory
mkdir -p "$BACKUP_DIR"

# Backup .git directory
cp -r .git "$BACKUP_PATH"

# Backup working directory
tar -czf "${BACKUP_PATH}_working.tar.gz" \
  --exclude='.git' \
  --exclude='node_modules' \
  --exclude='dist' \
  .

echo "Backup complete!"
echo "Restore with: cp -r $BACKUP_PATH .git"

# Clean old backups (keep last 10)
ls -t "$BACKUP_DIR" | tail -n +11 | xargs -I {} rm -rf "$BACKUP_DIR/{}"
EOF

chmod +x tools/git-backup.sh
```

### Exercise 23: Common Mistakes Prevention

```bash
# Create pre-commit checklist
cat > .git/hooks/pre-commit << 'EOF'
#!/bin/bash

echo "Pre-commit checks..."

# Check for debug code
if git diff --cached | grep -E 'console\.log|debugger|TODO'; then
    echo "Warning: Debug code detected"
    read -p "Continue anyway? (y/n) " -n 1 -r
    echo
    if [[ ! $REPLY =~ ^[Yy]$ ]]; then
        exit 1
    fi
fi

# Check for large files
large_files=$(git diff --cached --name-only | \
  xargs -I {} sh -c 'if [ -f "{}" ] && [ $(stat -f%z "{}" 2>/dev/null || stat -c%s "{}") -gt 1048576 ]; then echo "{}"; fi')

if [ -n "$large_files" ]; then
    echo "Error: Large files detected:"
    echo "$large_files"
    echo "Consider using Git LFS"
    exit 1
fi

# Check for secrets
if git diff --cached | grep -iE '(password|api_key|secret|token).*=.*["\047]'; then
    echo "Error: Potential secrets detected!"
    exit 1
fi

echo "Pre-commit checks passed!"
exit 0
EOF

chmod +x .git/hooks/pre-commit
```

## Troubleshooting Toolkit

### Exercise 24: Essential Commands

```bash
# Diagnostic commands
git status                    # Current state
git log --oneline -10        # Recent commits
git reflog                   # Reference history
git fsck                     # Verify integrity
git count-objects -vH        # Repository stats

# Recovery commands
git reset --hard HEAD        # Discard changes
git clean -fd                # Remove untracked
git checkout -- file         # Restore file
git reflog                   # Find lost commits
git fsck --lost-found        # Find dangling objects

# Information commands
git remote -v                # Show remotes
git branch -vv               # Show branches
git config --list            # Show configuration
git diff                     # Show changes
git show HEAD                # Show last commit

# Maintenance commands
git gc                       # Garbage collection
git prune                    # Remove unreachable
git repack                   # Repack objects
git filter-repo              # Rewrite history
```

### Exercise 25: Getting Help

```bash
# Git help
git help <command>
git <command> --help
man git-<command>

# Online resources
# - Git documentation: https://git-scm.com/doc
# - Stack Overflow: https://stackoverflow.com/questions/tagged/git
# - GitHub Community: https://github.community/

# Debug mode
GIT_TRACE=1 git <command>
git <command> --verbose

# Community support
# - Git mailing list
# - IRC: #git on Libera.Chat
# - Discord/Slack communities
```

## Validation Checklist

Before completing this module, ensure you can:

- ✓ Resolve merge conflicts
- ✓ Fix detached HEAD state
- ✓ Recover lost commits
- ✓ Handle corrupted repositories
- ✓ Debug push/pull issues
- ✓ Fix authentication problems
- ✓ Optimize repository performance
- ✓ Remove sensitive data
- ✓ Handle large files
- ✓ Debug Git commands
- ✓ Prevent common mistakes
- ✓ Perform repository maintenance

## Quick Reference

```bash
# Common fixes
git merge --abort            # Abort merge
git rebase --abort          # Abort rebase
git reset --hard HEAD       # Discard changes
git clean -fd               # Remove untracked
git reflog                  # Find lost commits
git fsck                    # Check integrity

# Recovery
git reset --hard HEAD@{1}   # Undo last operation
git cherry-pick <commit>    # Recover specific commit
git branch recovered <hash> # Create branch from commit

# Maintenance
git gc --aggressive         # Optimize repository
git prune                   # Remove unreachable objects
git filter-repo             # Clean history

# Debug
GIT_TRACE=1 git <command>
git <command> --verbose
git fsck --full
```

## Congratulations!

You've completed all 28 modules of the Git Exercises repository! You now have comprehensive knowledge of Git from installation to advanced enterprise workflows.

## Next Steps

- Practice regularly
- Contribute to open source
- Share knowledge with team
- Stay updated with Git releases
- Explore advanced Git internals
- Automate workflows
- Build custom tools

## Resources

- Git Documentation: https://git-scm.com/doc
- Pro Git Book: https://git-scm.com/book
- Git Reference: https://git-scm.com/docs
- Git Troubleshooting: https://git-scm.com/book/en/v2/Git-Internals-Maintenance-and-Data-Recovery

---

**Completion Time**: 2-3 hours  
**Difficulty Level**: Intermediate to Advanced  
**Prerequisites**: Modules 01-27 completed

**Total Course Time**: 70-90 hours  
**Skill Level Achieved**: Enterprise Git Expert
