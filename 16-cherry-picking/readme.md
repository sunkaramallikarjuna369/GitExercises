# Cherry-Picking - Selective Commit Application

## Overview
This module covers git cherry-pick, a technique for applying specific commits from one branch to another without merging entire branches.

## Learning Objectives
- Understand cherry-pick use cases
- Apply single and multiple commits
- Handle cherry-pick conflicts
- Use cherry-pick options effectively
- Avoid common cherry-pick pitfalls
- Integrate cherry-pick into workflows

## Prerequisites
- Completed Modules 01-15
- Understanding of commits and branches
- Familiarity with merging and rebasing

## Understanding Cherry-Pick

### What is Cherry-Pick?

Cherry-pick applies the changes from specific commits to your current branch, creating new commits with the same changes but different commit hashes.

### Exercise 1: Basic Cherry-Pick

```bash
# Initialize repository
mkdir cherry-pick-demo
cd cherry-pick-demo
git init

# Create main branch commits
echo "Main 1" > main.txt
git add main.txt
git commit -m "Main commit 1"

echo "Main 2" >> main.txt
git add main.txt
git commit -m "Main commit 2"

# Create feature branch
git checkout -b feature
echo "Feature 1" > feature.txt
git add feature.txt
git commit -m "Feature commit 1"

echo "Feature 2" >> feature.txt
git add feature.txt
git commit -m "Feature commit 2"

echo "Feature 3" >> feature.txt
git add feature.txt
git commit -m "Feature commit 3"

# Cherry-pick specific commit to main
git checkout main
git log feature --oneline  # Find commit hash

git cherry-pick <feature-commit-2-hash>

# View result
git log --oneline
cat feature.txt  # Only Feature 2 changes applied
```

### Exercise 2: Cherry-Pick Multiple Commits

```bash
# Create branch with multiple commits
git checkout -b multi-feature

for i in {1..5}; do
  echo "Commit $i" > file$i.txt
  git add file$i.txt
  git commit -m "Commit $i"
done

# Cherry-pick multiple commits
git checkout main
git cherry-pick <commit-1-hash> <commit-3-hash> <commit-5-hash>

# View result
git log --oneline
ls  # Only file1.txt, file3.txt, file5.txt
```

### Exercise 3: Cherry-Pick Range

```bash
# Cherry-pick range of commits
git checkout main
git cherry-pick <start-commit>..<end-commit>

# Exclusive range (doesn't include start)
git cherry-pick commit-a..commit-d

# Inclusive range
git cherry-pick commit-a^..commit-d

# View result
git log --oneline
```

## Cherry-Pick Options

### Exercise 4: Cherry-Pick with Edit

```bash
# Create commit to cherry-pick
git checkout -b temp
echo "Original message" > file.txt
git add file.txt
git commit -m "Original commit message"

# Cherry-pick with option to edit
git checkout main
git cherry-pick --edit <commit-hash>

# Editor opens to modify commit message
# Change to: "Cherry-picked: Original commit message"

# View result
git log -1
```

### Exercise 5: Cherry-Pick Without Commit

```bash
# Cherry-pick without committing
git cherry-pick --no-commit <commit-hash>

# Changes are staged but not committed
git status

# Make additional changes
echo "Extra change" >> file.txt
git add file.txt

# Commit all changes together
git commit -m "Cherry-picked with modifications"
```

### Exercise 6: Cherry-Pick with Sign-off

```bash
# Cherry-pick and add sign-off
git cherry-pick --signoff <commit-hash>

# View commit message
git log -1

# Shows:
# Original commit message
# 
# Signed-off-by: Your Name <your.email@example.com>
```

## Handling Conflicts

### Exercise 7: Cherry-Pick Conflicts

```bash
# Create conflict scenario
git checkout -b branch-a
echo "Version A" > conflict.txt
git add conflict.txt
git commit -m "Branch A version"

git checkout main
echo "Version Main" > conflict.txt
git add conflict.txt
git commit -m "Main version"

# Cherry-pick (conflict occurs)
git cherry-pick <branch-a-commit>

# View conflict
git status
cat conflict.txt

# Resolve conflict
echo "Resolved version" > conflict.txt
git add conflict.txt

# Continue cherry-pick
git cherry-pick --continue

# View result
git log --oneline
```

### Exercise 8: Aborting Cherry-Pick

```bash
# Start cherry-pick that conflicts
git cherry-pick <commit-hash>

# Decide to abort
git cherry-pick --abort

# Verify clean state
git status
```

### Exercise 9: Skip Cherry-Pick

