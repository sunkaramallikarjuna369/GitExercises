# Git Reflog - Reference Logs and Recovery

## Overview
This module covers git reflog, a powerful tool for tracking reference changes and recovering lost commits, branches, and work in Git.

## Learning Objectives
- Understand reflog and its purpose
- Navigate reflog history
- Recover lost commits
- Restore deleted branches
- Undo mistakes with reflog
- Manage reflog entries

## Prerequisites
- Completed Modules 01-21
- Understanding of Git references
- Familiarity with reset and checkout
- Experience with Git history

## Understanding Reflog

### What is Reflog?

Reflog (reference log) records when the tips of branches and other references were updated in your local repository.

### Exercise 1: Viewing Reflog

```bash
# Initialize repository
mkdir reflog-demo
cd reflog-demo
git init

# Create some commits
for i in {1..5}; do
  echo "Commit $i" > file$i.txt
  git add file$i.txt
  git commit -m "Commit $i"
done

# View reflog
git reflog

# Output shows:
# abc1234 HEAD@{0}: commit: Commit 5
# def5678 HEAD@{1}: commit: Commit 4
# ...

# Reflog for specific branch
git reflog show main

# Reflog for all references
git reflog show --all
```

### Exercise 2: Reflog Format

```bash
# Default format
git reflog

# With dates
git reflog --date=iso

# With relative dates
git reflog --date=relative

# Custom format
git reflog --format="%h %gd %gs"

# Detailed reflog
git log -g

# Reflog with graph
git log -g --oneline --graph
```

### Exercise 3: Reflog Entries

```bash
# Each reflog entry has:
# - Hash: Commit SHA
# - Reference: HEAD@{n} or branch@{n}
# - Action: What caused the update
# - Message: Description

# View specific entry
git show HEAD@{0}  # Current HEAD
git show HEAD@{1}  # Previous HEAD
git show HEAD@{2}  # Two steps back

# View by time
git show HEAD@{yesterday}
git show HEAD@{2.days.ago}
git show HEAD@{1.hour.ago}
git show main@{2024-01-01}
```

## Recovering Lost Commits

### Exercise 4: Recover After Hard Reset

```bash
# Create commits
echo "Important work" > important.txt
git add important.txt
git commit -m "Important commit"

echo "More work" >> important.txt
git add important.txt
git commit -m "More important work"

# Accidentally hard reset
git reset --hard HEAD~2

# Work seems lost!
git log --oneline  # Commits not visible

# View reflog
git reflog

# Find lost commits
# HEAD@{1}: commit: More important work
# HEAD@{2}: commit: Important commit

# Recover
git reset --hard HEAD@{2}

# Or use commit hash
git reset --hard abc1234

# Verify recovery
git log --oneline
cat important.txt
```

### Exercise 5: Recover Deleted Branch

```bash
# Create and delete branch
git checkout -b feature-branch
echo "Feature work" > feature.txt
git add feature.txt
git commit -m "Feature work"

git checkout main
git branch -D feature-branch  # Force delete

# Branch seems lost!
git branch  # feature-branch not listed

# View reflog
git reflog

# Find branch deletion
# abc1234 HEAD@{1}: checkout: moving from feature-branch to main

# Recover branch
git checkout -b feature-branch HEAD@{1}

# Or use commit hash
git branch feature-branch abc1234

# Verify recovery
git log --oneline
cat feature.txt
```

### Exercise 6: Recover After Rebase

```bash
# Create commits
git checkout -b rebase-test
for i in {1..3}; do
  echo "Commit $i" > file$i.txt
  git add file$i.txt
  git commit -m "Commit $i"
done

# Rebase goes wrong
git rebase main
# Conflicts, mess, abort
git rebase --abort

# Or rebase completed but was wrong
git rebase main

# Want to undo rebase
git reflog

# Find pre-rebase state
# HEAD@{1}: rebase: Commit 3
# HEAD@{4}: checkout: moving from main to rebase-test

# Restore pre-rebase state
git reset --hard HEAD@{4}

# Verify
git log --oneline
```

## Advanced Reflog Usage

### Exercise 7: Reflog for Specific Branch

```bash
# Create multiple branches
git checkout -b branch-a
echo "A" > a.txt
git add a.txt
git commit -m "A"

git checkout main
git checkout -b branch-b
echo "B" > b.txt
git add b.txt
git commit -m "B"

# View reflog for specific branch
git reflog show branch-a
git reflog show branch-b
git reflog show main

# Each branch has its own reflog
```

### Exercise 8: Reflog Expiration

