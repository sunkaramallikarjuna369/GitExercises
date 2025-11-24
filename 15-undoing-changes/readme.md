# Undoing Changes - Reset, Revert, and Restore

## Overview
This module covers various ways to undo changes in Git, including reset, revert, restore, and other techniques for correcting mistakes safely.

## Learning Objectives
- Understand different undo strategies
- Use git reset safely
- Revert commits properly
- Restore files and changes
- Recover from mistakes
- Choose the right undo method

## Prerequisites
- Completed Modules 01-14
- Understanding of commits and staging
- Familiarity with Git history

## Understanding Undo Strategies

### Three Ways to Undo

1. **Reset**: Move branch pointer (rewrites history)
2. **Revert**: Create new commit that undoes changes (preserves history)
3. **Restore**: Discard changes in working directory or staging area

### Exercise 1: Understanding the Difference

```bash
# Initialize repository
mkdir undo-demo
cd undo-demo
git init

# Create commits
echo "Commit 1" > file.txt
git add file.txt
git commit -m "Commit 1"

echo "Commit 2" >> file.txt
git add file.txt
git commit -m "Commit 2"

echo "Commit 3" >> file.txt
git add file.txt
git commit -m "Commit 3"

# View history
git log --oneline

# Reset (moves HEAD, rewrites history)
# Revert (creates new commit, preserves history)
# Restore (discards uncommitted changes)
```

## Git Reset

### Exercise 2: Reset Modes

```bash
# Create test repository
mkdir reset-demo
cd reset-demo
git init

echo "Base" > file.txt
git add file.txt
git commit -m "Base commit"

echo "Change 1" >> file.txt
git add file.txt
git commit -m "Commit 1"

echo "Change 2" >> file.txt
git add file.txt
git commit -m "Commit 2"

# Soft reset (moves HEAD, keeps changes staged)
git reset --soft HEAD~1
git status  # Changes are staged
git log --oneline  # Commit 2 is gone

# Restore commit
git commit -m "Commit 2 restored"

# Mixed reset (default, moves HEAD, unstages changes)
git reset HEAD~1
git status  # Changes are unstaged
git log --oneline  # Commit 2 is gone again

# Restore commit
git add file.txt
git commit -m "Commit 2 restored again"

# Hard reset (moves HEAD, discards all changes)
git reset --hard HEAD~1
git status  # Working directory clean
cat file.txt  # Changes are gone
git log --oneline  # Commit 2 is gone
```

### Exercise 3: Reset to Specific Commit

```bash
# Create history
mkdir reset-specific
cd reset-specific
git init

for i in {1..5}; do
  echo "Commit $i" > file$i.txt
  git add file$i.txt
  git commit -m "Commit $i"
done

# View history
git log --oneline

# Reset to specific commit
git reset --hard <commit-hash>

# Or use relative reference
git reset --hard HEAD~3

# View result
git log --oneline
ls
```

### Exercise 4: Unstaging Files

```bash
# Stage files
echo "File 1" > file1.txt
echo "File 2" > file2.txt
git add file1.txt file2.txt

# Unstage specific file (Git 2.23+)
git restore --staged file1.txt

# Unstage specific file (older Git)
git reset HEAD file1.txt

# Unstage all files
git restore --staged .
# or
git reset HEAD

# Verify
git status
```

### Exercise 5: Reset with Path

```bash
# Create commits
echo "Version 1" > file.txt
git add file.txt
git commit -m "Version 1"

echo "Version 2" > file.txt
git add file.txt
git commit -m "Version 2"

echo "Version 3" > file.txt
git add file.txt
git commit -m "Version 3"

# Reset specific file to previous version
git reset HEAD~1 -- file.txt

# File is now staged with Version 2 content
git status
cat file.txt  # Still shows Version 3

# Restore from staging
git restore file.txt
cat file.txt  # Now shows Version 2
```

## Git Revert

### Exercise 6: Basic Revert

```bash
# Create repository
mkdir revert-demo
cd revert-demo
git init

echo "Line 1" > file.txt
git add file.txt
git commit -m "Commit 1"

echo "Line 2" >> file.txt
git add file.txt
git commit -m "Commit 2"

echo "Line 3" >> file.txt
git add file.txt
git commit -m "Commit 3"

# Revert last commit (creates new commit)
git revert HEAD

# View history (revert commit is added)
git log --oneline

# View file (Line 3 is removed)
cat file.txt
```

### Exercise 7: Revert Specific Commit

```bash
# Create history
for i in {1..5}; do
  echo "Commit $i" > file$i.txt
  git add file$i.txt
  git commit -m "Commit $i"
done

# View history
git log --oneline

# Revert specific commit (not the latest)
git revert <commit-hash>

# Resolve conflicts if any
# Commit the revert

# View history
git log --oneline
```