```bash
# Cherry-pick multiple commits
git cherry-pick commit-1 commit-2 commit-3

# Conflict on commit-2
# Decide to skip it
git cherry-pick --skip

# Continues with commit-3
```

## Advanced Cherry-Pick

### Exercise 10: Cherry-Pick from Another Repository

```bash
# Add remote repository
git remote add other-repo https://github.com/user/other-repo.git
git fetch other-repo

# Cherry-pick from other repository
git cherry-pick other-repo/main~3

# View result
git log --oneline
```

### Exercise 11: Cherry-Pick with Strategy

```bash
# Cherry-pick with merge strategy
git cherry-pick -X theirs <commit-hash>

# Use their version in conflicts
git cherry-pick -X ours <commit-hash>

# Use our version in conflicts
git cherry-pick -X patience <commit-hash>

# Use patience diff algorithm
```

### Exercise 12: Cherry-Pick Merge Commit

```bash
# Create merge commit
git checkout -b feature-x
echo "Feature X" > featurex.txt
git add featurex.txt
git commit -m "Feature X"

git checkout main
git merge feature-x -m "Merge feature X"

# Cherry-pick merge commit (specify parent)
git checkout other-branch
git cherry-pick -m 1 <merge-commit-hash>

# -m 1: Use first parent (main)
# -m 2: Use second parent (feature-x)
```

### Exercise 13: Cherry-Pick with Mainline

```bash
# When cherry-picking merge commits
# Specify which parent to follow

# Cherry-pick merge keeping main branch changes
git cherry-pick -m 1 <merge-commit>

# Cherry-pick merge keeping feature branch changes
git cherry-pick -m 2 <merge-commit>
```

## Cherry-Pick Workflows

### Exercise 14: Hotfix Workflow

```bash
# Bug found in production (v1.0.0)
git checkout -b hotfix/critical-bug v1.0.0

# Fix bug
echo "Bug fix" > bugfix.js
git add bugfix.js
git commit -m "fix: Critical security issue"

# Apply to main
git checkout main
git cherry-pick hotfix/critical-bug

# Apply to develop
git checkout develop
git cherry-pick hotfix/critical-bug

# Apply to other release branches
git checkout release/v1.1.0
git cherry-pick hotfix/critical-bug

# Tag hotfix
git checkout main
git tag v1.0.1
```

### Exercise 15: Feature Port Workflow

```bash
# Feature developed on v2.0 branch
git checkout v2.0
git checkout -b feature/new-feature

echo "New feature" > feature.js
git add feature.js
git commit -m "feat: Add new feature"

# Port to v1.x branch
git checkout v1.x
git cherry-pick feature/new-feature

# May need adjustments for v1.x compatibility
# Resolve conflicts if any
```

### Exercise 16: Selective Integration

```bash
# Feature branch with multiple commits
git checkout -b feature/multi-part

echo "Part 1" > part1.js
git add part1.js
git commit -m "feat: Add part 1"

echo "Part 2" > part2.js
git add part2.js
git commit -m "feat: Add part 2"

echo "Part 3" > part3.js
git add part3.js
git commit -m "feat: Add part 3"

# Only integrate part 1 and 3
git checkout main
git cherry-pick <part-1-commit>
git cherry-pick <part-3-commit>

# Part 2 is not included
```

## Cherry-Pick Best Practices

### Exercise 17: When to Use Cherry-Pick

```bash
# Good use cases:

# 1. Hotfix to multiple branches
git checkout main
git cherry-pick hotfix-commit

git checkout release-branch
git cherry-pick hotfix-commit

# 2. Backport feature to older version
git checkout v1.x
git cherry-pick feature-commit

# 3. Apply specific bug fix
git checkout main
git cherry-pick bug-fix-commit

# 4. Recover lost commit
git cherry-pick lost-commit-from-reflog

# Bad use cases:

# 1. Instead of merge (use merge)
# git merge feature-branch  # Better

# 2. Moving entire branch (use rebase)
# git rebase main  # Better

# 3. Duplicating work (creates confusion)
```

### Exercise 18: Avoiding Duplicate Commits

```bash
# Problem: Cherry-picking creates duplicate commits

# Create feature
git checkout -b feature
echo "Feature" > feature.txt
git add feature.txt
git commit -m "Add feature"

# Cherry-pick to main
git checkout main
git cherry-pick feature

# Later merge feature (creates duplicate)
git merge feature  # BAD - duplicate commits

# Solution: Use merge or rebase, not both

# Better approach:
git checkout main
git merge feature  # Just merge

# Or if cherry-picked:
git checkout feature
git rebase main  # Rebase to avoid duplicates
```

