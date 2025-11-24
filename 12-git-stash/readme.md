# Git Stash - Temporarily Saving Changes

## Overview
This module covers Git stash, a powerful feature for temporarily saving uncommitted changes. Learn to manage work-in-progress code without committing.

## Learning Objectives
- Understand when and why to use stash
- Save and restore changes with stash
- Manage multiple stashes
- Apply stash selectively
- Use advanced stash techniques
- Handle stash conflicts

## Prerequisites
- Completed Modules 01-11
- Understanding of staging and commits
- Familiarity with branching

## Understanding Git Stash

### What is Git Stash?

Git stash temporarily saves uncommitted changes (both staged and unstaged) so you can work on something else, then come back and re-apply them later.

### Exercise 1: Basic Stash Operations

```bash
# Initialize repository
mkdir stash-demo
cd stash-demo
git init

# Create initial commit
echo "Base" > file.txt
git add file.txt
git commit -m "Initial commit"

# Make some changes
echo "Work in progress" >> file.txt
echo "New file" > new.txt

# Check status
git status

# Stash changes
git stash

# Verify clean working directory
git status
cat file.txt  # Back to "Base"

# List stashes
git stash list

# Apply stashed changes
git stash apply

# Verify changes restored
cat file.txt
```

### Exercise 2: Stash Save and Pop

```bash
# Make changes
echo "Change 1" >> file.txt
git add file.txt
echo "Change 2" > file2.txt

# Stash with message
git stash save "WIP: Working on feature X"

# Or use push (modern syntax)
git stash push -m "WIP: Working on feature X"

# List stashes
git stash list

# Pop stash (apply and remove)
git stash pop

# Verify stash is removed
git stash list
```

### Exercise 3: Multiple Stashes

```bash
# Create first stash
echo "Feature A" > featureA.txt
git stash save "Feature A work"

# Create second stash
echo "Feature B" > featureB.txt
git stash save "Feature B work"

# Create third stash
echo "Feature C" > featureC.txt
git stash save "Feature C work"

# List all stashes
git stash list
# stash@{0}: Feature C work
# stash@{1}: Feature B work
# stash@{2}: Feature A work

# Apply specific stash
git stash apply stash@{1}  # Apply Feature B

# Pop specific stash
git stash pop stash@{2}  # Pop Feature A

# List remaining stashes
git stash list
```

## Stash Operations

### Exercise 4: Stash with Untracked Files

```bash
# Make changes including untracked files
echo "Tracked change" >> file.txt
echo "Untracked file" > untracked.txt

# Stash only tracked files (default)
git stash

# Untracked file remains
ls  # untracked.txt still there

# Restore and try again
git stash pop

# Stash including untracked files
git stash -u
# or
git stash --include-untracked

# Now untracked files are stashed too
ls  # untracked.txt is gone

# Restore
git stash pop
```

### Exercise 5: Stash with Ignored Files

```bash
# Create .gitignore
echo "*.log" > .gitignore
git add .gitignore
git commit -m "Add gitignore"

# Create ignored file
echo "Log content" > debug.log

# Regular stash doesn't include ignored files
git stash -u

# Ignored file remains
ls  # debug.log still there

# Stash including ignored files
git stash --all
# or
git stash -a

# Now ignored files are stashed too
ls  # debug.log is gone

# Restore
git stash pop
```

### Exercise 6: Stash Specific Files

```bash
# Make changes to multiple files
echo "Change 1" >> file1.txt
echo "Change 2" >> file2.txt
echo "Change 3" >> file3.txt

# Stash only specific files
git stash push -m "Stash file1 and file2" file1.txt file2.txt

# file3.txt changes remain
git status

# Restore stashed files
git stash pop
```

### Exercise 7: Stash with Patch Mode

```bash
# Make multiple changes in one file
cat > app.js << EOF
function feature1() {
    console.log("Feature 1");
}

function feature2() {
    console.log("Feature 2");
}

function bugfix() {
    console.log("Bug fix");
}
EOF

git add app.js
git commit -m "Add functions"

# Make changes
cat > app.js << EOF
function feature1() {
    console.log("Feature 1 - updated");
}

function feature2() {
    console.log("Feature 2 - updated");
}

function bugfix() {
    console.log("Bug fix - updated");
}
EOF

# Stash interactively
git stash -p

# Select which hunks to stash
# y - stash this hunk
# n - don't stash this hunk
# s - split into smaller hunks
# q - quit
```

## Managing Stashes

### Exercise 8: Viewing Stash Contents