### Exercise 8: Revert Multiple Commits

```bash
# Revert range of commits
git revert HEAD~3..HEAD

# This creates 3 revert commits

# Or revert without committing
git revert --no-commit HEAD~3..HEAD
git status
# Make adjustments if needed
git commit -m "Revert commits 3-5"

# View history
git log --oneline
```

### Exercise 9: Revert Merge Commit

```bash
# Create merge scenario
git checkout -b feature
echo "Feature" > feature.txt
git add feature.txt
git commit -m "Add feature"

git checkout main
git merge feature -m "Merge feature"

# Revert merge commit
git revert -m 1 HEAD

# -m 1 means keep main branch changes
# -m 2 would keep feature branch changes

# View history
git log --oneline --graph
```

## Git Restore

### Exercise 10: Restore Working Directory

```bash
# Make changes
echo "Modified" >> file.txt

# Discard changes (Git 2.23+)
git restore file.txt

# Verify
cat file.txt  # Back to original

# Older Git syntax
git checkout -- file.txt
```

### Exercise 11: Restore from Staging

```bash
# Make and stage changes
echo "Staged change" >> file.txt
git add file.txt

# Unstage (Git 2.23+)
git restore --staged file.txt

# Verify
git status  # Change is unstaged

# Discard unstaged change
git restore file.txt
```

### Exercise 12: Restore from Specific Commit

```bash
# Create history
echo "Version 1" > file.txt
git add file.txt
git commit -m "Version 1"

echo "Version 2" > file.txt
git add file.txt
git commit -m "Version 2"

echo "Version 3" > file.txt
git add file.txt
git commit -m "Version 3"

# Restore file from specific commit
git restore --source=HEAD~2 file.txt

# Verify
cat file.txt  # Shows Version 1

# Stage and commit if desired
git add file.txt
git commit -m "Restore to Version 1"
```

## Undoing Specific Scenarios

### Exercise 13: Undo Last Commit (Keep Changes)

```bash
# Made commit too early
echo "Work" > file.txt
git add file.txt
git commit -m "Incomplete work"

# Undo commit, keep changes
git reset --soft HEAD~1

# Changes are staged
git status

# Continue working
echo "More work" >> file.txt
git add file.txt
git commit -m "Complete work"
```

### Exercise 14: Undo Last Commit (Discard Changes)

```bash
# Made wrong commit
echo "Wrong" > file.txt
git add file.txt
git commit -m "Wrong commit"

# Undo commit and discard changes
git reset --hard HEAD~1

# Everything is gone
git status
ls
```

### Exercise 15: Amend Last Commit

```bash
# Made commit with typo
echo "Content" > file.txt
git add file.txt
git commit -m "Add fiel"  # Typo!

# Fix commit message
git commit --amend -m "Add file"

# Or add forgotten file
echo "Forgotten" > forgotten.txt
git add forgotten.txt
git commit --amend --no-edit

# View result
git log -1
```

### Exercise 16: Undo Staged Changes

```bash
# Stage changes
echo "Change 1" > file1.txt
echo "Change 2" > file2.txt
git add file1.txt file2.txt

# Unstage all
git restore --staged .

# Or unstage specific file
git add file1.txt file2.txt
git restore --staged file1.txt

# Verify
git status
```

### Exercise 17: Discard Uncommitted Changes

```bash
# Make changes
echo "Change 1" >> file1.txt
echo "Change 2" >> file2.txt

# Discard all changes
git restore .

# Or discard specific file
echo "Change" >> file1.txt
git restore file1.txt

# Verify
git status
```

### Exercise 18: Undo Published Commits

```bash
# Commits already pushed to remote
# DON'T use reset (rewrites history)
# USE revert (creates new commit)

# Revert last commit
git revert HEAD

# Push revert
git push origin main

# History is preserved, safe for shared branches
```

## Recovery Techniques

### Exercise 19: Recover Lost Commits

```bash
# Create and "lose" commits
echo "Commit 1" > file.txt
git add file.txt
git commit -m "Commit 1"

echo "Commit 2" >> file.txt
git add file.txt
git commit -m "Commit 2"

# Reset hard (commits seem lost)
git reset --hard HEAD~2

# Recover using reflog
git reflog

# Find lost commit
git reset --hard <commit-hash-from-reflog>

# Or create branch from lost commit
git branch recovered <commit-hash>
```

### Exercise 20: Recover Deleted Branch

```bash
# Create and delete branch
git checkout -b temp-branch
echo "Work" > work.txt
git add work.txt
git commit -m "Work on temp branch"

git checkout main
git branch -D temp-branch  # Force delete

# Recover using reflog
git reflog

# Find branch commit
git checkout -b temp-branch-recovered <commit-hash>

# Verify
git log --oneline
```