### Exercise 19: Tracking Cherry-Picks

```bash
# Add reference to original commit
git cherry-pick -x <commit-hash>

# Commit message includes:
# (cherry picked from commit abc123...)

# View cherry-pick history
git log --grep="cherry picked"

# Find original commit
git log --all --grep="original message"
```

## Troubleshooting Cherry-Pick

### Exercise 20: Common Issues

```bash
# Issue: Empty commit after cherry-pick
# Solution: Skip or use --allow-empty
git cherry-pick --allow-empty <commit-hash>

# Issue: Cherry-pick creates conflicts
# Solution: Resolve and continue
git cherry-pick <commit-hash>
# Resolve conflicts
git add .
git cherry-pick --continue

# Issue: Wrong commit cherry-picked
# Solution: Reset
git reset --hard HEAD~1

# Issue: Need to cherry-pick but preserve author
# Solution: Use -x flag
git cherry-pick -x <commit-hash>

# Issue: Cherry-pick breaks tests
# Solution: Cherry-pick without commit, fix, then commit
git cherry-pick --no-commit <commit-hash>
# Fix issues
git add .
git commit -m "Cherry-picked and fixed"
```

## Practical Scenarios

### Exercise 21: Multi-Version Support

```bash
# Maintain multiple versions
# v1.0, v2.0, v3.0 branches

# Bug fix on v2.0
git checkout v2.0
git checkout -b fix/bug-123
echo "Bug fix" > fix.js
git add fix.js
git commit -m "fix: Resolve bug #123"

# Apply to all versions
git checkout v1.0
git cherry-pick fix/bug-123

git checkout v2.0
git merge fix/bug-123

git checkout v3.0
git cherry-pick fix/bug-123

# Each version gets the fix
```

### Exercise 22: Experimental Features

```bash
# Experimental branch
git checkout -b experimental

# Multiple experiments
echo "Experiment 1" > exp1.js
git add exp1.js
git commit -m "Experiment 1"

echo "Experiment 2" > exp2.js
git add exp2.js
git commit -m "Experiment 2"

echo "Experiment 3" > exp3.js
git add exp3.js
git commit -m "Experiment 3"

# Only Experiment 2 worked well
git checkout main
git cherry-pick <experiment-2-commit>

# Discard experimental branch
git branch -D experimental
```

### Exercise 23: Code Review Workflow

```bash
# Reviewer suggests changes to specific commits
git checkout feature-branch

# Make changes to specific commit
git cherry-pick --no-commit <commit-to-fix>
# Make improvements
git add .
git commit --amend

# Or create new commit
git cherry-pick <good-commit>
# Continue with improved version
```

## Validation Checklist

Before proceeding to the next module, ensure you can:

- ✓ Understand cherry-pick use cases
- ✓ Cherry-pick single commits
- ✓ Cherry-pick multiple commits
- ✓ Cherry-pick commit ranges
- ✓ Handle cherry-pick conflicts
- ✓ Use cherry-pick options
- ✓ Cherry-pick merge commits
- ✓ Abort cherry-pick operations
- ✓ Track cherry-picked commits
- ✓ Avoid duplicate commits
- ✓ Use cherry-pick in workflows

## Quick Reference

```bash
# Basic cherry-pick
git cherry-pick <commit>        # Apply commit
git cherry-pick <c1> <c2>       # Multiple commits
git cherry-pick <start>..<end>  # Range (exclusive)
git cherry-pick <start>^..<end> # Range (inclusive)

# Options
git cherry-pick --edit <commit>     # Edit message
git cherry-pick --no-commit <commit> # Don't commit
git cherry-pick -x <commit>         # Add reference
git cherry-pick --signoff <commit>  # Add sign-off
git cherry-pick -m 1 <merge>        # Cherry-pick merge

# Conflict resolution
git cherry-pick --continue      # After resolving
git cherry-pick --abort         # Cancel operation
git cherry-pick --skip          # Skip current commit

# Strategy options
git cherry-pick -X theirs <commit>
git cherry-pick -X ours <commit>
```

## Next Steps

Once you've completed all exercises in this module, proceed to:
- **17-git-hooks**: Learn Git automation with hooks

## Resources

- Git Cherry-Pick Documentation: https://git-scm.com/docs/git-cherry-pick
- Cherry-Pick Tutorial: https://www.atlassian.com/git/tutorials/cherry-pick

---

**Completion Time**: 2-3 hours  
**Difficulty Level**: Intermediate to Advanced  
**Prerequisites**: Modules 01-15 completed