```bash
# Create stash
echo "Stashed work" >> file.txt
git stash save "My work"

# Show stash contents
git stash show

# Show detailed diff
git stash show -p

# Show specific stash
git stash show stash@{0}
git stash show -p stash@{1}

# Show stash as patch
git stash show -p stash@{0} > stash.patch
```

### Exercise 9: Applying Stash Without Removing

```bash
# Create stash
echo "Work" >> file.txt
git stash save "Important work"

# Apply stash (keeps it in stash list)
git stash apply

# Stash still exists
git stash list

# Can apply multiple times
git stash apply stash@{0}

# Remove stash manually when done
git stash drop stash@{0}
```

### Exercise 10: Dropping Stashes

```bash
# Create multiple stashes
echo "Stash 1" > file1.txt
git stash save "Stash 1"

echo "Stash 2" > file2.txt
git stash save "Stash 2"

echo "Stash 3" > file3.txt
git stash save "Stash 3"

# List stashes
git stash list

# Drop specific stash
git stash drop stash@{1}

# Drop all stashes
git stash clear

# Verify
git stash list
```

### Exercise 11: Creating Branch from Stash

```bash
# Make changes
echo "Feature work" >> file.txt
git stash save "Feature work"

# Create branch from stash
git stash branch feature-from-stash

# Stash is applied and removed
# New branch is created and checked out
git branch
git stash list  # Stash is gone

# This is useful when stash conflicts with current branch
```

## Advanced Stash Techniques

### Exercise 12: Stash and Switch Branches

```bash
# Working on feature branch
git checkout -b feature
echo "Feature work" >> feature.txt

# Need to switch to main urgently
# Stash work
git stash save "Feature work in progress"

# Switch to main
git checkout main

# Do urgent work
echo "Hotfix" > hotfix.txt
git add hotfix.txt
git commit -m "Urgent hotfix"

# Return to feature branch
git checkout feature

# Restore work
git stash pop

# Continue working
```

### Exercise 13: Stash with Index

```bash
# Make changes
echo "Staged change" >> file1.txt
git add file1.txt

echo "Unstaged change" >> file2.txt

# Stash keeping index state
git stash --keep-index

# file1.txt remains staged
git status

# Restore
git stash pop
```

### Exercise 14: Stash and Reapply on Different Branch

```bash
# On feature-a branch
git checkout -b feature-a
echo "Feature A work" >> file.txt
git stash save "Feature A work"

# Switch to different branch
git checkout -b feature-b

# Apply stash from feature-a
git stash apply stash@{0}

# Now working on feature-b with feature-a's changes
# Useful for moving work between branches
```

### Exercise 15: Handling Stash Conflicts

```bash
# Create base
echo "Line 1" > file.txt
git add file.txt
git commit -m "Base"

# Make changes and stash
echo "Line 2 - stashed" >> file.txt
git stash save "My changes"

# Make different changes
echo "Line 2 - committed" >> file.txt
git add file.txt
git commit -m "Different changes"

# Apply stash (conflict)
git stash apply

# Resolve conflict
cat file.txt
# Shows conflict markers
echo "Line 1" > file.txt
echo "Line 2 - resolved" >> file.txt

# Mark as resolved
git add file.txt

# Drop stash if resolved
git stash drop
```

### Exercise 16: Stash with Pathspec

```bash
# Make changes to multiple files
echo "Change 1" >> src/file1.js
echo "Change 2" >> src/file2.js
echo "Change 3" >> docs/readme.md

# Stash only files in src/
git stash push -m "Stash src changes" -- src/

# docs/readme.md changes remain
git status

# Restore
git stash pop
```

### Exercise 17: Stash and Autostash

```bash
# Configure autostash for rebase
git config --global rebase.autoStash true

# Make uncommitted changes
echo "WIP" >> file.txt

# Rebase (normally would fail with uncommitted changes)
git rebase main

# Git automatically stashes, rebases, then reapplies
# No manual stash needed!

# Also works with pull --rebase
git config --global pull.rebase true
git pull origin main
# Automatically stashes and reapplies
```

### Exercise 18: Stash with Message and Metadata

```bash
# Create detailed stash
git stash save "WIP: User authentication module - needs testing"

# Or with push
git stash push -m "WIP: User authentication module - needs testing"

# List with details
git stash list

# Show full message
git stash show stash@{0}

# Add context in message
git stash save "WIP: Feature X - blocked by API issue #123"
```

## Stash Workflows

### Exercise 19: Context Switching Workflow

