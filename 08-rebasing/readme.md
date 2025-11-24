# Rebasing - Rewriting History and Linear Workflows

## Overview
This module covers Git rebasing, an alternative to merging that creates linear history. Learn when to use rebase, how to handle conflicts, and best practices for history rewriting.

## Learning Objectives
- Understand rebase vs merge
- Perform basic and interactive rebases
- Resolve rebase conflicts
- Use rebase for clean history
- Understand rebase risks and golden rules
- Master advanced rebase techniques

## Prerequisites
- Completed Modules 01-07
- Understanding of branching and merging
- Familiarity with commit history

## Understanding Rebase

### Rebase vs Merge

**Merge**: Creates a merge commit, preserves history
```
main:    A---B---C-------M
              \         /
feature:       D---E---F
```

**Rebase**: Replays commits, creates linear history
```
main:    A---B---C
                  \
feature:           D'---E'---F'
```

### Exercise 1: Basic Rebase

```bash
# Initialize repository
mkdir rebase-demo
cd rebase-demo
git init

# Create commits on main
echo "Line 1" > file.txt
git add file.txt
git commit -m "Commit 1"

echo "Line 2" >> file.txt
git add file.txt
git commit -m "Commit 2"

# Create feature branch
git checkout -b feature

# Add commits on feature
echo "Line 3" >> file.txt
git add file.txt
git commit -m "Commit 3"

echo "Line 4" >> file.txt
git add file.txt
git commit -m "Commit 4"

# Add more commits to main
git checkout main
echo "Line 5" >> file.txt
git add file.txt
git commit -m "Commit 5"

# View history (diverged)
git log --graph --oneline --all

# Rebase feature onto main
git checkout feature
git rebase main

# View history (linear)
git log --graph --oneline --all
```

### Exercise 2: Rebase vs Merge Comparison

```bash
# Create two identical scenarios
mkdir rebase-vs-merge
cd rebase-vs-merge

# Scenario 1: Merge
mkdir merge-example
cd merge-example
git init

echo "Base" > file.txt
git add file.txt
git commit -m "Base"

git checkout -b feature
echo "Feature" >> file.txt
git add file.txt
git commit -m "Feature commit"

git checkout main
echo "Main" >> file.txt
git add file.txt
git commit -m "Main commit"

git merge feature -m "Merge feature"
git log --graph --oneline --all > ../merge-history.txt

# Scenario 2: Rebase
cd ..
mkdir rebase-example
cd rebase-example
git init

echo "Base" > file.txt
git add file.txt
git commit -m "Base"

git checkout -b feature
echo "Feature" >> file.txt
git add file.txt
git commit -m "Feature commit"

git checkout main
echo "Main" >> file.txt
git add file.txt
git commit -m "Main commit"

git checkout feature
git rebase main
git checkout main
git merge feature  # Fast-forward
git log --graph --oneline --all > ../rebase-history.txt

# Compare histories
cd ..
diff merge-history.txt rebase-history.txt
```

## Interactive Rebase

### Exercise 3: Interactive Rebase Basics

```bash
# Initialize repository
mkdir interactive-rebase
cd interactive-rebase
git init

# Create multiple commits
echo "Commit 1" > file.txt
git add file.txt
git commit -m "Commit 1"

echo "Commit 2" >> file.txt
git add file.txt
git commit -m "Commit 2"

echo "Commit 3" >> file.txt
git add file.txt
git commit -m "Commit 3"

echo "Commit 4" >> file.txt
git add file.txt
git commit -m "Commit 4"

# Interactive rebase last 3 commits
git rebase -i HEAD~3

# Editor opens with:
# pick <hash> Commit 2
# pick <hash> Commit 3
# pick <hash> Commit 4
#
# Commands:
# p, pick = use commit
# r, reword = use commit, but edit message
# e, edit = use commit, but stop for amending
# s, squash = use commit, but meld into previous
# f, fixup = like squash, but discard message
# d, drop = remove commit
```

### Exercise 4: Squashing Commits

```bash
# Create repository with messy history
mkdir squash-demo
cd squash-demo
git init

echo "Feature start" > feature.js
git add feature.js
git commit -m "Start feature"

echo "// WIP" >> feature.js
git add feature.js
git commit -m "WIP"

echo "// More work" >> feature.js
git add feature.js
git commit -m "More work"

echo "// Fix typo" >> feature.js
git add feature.js
git commit -m "Fix typo"

echo "// Final version" >> feature.js
git add feature.js
git commit -m "Complete feature"

# View messy history
git log --oneline

# Squash last 5 commits into one
git rebase -i HEAD~5

# In editor, change to:
# pick <hash> Start feature
# squash <hash> WIP
# squash <hash> More work
# squash <hash> Fix typo
# squash <hash> Complete feature

# Edit commit message to:
# "feat: Add feature implementation"

# View clean history
git log --oneline
```