```bash
# Reflog entries expire after 90 days (default)
# Unreachable entries expire after 30 days

# View reflog expiration settings
git config gc.reflogExpire
git config gc.reflogExpireUnreachable

# Change expiration (not recommended)
git config gc.reflogExpire "180 days"
git config gc.reflogExpireUnreachable "60 days"

# Never expire (dangerous!)
git config gc.reflogExpire "never"

# Expire now (careful!)
git reflog expire --expire=now --all

# Prune expired entries
git gc --prune=now
```

### Exercise 9: Reflog Walk

```bash
# Walk through reflog history
git reflog show HEAD

# Show commits reachable from reflog
git log -g --oneline

# Show reflog with diffs
git log -g -p

# Filter reflog by action
git reflog | grep "commit"
git reflog | grep "checkout"
git reflog | grep "reset"
git reflog | grep "rebase"

# Count reflog entries
git reflog | wc -l
```

## Practical Recovery Scenarios

### Exercise 10: Recover Lost Stash

```bash
# Create and drop stash
echo "Work in progress" > wip.txt
git add wip.txt
git stash

# Accidentally drop stash
git stash drop

# Stash seems lost!
git stash list  # Empty

# View reflog
git reflog show stash

# Or search all reflog
git reflog | grep "WIP"

# Find stash commit
# stash@{0}: WIP on main: abc1234 Commit message

# Recover stash
git stash apply <stash-commit-hash>

# Or create branch from stash
git branch recovered-stash <stash-commit-hash>
```

### Exercise 11: Recover After Amend

```bash
# Create commit
echo "Original" > file.txt
git add file.txt
git commit -m "Original commit"

# Amend commit (overwrites original)
echo "Amended" >> file.txt
git add file.txt
git commit --amend -m "Amended commit"

# Want original commit back
git reflog

# Find original commit
# HEAD@{1}: commit: Original commit

# View original
git show HEAD@{1}

# Recover original
git reset --hard HEAD@{1}

# Or create branch with original
git branch original-commit HEAD@{1}
```

### Exercise 12: Recover After Cherry-Pick

```bash
# Cherry-pick commits
git cherry-pick abc1234 def5678

# Realize it was wrong
# Want to undo

# View reflog
git reflog

# Find pre-cherry-pick state
# HEAD@{2}: checkout: moving to main

# Restore
git reset --hard HEAD@{2}

# Verify
git log --oneline
```

### Exercise 13: Recover After Merge

```bash
# Merge branch
git merge feature-branch

# Merge was wrong, want to undo
git reflog

# Find pre-merge state
# HEAD@{1}: merge feature-branch: Merge made by...

# Undo merge
git reset --hard HEAD@{1}

# Or use ORIG_HEAD (simpler for recent merge)
git reset --hard ORIG_HEAD
```

### Exercise 14: Recover Detached HEAD Work

```bash
# Checkout specific commit (detached HEAD)
git checkout abc1234

# Do work
echo "Detached work" > detached.txt
git add detached.txt
git commit -m "Work in detached HEAD"

# Checkout main (lose detached work)
git checkout main

# Work seems lost!
git log --oneline  # Detached commit not visible

# View reflog
git reflog

# Find detached work
# HEAD@{1}: commit: Work in detached HEAD

# Recover
git branch recovered-work HEAD@{1}

# Or cherry-pick
git cherry-pick HEAD@{1}
```

## Reflog Best Practices

### Exercise 15: Using Reflog Safely

```bash
# Before dangerous operations, note current state
git reflog | head -1

# Or create backup branch
git branch backup-before-operation

# Perform operation
git rebase -i HEAD~10

# If problems, recover
git reset --hard backup-before-operation

# Clean up backup
git branch -d backup-before-operation
```

### Exercise 16: Reflog for Debugging

```bash
# Track down when something changed
git reflog | grep "checkout"
git reflog | grep "merge"
git reflog | grep "rebase"

# Find when HEAD was at specific commit
git reflog | grep "abc1234"

# Find recent operations
git reflog -10

# Find operations today
git reflog --since="midnight"

# Find operations this week
git reflog --since="1 week ago"
```

### Exercise 17: Reflog in Scripts

```bash
# Script to find recent commits
cat > find-recent.sh << 'EOF'
#!/bin/bash

# Find commits from last hour
git reflog --since="1 hour ago" | while read line; do
  hash=$(echo $line | awk '{print $1}')
  echo "Recent commit: $hash"
  git show --oneline --no-patch $hash
done
EOF

chmod +x find-recent.sh
./find-recent.sh
```

## Reflog Limitations

### Exercise 18: Understanding Reflog Limits