```bash
# Working on feature
git checkout feature-branch
echo "Feature work" >> feature.js
echo "More work" >> feature.css

# Urgent bug report
git stash save "Feature work - 50% complete"

# Fix bug
git checkout main
git checkout -b hotfix/urgent-bug
echo "Bug fix" > bugfix.js
git add bugfix.js
git commit -m "fix: Urgent bug"
git checkout main
git merge hotfix/urgent-bug

# Return to feature
git checkout feature-branch
git stash pop

# Continue feature work
```

### Exercise 20: Experiment Workflow

```bash
# Current stable work
git add .
git commit -m "Stable version"

# Try experimental approach
echo "Experimental code" >> experiment.js

# Not sure if it will work
git stash save "Experimental approach"

# Try different approach
echo "Different approach" >> different.js
git add different.js
git commit -m "Try different approach"

# First approach was better
git reset --hard HEAD~1
git stash pop

# Continue with experimental approach
```

## Stash Best Practices

### Best Practices

1. **Use descriptive messages**: Explain what's stashed
2. **Don't stash for too long**: Apply or commit soon
3. **Clean up old stashes**: Remove unused stashes
4. **Use branches for long-term work**: Stash is temporary
5. **Review before applying**: Check what's in stash
6. **Handle conflicts carefully**: Don't lose work
7. **Use stash for context switching**: Quick task changes
8. **Don't rely on stash as backup**: Use commits
9. **Include untracked files when needed**: Use -u flag
10. **Create branch from stash for complex work**: Better tracking

### Common Stash Mistakes

1. **Forgetting what's stashed**: Use descriptive messages
2. **Stashing for weeks**: Use branches instead
3. **Not checking stash contents**: Review before applying
4. **Losing stashes**: Don't clear without checking
5. **Conflicts when applying**: Be prepared to resolve
6. **Stashing committed work**: Only for uncommitted changes
7. **Not including untracked files**: Use -u when needed
8. **Applying wrong stash**: Check stash@{N} number

## Troubleshooting Stash

### Common Issues and Solutions

```bash
# Issue: Can't apply stash due to conflicts
# Solution: Apply and resolve conflicts
git stash apply
# Resolve conflicts
git add .
git stash drop

# Issue: Lost track of what's in stash
# Solution: Show stash contents
git stash show -p stash@{0}

# Issue: Applied wrong stash
# Solution: Reset and apply correct one
git reset --hard HEAD
git stash apply stash@{1}

# Issue: Stash disappeared
# Solution: Check reflog
git fsck --unreachable | grep commit
git show <commit-hash>

# Issue: Too many stashes
# Solution: Clean up old stashes
git stash list
git stash drop stash@{N}
git stash clear  # Remove all

# Issue: Stash conflicts with current work
# Solution: Create branch from stash
git stash branch new-branch-name
```

## Validation Checklist

Before proceeding to the next module, ensure you can:

- ✓ Understand when to use stash
- ✓ Save changes with stash
- ✓ Apply and pop stashes
- ✓ Manage multiple stashes
- ✓ Stash untracked files
- ✓ Stash specific files
- ✓ View stash contents
- ✓ Create branch from stash
- ✓ Handle stash conflicts
- ✓ Use stash for context switching
- ✓ Follow stash best practices

## Quick Reference

```bash
# Basic stash
git stash                       # Stash changes
git stash save "message"        # Stash with message
git stash push -m "message"     # Modern syntax

# Apply stash
git stash apply                 # Apply latest stash
git stash apply stash@{N}       # Apply specific stash
git stash pop                   # Apply and remove
git stash pop stash@{N}         # Pop specific stash

# View stashes
git stash list                  # List all stashes
git stash show                  # Show latest stash
git stash show -p               # Show with diff
git stash show stash@{N}        # Show specific stash

# Manage stashes
git stash drop stash@{N}        # Remove specific stash
git stash clear                 # Remove all stashes
git stash branch <name>         # Create branch from stash

# Advanced
git stash -u                    # Include untracked
git stash -a                    # Include ignored
git stash -p                    # Interactive
git stash --keep-index          # Keep staged changes
git stash push -m "msg" file    # Stash specific files
```

## Next Steps

Once you've completed all exercises in this module, proceed to:
- **13-git-tags**: Learn version tagging and releases

## Resources

- Git Stash Documentation: https://git-scm.com/docs/git-stash
- Atlassian Git Stash Tutorial: https://www.atlassian.com/git/tutorials/saving-changes/git-stash

---

**Completion Time**: 2-3 hours  
**Difficulty Level**: Intermediate  
**Prerequisites**: Modules 01-11 completed