### Exercise 5: Reordering Commits

```bash
# Create commits in wrong order
mkdir reorder-demo
cd reorder-demo
git init

echo "Feature A" > featureA.js
git add featureA.js
git commit -m "Add feature A"

echo "Feature C" > featureC.js
git add featureC.js
git commit -m "Add feature C"

echo "Feature B" > featureB.js
git add featureB.js
git commit -m "Add feature B"

# View order
git log --oneline

# Reorder commits
git rebase -i HEAD~3

# In editor, reorder lines:
# pick <hash> Add feature A
# pick <hash> Add feature B  # Moved up
# pick <hash> Add feature C

# View corrected order
git log --oneline
```

### Exercise 6: Editing Commits

```bash
# Create commits
mkdir edit-demo
cd edit-demo
git init

echo "Version 1" > app.js
git add app.js
git commit -m "Add app"

echo "Version 2" >> app.js
git add app.js
git commit -m "Update app"

echo "Version 3" >> app.js
git add app.js
git commit -m "Final app"

# Edit middle commit
git rebase -i HEAD~3

# In editor, change middle commit to 'edit':
# pick <hash> Add app
# edit <hash> Update app
# pick <hash> Final app

# Git stops at the commit
# Make changes
echo "Version 2 - edited" > app.js
git add app.js
git commit --amend -m "Update app (improved)"

# Continue rebase
git rebase --continue

# View result
git log --oneline
```

### Exercise 7: Dropping Commits

```bash
# Create commits with one to remove
mkdir drop-demo
cd drop-demo
git init

echo "Good commit 1" > file1.txt
git add file1.txt
git commit -m "Good commit 1"

echo "Bad commit" > bad.txt
git add bad.txt
git commit -m "Bad commit - should remove"

echo "Good commit 2" > file2.txt
git add file2.txt
git commit -m "Good commit 2"

# Drop bad commit
git rebase -i HEAD~3

# In editor, change to 'drop' or delete the line:
# pick <hash> Good commit 1
# drop <hash> Bad commit - should remove
# pick <hash> Good commit 2

# View result (bad commit gone)
git log --oneline
ls  # bad.txt doesn't exist
```

## Rebase Conflicts

### Exercise 8: Resolving Rebase Conflicts

```bash
# Create conflict scenario
mkdir rebase-conflict
cd rebase-conflict
git init

# Base commit
echo "Line 1" > file.txt
git add file.txt
git commit -m "Base"

# Feature branch
git checkout -b feature
echo "Line 2 - feature" >> file.txt
git add file.txt
git commit -m "Feature change"

# Main branch change
git checkout main
echo "Line 2 - main" >> file.txt
git add file.txt
git commit -m "Main change"

# Rebase feature onto main (conflict)
git checkout feature
git rebase main

# Conflict occurs
git status

# Resolve conflict
echo "Line 1" > file.txt
echo "Line 2 - resolved" >> file.txt
git add file.txt

# Continue rebase
git rebase --continue

# View result
git log --graph --oneline --all
```

### Exercise 9: Aborting Rebase

```bash
# Create conflict scenario
mkdir abort-rebase
cd abort-rebase
git init

echo "Base" > file.txt
git add file.txt
git commit -m "Base"

git checkout -b feature
echo "Feature" > file.txt
git add file.txt
git commit -m "Feature"

git checkout main
echo "Main" > file.txt
git add file.txt
git commit -m "Main"

# Start rebase (conflict)
git checkout feature
git rebase main

# Decide to abort
git rebase --abort

# Verify back to original state
git status
git log --oneline
```

### Exercise 10: Skipping Commits During Rebase

```bash
# Create scenario
mkdir skip-rebase
cd skip-rebase
git init

echo "Base" > file.txt
git add file.txt
git commit -m "Base"

git checkout -b feature
echo "Change 1" >> file.txt
git add file.txt
git commit -m "Change 1"

echo "Change 2" >> file.txt
git add file.txt
git commit -m "Change 2"

git checkout main
echo "Main change" >> file.txt
git add file.txt
git commit -m "Main change"

# Rebase (conflict on Change 1)
git checkout feature
git rebase main

# Skip this commit
git rebase --skip

# Continue with remaining commits
# May need to resolve more conflicts
```

## Advanced Rebase Techniques

### Exercise 11: Rebase onto Different Base