```bash
# Reflog is local only
# Not pushed to remote
# Not shared with team

# Clone repository
git clone https://github.com/user/repo.git
cd repo

# Reflog is empty!
git reflog  # Only shows clone operation

# Reflog builds up as you work
git checkout -b feature
git commit -m "Work"
git reflog  # Now shows your operations

# Reflog expires
# Old entries are removed (90 days default)
# Unreachable entries removed sooner (30 days)

# Reflog can't recover:
# - Uncommitted changes (never committed)
# - Changes from other machines
# - Expired reflog entries
# - Garbage collected objects
```

### Exercise 19: Reflog vs Log

```bash
# git log: Shows commit history
git log --oneline

# git reflog: Shows HEAD movement history
git reflog

# Log shows:
# - Commits reachable from current branch
# - Commit ancestry
# - Shared history

# Reflog shows:
# - All HEAD positions
# - Local operations
# - Includes "lost" commits
# - Not shared

# Use log for: History, ancestry, shared work
# Use reflog for: Recovery, debugging, local operations
```

### Exercise 20: Reflog Maintenance

```bash
# View reflog size
du -sh .git/logs/

# Clean up reflog (careful!)
git reflog expire --expire=30.days --all

# Aggressive cleanup
git reflog expire --expire=now --all
git gc --prune=now

# Verify reflog
git reflog show --all

# Backup reflog before cleanup
cp -r .git/logs/ .git/logs.backup

# Restore if needed
rm -rf .git/logs/
mv .git/logs.backup .git/logs/
```

## Advanced Recovery Techniques

### Exercise 21: Recover with fsck

```bash
# When reflog doesn't help, use fsck
# Find dangling commits

git fsck --lost-found

# Shows:
# dangling commit abc1234
# dangling blob def5678

# View dangling commits
git show abc1234

# Recover dangling commit
git branch recovered abc1234

# Or cherry-pick
git cherry-pick abc1234

# Or merge
git merge abc1234
```

### Exercise 22: Recover Deleted Files

```bash
# File deleted and committed
git rm important.txt
git commit -m "Delete important.txt"

# Want file back
git reflog

# Find when file existed
git log --all --full-history -- important.txt

# Restore file
git checkout HEAD@{1} -- important.txt

# Or from specific commit
git checkout abc1234 -- important.txt

# Commit restoration
git add important.txt
git commit -m "Restore important.txt"
```

### Exercise 23: Reflog for Audit Trail

```bash
# Track who did what (local only)
git reflog --date=iso

# Generate report
cat > reflog-report.sh << 'EOF'
#!/bin/bash

echo "Git Operations Report"
echo "===================="
echo ""

echo "Recent Commits:"
git reflog | grep "commit:" | head -10

echo ""
echo "Recent Checkouts:"
git reflog | grep "checkout:" | head -10

echo ""
echo "Recent Merges:"
git reflog | grep "merge" | head -10

echo ""
echo "Recent Resets:"
git reflog | grep "reset:" | head -10
EOF

chmod +x reflog-report.sh
./reflog-report.sh
```

## Validation Checklist

Before proceeding to the next module, ensure you can:

- ✓ Understand reflog purpose
- ✓ View reflog entries
- ✓ Navigate reflog history
- ✓ Recover lost commits
- ✓ Restore deleted branches
- ✓ Undo hard resets
- ✓ Recover after rebase
- ✓ Recover lost stashes
- ✓ Use reflog for debugging
- ✓ Understand reflog limitations
- ✓ Use fsck for recovery
- ✓ Maintain reflog properly

## Quick Reference

```bash
# View reflog
git reflog                  # Show HEAD reflog
git reflog show branch      # Show branch reflog
git reflog --all            # Show all reflogs

# Reference by position
git show HEAD@{0}           # Current HEAD
git show HEAD@{1}           # Previous HEAD
git show HEAD@{5}           # 5 steps back

# Reference by time
git show HEAD@{yesterday}
git show HEAD@{2.days.ago}
git show HEAD@{1.hour.ago}
git show main@{2024-01-01}

# Recovery
git reset --hard HEAD@{1}   # Restore to previous state
git branch recovered HEAD@{1}  # Create branch from reflog

# Maintenance
git reflog expire --expire=30.days --all
git gc --prune=now

# Advanced
git fsck --lost-found       # Find dangling commits
git log -g                  # Log from reflog
```

## Next Steps

Once you've completed all exercises in this module, proceed to:
- **23-large-files**: Learn handling large files with Git LFS

## Resources

- Git Reflog Documentation: https://git-scm.com/docs/git-reflog
- Git Internals: https://git-scm.com/book/en/v2/Git-Internals-Maintenance-and-Data-Recovery
- Recovery Guide: https://git-scm.com/book/en/v2/Git-Internals-Maintenance-and-Data-Recovery

---

**Completion Time**: 2-3 hours  
**Difficulty Level**: Intermediate to Advanced  
**Prerequisites**: Modules 01-21 completed