## Advanced Undo Techniques

### Exercise 21: Interactive Reset

```bash
# Create multiple commits
for i in {1..5}; do
  echo "Commit $i" > file$i.txt
  git add file$i.txt
  git commit -m "Commit $i"
done

# Interactive rebase to edit history
git rebase -i HEAD~5

# In editor:
# - drop: Remove commit
# - edit: Stop to amend commit
# - reword: Change commit message
# - squash: Combine with previous

# This is safer than reset for complex changes
```

### Exercise 22: Cherry-pick to Undo

```bash
# Made commits in wrong order
git log --oneline

# Cherry-pick specific commits to new branch
git checkout -b correct-order
git cherry-pick <commit-3>
git cherry-pick <commit-1>
git cherry-pick <commit-2>

# Now commits are in correct order
```

### Exercise 23: Patch-based Undo

```bash
# Create patch of changes to undo
git diff HEAD~1 HEAD > undo.patch

# Apply patch in reverse
git apply -R undo.patch

# Or create revert patch
git show HEAD | git apply -R
```

## Best Practices

### When to Use Each Method

**Use Reset when:**
- Commits are local (not pushed)
- Want to rewrite history
- Need to undo multiple commits
- Working alone on branch

**Use Revert when:**
- Commits are pushed/shared
- Want to preserve history
- Working on shared branch
- Need audit trail

**Use Restore when:**
- Discarding uncommitted changes
- Unstaging files
- Restoring specific files

### Exercise 24: Safe Undo Workflow

```bash
# Always check status first
git status

# View what will be undone
git log --oneline
git diff

# Create backup branch before major undo
git branch backup-before-undo

# Perform undo
git reset --hard HEAD~3

# If mistake, recover from backup
git reset --hard backup-before-undo

# Clean up backup
git branch -d backup-before-undo
```

## Common Mistakes and Solutions

### Exercise 25: Fixing Common Mistakes

```bash
# Mistake: Committed to wrong branch
# Solution: Cherry-pick to correct branch
git checkout correct-branch
git cherry-pick <commit-hash>
git checkout wrong-branch
git reset --hard HEAD~1

# Mistake: Committed sensitive data
# Solution: Remove from history
git filter-branch --tree-filter 'rm -f secrets.txt' HEAD
# Or use git-filter-repo (better)

# Mistake: Pushed wrong commit
# Solution: Revert (don't force push)
git revert <commit-hash>
git push origin main

# Mistake: Lost work after reset
# Solution: Check reflog
git reflog
git reset --hard <commit-hash>

# Mistake: Merge conflict mess
# Solution: Abort and try again
git merge --abort
# Or
git rebase --abort
```

## Validation Checklist

Before proceeding to the next module, ensure you can:

- ✓ Understand reset modes (soft, mixed, hard)
- ✓ Use reset to undo commits
- ✓ Use revert to undo published commits
- ✓ Use restore to discard changes
- ✓ Unstage files
- ✓ Amend commits
- ✓ Recover lost commits with reflog
- ✓ Choose appropriate undo method
- ✓ Undo safely on shared branches
- ✓ Recover from mistakes

## Quick Reference

```bash
# Reset
git reset --soft HEAD~1    # Undo commit, keep staged
git reset HEAD~1           # Undo commit, unstage
git reset --hard HEAD~1    # Undo commit, discard all

# Revert
git revert HEAD            # Revert last commit
git revert <commit>        # Revert specific commit
git revert --no-commit HEAD~3..HEAD  # Revert range

# Restore (Git 2.23+)
git restore file.txt       # Discard changes
git restore --staged file  # Unstage file
git restore --source=HEAD~1 file  # Restore from commit

# Older syntax
git checkout -- file.txt   # Discard changes
git reset HEAD file.txt    # Unstage file

# Amend
git commit --amend         # Fix last commit
git commit --amend --no-edit  # Add to last commit

# Recovery
git reflog                 # View reference log
git reset --hard <hash>    # Recover commit
```

## Next Steps

Once you've completed all exercises in this module, proceed to:
- **16-cherry-picking**: Learn selective commit application

## Resources

- Git Reset Documentation: https://git-scm.com/docs/git-reset
- Git Revert Documentation: https://git-scm.com/docs/git-revert
- Git Restore Documentation: https://git-scm.com/docs/git-restore
- Undoing Changes: https://www.atlassian.com/git/tutorials/undoing-changes

---

**Completion Time**: 2-3 hours  
**Difficulty Level**: Intermediate to Advanced  
**Prerequisites**: Modules 01-14 completed