```bash
# Create branch structure
mkdir rebase-onto
cd rebase-onto
git init

# Main branch
echo "Main 1" > file.txt
git add file.txt
git commit -m "Main 1"

# Feature branch
git checkout -b feature
echo "Feature 1" >> file.txt
git add file.txt
git commit -m "Feature 1"

# Sub-feature branch
git checkout -b sub-feature
echo "Sub-feature 1" >> file.txt
git add file.txt
git commit -m "Sub-feature 1"

# More commits on main
git checkout main
echo "Main 2" >> file.txt
git add file.txt
git commit -m "Main 2"

# Rebase sub-feature directly onto main (skip feature)
git rebase --onto main feature sub-feature

# View result
git log --graph --oneline --all
```

### Exercise 12: Autosquash

```bash
# Enable autosquash
git config --global rebase.autosquash true

# Create commits
mkdir autosquash-demo
cd autosquash-demo
git init

echo "Feature" > feature.js
git add feature.js
git commit -m "feat: Add feature"

# Make fixup commit
echo "// Fixed" >> feature.js
git add feature.js
git commit -m "fixup! feat: Add feature"

# Make another commit
echo "Another feature" > another.js
git add another.js
git commit -m "feat: Add another feature"

# Autosquash rebase
git rebase -i --autosquash HEAD~3

# Fixup commits are automatically marked
# View result
git log --oneline
```

### Exercise 13: Rebase with Exec

```bash
# Create commits
mkdir rebase-exec
cd rebase-exec
git init

echo "Test 1" > test1.js
git add test1.js
git commit -m "Add test 1"

echo "Test 2" > test2.js
git add test2.js
git commit -m "Add test 2"

echo "Test 3" > test3.js
git add test3.js
git commit -m "Add test 3"

# Rebase with exec (run command after each commit)
git rebase -i HEAD~3 --exec "echo 'Running tests...'"

# Or in interactive editor, add:
# pick <hash> Add test 1
# exec echo 'Running tests...'
# pick <hash> Add test 2
# exec echo 'Running tests...'
# pick <hash> Add test 3
# exec echo 'Running tests...'
```

### Exercise 14: Rebase with Preserve Merges

```bash
# Create merge scenario
mkdir preserve-merges
cd preserve-merges
git init

echo "Main" > file.txt
git add file.txt
git commit -m "Main"

git checkout -b feature1
echo "Feature 1" >> file.txt
git add file.txt
git commit -m "Feature 1"

git checkout main
git checkout -b feature2
echo "Feature 2" >> file.txt
git add file.txt
git commit -m "Feature 2"

git checkout main
git merge feature1 -m "Merge feature1"
git merge feature2 -m "Merge feature2"

# Rebase preserving merges (deprecated, use --rebase-merges)
git rebase --rebase-merges HEAD~4

# View result
git log --graph --oneline
```

### Exercise 15: Split Commit

```bash
# Create commit to split
mkdir split-commit
cd split-commit
git init

echo "Feature A" > featureA.js
echo "Feature B" > featureB.js
git add .
git commit -m "Add features A and B"

# Split the commit
git rebase -i HEAD~1

# In editor, mark as 'edit':
# edit <hash> Add features A and B

# Reset the commit
git reset HEAD~1

# Commit separately
git add featureA.js
git commit -m "feat: Add feature A"

git add featureB.js
git commit -m "feat: Add feature B"

# Continue rebase
git rebase --continue

# View result
git log --oneline
```

## Rebase Best Practices

### Exercise 16: Golden Rule of Rebasing

```bash
# NEVER rebase commits that have been pushed to shared branches

# Safe: Rebase local feature branch
git checkout feature
git rebase main  # OK - feature is local

# Dangerous: Rebase shared branch
git checkout main
git rebase feature  # DANGEROUS if main is shared

# Safe workflow:
# 1. Keep feature branch up to date
git checkout feature
git rebase main

# 2. Merge to main (don't rebase main)
git checkout main
git merge feature
```

### Exercise 17: Clean Feature Branch History

```bash
# Create feature with messy history
mkdir clean-history
cd clean-history
git init

echo "Base" > file.txt
git add file.txt
git commit -m "Base"

git checkout -b feature

echo "WIP" >> file.txt
git add file.txt
git commit -m "WIP"

echo "More WIP" >> file.txt
git add file.txt
git commit -m "More WIP"

echo "Fix typo" >> file.txt
git add file.txt
git commit -m "Fix typo"

echo "Actually done" >> file.txt
git add file.txt
git commit -m "Actually done"

# Clean up before merging
git rebase -i HEAD~4

# Squash all into one clean commit
# pick <hash> WIP
# squash <hash> More WIP
# squash <hash> Fix typo
# squash <hash> Actually done

# Edit message to:
# "feat: Add feature implementation"

# Now merge to main
git checkout main
git merge feature

# View clean history
git log --oneline
```

### Exercise 18: Update Feature Branch

```bash
# Keep feature branch up to date with main
mkdir update-feature
cd update-feature
git init

echo "Main 1" > file.txt
git add file.txt
git commit -m "Main 1"

git checkout -b feature
echo "Feature 1" >> file.txt
git add file.txt
git commit -m "Feature 1"

# Main progresses
git checkout main
echo "Main 2" >> file.txt
git add file.txt
git commit -m "Main 2"

echo "Main 3" >> file.txt
git add file.txt
git commit -m "Main 3"

# Update feature branch
git checkout feature
git rebase main

# Continue working on feature
echo "Feature 2" >> file.txt
git add file.txt
git commit -m "Feature 2"

# View linear history
git log --graph --oneline --all
```

## Rebase vs Merge Decision Guide

### When to Use Rebase

1. **Cleaning up local commits** before pushing
2. **Updating feature branches** with main
3. **Creating linear history** for easier reading
4. **Squashing commits** for cleaner history

### When to Use Merge

1. **Integrating to shared branches** (main, develop)
2. **Preserving exact history** and context
3. **Working with public commits**
4. **Merge commits provide context**

### Exercise 19: Hybrid Workflow

```bash
# Use both rebase and merge appropriately
mkdir hybrid-workflow
cd hybrid-workflow
git init

echo "Main" > file.txt
git add file.txt
git commit -m "Initial"

# Feature development
git checkout -b feature
echo "Feature 1" >> file.txt
git add file.txt
git commit -m "WIP: Feature 1"

echo "Feature 2" >> file.txt
git add file.txt
git commit -m "WIP: Feature 2"

# Main progresses
git checkout main
echo "Main update" >> file.txt
git add file.txt
git commit -m "Main update"

# Rebase feature onto main (keep up to date)
git checkout feature
git rebase main

# Clean up feature commits
git rebase -i HEAD~2
# Squash into one commit

# Merge to main (preserve merge commit)
git checkout main
git merge --no-ff feature -m "Merge feature: Add feature"

# View history
git log --graph --oneline
```

### Exercise 20: Rebase Workflow for Pull Requests

```bash
# Typical PR workflow with rebase
mkdir pr-workflow
cd pr-workflow
git init

echo "Main" > file.txt
git add file.txt
git commit -m "Initial"

# Create feature branch
git checkout -b feature/user-auth

# Work on feature
echo "Auth module" > auth.js
git add auth.js
git commit -m "Add auth module"

echo "Auth tests" > auth.test.js
git add auth.test.js
git commit -m "Add auth tests"

# Main progresses
git checkout main
echo "Main progress" >> file.txt
git add file.txt
git commit -m "Main progress"

# Before creating PR, rebase and clean up
git checkout feature/user-auth
git rebase main

# Squash if needed
git rebase -i HEAD~2

# Push to remote (force push if already pushed)
# git push -f origin feature/user-auth

# Create PR
# After approval, merge via GitHub (or locally)
git checkout main
git merge feature/user-auth

# View result
git log --graph --oneline
```

## Validation Checklist

Before proceeding to the next module, ensure you can:

- ✓ Understand rebase vs merge trade-offs
- ✓ Perform basic rebase
- ✓ Use interactive rebase
- ✓ Squash commits
- ✓ Reorder commits
- ✓ Edit commits during rebase
- ✓ Resolve rebase conflicts
- ✓ Abort rebase when needed
- ✓ Use advanced rebase techniques
- ✓ Follow rebase best practices
- ✓ Know when to rebase vs merge
- ✓ Understand the golden rule of rebasing

## Quick Reference

```bash
# Basic rebase
git rebase <branch>             # Rebase onto branch
git rebase --continue           # Continue after conflict
git rebase --abort              # Abort rebase
git rebase --skip               # Skip current commit

# Interactive rebase
git rebase -i HEAD~N            # Rebase last N commits
git rebase -i <commit>          # Rebase from commit

# Advanced
git rebase --onto <new> <old> <branch>
git rebase --autosquash         # Auto-squash fixup commits
git rebase --exec <cmd>         # Run command after each commit

# Interactive commands
# pick (p) - use commit
# reword (r) - edit message
# edit (e) - stop for amending
# squash (s) - meld into previous
# fixup (f) - squash, discard message
# drop (d) - remove commit
```

## Next Steps

Once you've completed all exercises in this module, proceed to:
- **09-remote-repositories**: Work with remote repositories

## Resources

- Git Rebase Documentation: https://git-scm.com/docs/git-rebase
- Rebase vs Merge: https://www.atlassian.com/git/tutorials/merging-vs-rebasing

---

**Completion Time**: 3-4 hours  
**Difficulty Level**: Advanced  
**Prerequisites**: Modules 01-07 completed
