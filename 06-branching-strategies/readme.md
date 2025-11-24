# Branching Strategies - Branch Management and Workflows

## Overview
This module covers Git branching in depth, including branch creation, management, and enterprise branching strategies used in professional software development.

## Learning Objectives
- Create and manage branches effectively
- Understand different branching strategies
- Implement GitFlow, GitHub Flow, and trunk-based development
- Work with remote branches
- Handle branch naming conventions
- Manage long-lived and short-lived branches

## Prerequisites
- Completed Modules 01-05
- Understanding of commits and staging
- Familiarity with basic Git operations

## Understanding Branches

### What is a Branch?

A branch is a lightweight movable pointer to a commit. The default branch is typically `main` or `master`.

```
main:     A---B---C
               \
feature:        D---E
```

### Exercise 1: Understanding Branches

```bash
# Initialize repository
mkdir branch-demo
cd branch-demo
git init

# Create initial commit
echo "Initial" > README.md
git add README.md
git commit -m "Initial commit"

# View current branch
git branch

# View all branches with details
git branch -v

# View current branch name
git branch --show-current

# View commit that HEAD points to
git log --oneline -1
```

## Creating and Switching Branches

### Exercise 2: Basic Branch Operations

```bash
# Create new branch
git branch feature-login

# List branches
git branch

# Switch to branch
git checkout feature-login

# Create and switch in one command
git checkout -b feature-signup

# Switch back to main
git checkout main

# Git 2.23+ syntax (recommended)
git switch main
git switch -c feature-profile  # Create and switch
```

### Exercise 3: Branch Naming Conventions

```bash
# Feature branches
git branch feature/user-authentication
git branch feature/payment-integration
git branch feat/dashboard-redesign

# Bug fix branches
git branch fix/login-validation
git branch bugfix/memory-leak
git branch hotfix/critical-security-issue

# Release branches
git branch release/v1.0.0
git branch release/2024-Q1

# Development branches
git branch develop
git branch dev/experimental-feature

# Personal branches
git branch username/feature-name
git branch john/refactor-auth

# Ticket-based branches
git branch JIRA-123-add-user-profile
git branch issue-456-fix-bug

# List all branches
git branch -a
```

### Exercise 4: Working on Branches

```bash
# Create and switch to feature branch
git switch -c feature/add-header

# Make changes
echo "<header>Site Header</header>" > header.html
git add header.html
git commit -m "feat: Add site header"

# Make more changes
echo "header { background: blue; }" > header.css
git add header.css
git commit -m "feat: Add header styling"

# View branch history
git log --oneline

# Switch back to main
git switch main

# Verify header files don't exist on main
ls
```

### Exercise 5: Viewing Branch Information

```bash
# List local branches
git branch

# List remote branches
git branch -r

# List all branches (local and remote)
git branch -a

# List branches with last commit
git branch -v

# List branches with tracking info
git branch -vv

# List merged branches
git branch --merged

# List unmerged branches
git branch --no-merged

# Show branches containing specific commit
git branch --contains <commit-hash>
```

## Branch Management

### Exercise 6: Deleting Branches

```bash
# Create test branch
git branch test-branch
git branch

# Delete branch (safe - prevents deletion if unmerged)
git branch -d test-branch

# Force delete branch (even if unmerged)
git branch -D test-branch

# Delete remote branch
git push origin --delete feature-branch

# Prune deleted remote branches
git fetch --prune
# or
git remote prune origin
```

### Exercise 7: Renaming Branches

```bash
# Create branch with wrong name
git branch feature-lgin

# Rename current branch
git checkout feature-lgin
git branch -m feature-login

# Rename branch from anywhere
git branch -m old-name new-name

# Rename and push to remote
git branch -m old-name new-name
git push origin :old-name new-name
git push origin -u new-name
```

### Exercise 8: Comparing Branches

```bash
# Create branches with different commits
git switch -c branch-a
echo "A" > file-a.txt
git add file-a.txt
git commit -m "Add file A"

git switch main
git switch -c branch-b
echo "B" > file-b.txt
git add file-b.txt
git commit -m "Add file B"

# Compare branches
git diff main..branch-a
git diff main..branch-b

# Show commits in branch-a not in main
git log main..branch-a

# Show commits in branch-b not in main
git log main..branch-b

# Show files that differ
git diff --name-only main..branch-a

# Show commit graph
git log --graph --oneline --all
```

## Remote Branches

### Exercise 9: Working with Remote Branches

```bash
# View remote branches
git branch -r

# Fetch remote branches
git fetch origin

# Create local branch from remote
git checkout -b feature origin/feature
# or
git switch -c feature origin/feature

# Track remote branch (Git 2.23+)
git switch feature  # Automatically creates and tracks

# Set upstream for current branch
git branch --set-upstream-to=origin/main

# Push branch to remote
git push origin feature-branch

# Push and set upstream
git push -u origin feature-branch
```

### Exercise 10: Tracking Branches

```bash
# Create branch and set upstream
git checkout -b feature
git push -u origin feature

# View tracking information
git branch -vv

# Change upstream branch
git branch --set-upstream-to=origin/develop

# Unset upstream
git branch --unset-upstream

# Push to different remote branch name
git push origin local-branch:remote-branch
```

## Branching Strategies

### Exercise 11: GitFlow Strategy

GitFlow uses multiple long-lived branches:
- `main`: Production-ready code
- `develop`: Integration branch
- `feature/*`: Feature branches
- `release/*`: Release preparation
- `hotfix/*`: Emergency fixes

```bash
# Initialize repository
mkdir gitflow-demo
cd gitflow-demo
git init

# Create main branch
echo "v1.0" > version.txt
git add version.txt
git commit -m "Initial release"
git branch -M main

# Create develop branch
git checkout -b develop

# Create feature branch from develop
git checkout -b feature/user-login

# Work on feature
echo "Login feature" > login.js
git add login.js
git commit -m "feat: Add login functionality"

# Merge feature back to develop
git checkout develop
git merge feature/user-login
git branch -d feature/user-login

# Create release branch
git checkout -b release/v1.1.0

# Prepare release
echo "v1.1.0" > version.txt
git add version.txt
git commit -m "chore: Bump version to 1.1.0"

# Merge release to main
git checkout main
git merge release/v1.1.0
git tag v1.1.0

# Merge release back to develop
git checkout develop
git merge release/v1.1.0
git branch -d release/v1.1.0

# Create hotfix from main
git checkout main
git checkout -b hotfix/critical-bug

# Fix bug
echo "Bug fixed" > bugfix.js
git add bugfix.js
git commit -m "fix: Critical security bug"

# Merge hotfix to main
git checkout main
git merge hotfix/critical-bug
git tag v1.1.1

# Merge hotfix to develop
git checkout develop
git merge hotfix/critical-bug
git branch -d hotfix/critical-bug

# View history
git log --graph --oneline --all
```

### Exercise 12: GitHub Flow Strategy

GitHub Flow uses one main branch with feature branches:
- `main`: Always deployable
- `feature/*`: Short-lived feature branches

```bash
# Initialize repository
mkdir github-flow-demo
cd github-flow-demo
git init
git branch -M main

# Create initial commit
echo "# Project" > README.md
git add README.md
git commit -m "Initial commit"

# Create feature branch
git checkout -b feature/add-authentication

# Work on feature with multiple commits
echo "Auth module" > auth.js
git add auth.js
git commit -m "feat: Add auth module"

echo "Auth tests" > auth.test.js
git add auth.test.js
git commit -m "test: Add auth tests"

# Push to remote (simulated)
# git push -u origin feature/add-authentication

# Create pull request (via GitHub UI)
# Review and discuss
# CI/CD runs tests

# Merge to main (via GitHub UI or locally)
git checkout main
git merge feature/add-authentication

# Delete feature branch
git branch -d feature/add-authentication

# Deploy from main
echo "Deployed!"

# View history
git log --graph --oneline
```

### Exercise 13: Trunk-Based Development

Trunk-based development uses very short-lived branches or direct commits to main:

```bash
# Initialize repository
mkdir trunk-based-demo
cd trunk-based-demo
git init
git branch -M main

# Initial commit
echo "# Project" > README.md
git add README.md
git commit -m "Initial commit"

# Small feature - short-lived branch
git checkout -b feature/quick-fix

# Make small change
echo "Quick fix" > fix.js
git add fix.js
git commit -m "feat: Add quick fix"

# Merge immediately (within hours)
git checkout main
git merge feature/quick-fix
git branch -d feature/quick-fix

# Or commit directly to main for very small changes
echo "Small update" >> README.md
git add README.md
git commit -m "docs: Update README"

# Use feature flags for larger features
echo "if (featureFlag) { /* new feature */ }" > feature.js
git add feature.js
git commit -m "feat: Add feature behind flag"

# View history (should be mostly linear)
git log --graph --oneline
```

### Exercise 14: Release Branching Strategy

```bash
# Main development on main branch
git checkout main
echo "Feature 1" > feature1.js
git add feature1.js
git commit -m "feat: Add feature 1"

# Create release branch
git checkout -b release/v2.0.0

# Only bug fixes on release branch
echo "Bug fix" > bugfix.js
git add bugfix.js
git commit -m "fix: Critical bug for release"

# Tag release
git tag v2.0.0

# Continue development on main
git checkout main
echo "Feature 2" > feature2.js
git add feature2.js
git commit -m "feat: Add feature 2"

# Merge release fixes back to main
git merge release/v2.0.0

# View branches
git log --graph --oneline --all
```

## Advanced Branch Operations

### Exercise 15: Branch from Specific Commit

```bash
# View commit history
git log --oneline

# Create branch from specific commit
git branch feature-from-past <commit-hash>

# Create and checkout
git checkout -b fix-from-commit <commit-hash>

# Verify
git log --oneline -5
```

### Exercise 16: Branch Filtering

```bash
# Show branches merged into main
git branch --merged main

# Show branches not merged into main
git branch --no-merged main

# Show branches containing specific commit
git branch --contains <commit-hash>

# Show branches pointing to specific commit
git branch --points-at <commit-hash>

# Delete all merged branches
git branch --merged | grep -v "\*" | grep -v "main" | xargs -n 1 git branch -d
```

### Exercise 17: Orphan Branches

```bash
# Create orphan branch (no parent commits)
git checkout --orphan gh-pages

# Clear staging area
git rm -rf .

# Create new content
echo "<h1>GitHub Pages</h1>" > index.html
git add index.html
git commit -m "Initial GitHub Pages commit"

# This branch has completely separate history
git log --oneline

# Switch back to main
git checkout main
```

### Exercise 18: Branch Stacking

```bash
# Create base feature
git checkout -b feature/base
echo "Base feature" > base.js
git add base.js
git commit -m "feat: Add base feature"

# Create dependent feature
git checkout -b feature/dependent
echo "Dependent feature" > dependent.js
git add dependent.js
git commit -m "feat: Add dependent feature"

# Create another dependent feature
git checkout -b feature/more-dependent
echo "More dependent" > more.js
git add more.js
git commit -m "feat: Add more features"

# View branch structure
git log --graph --oneline --all

# Merge in order
git checkout main
git merge feature/base
git merge feature/dependent
git merge feature/more-dependent
```

## Branch Workflows

### Exercise 19: Feature Branch Workflow

```bash
# Start from main
git checkout main
git pull origin main

# Create feature branch
git checkout -b feature/user-profile

# Work on feature
echo "Profile component" > profile.js
git add profile.js
git commit -m "feat: Add profile component"

echo "Profile styles" > profile.css
git add profile.css
git commit -m "feat: Add profile styles"

echo "Profile tests" > profile.test.js
git add profile.test.js
git commit -m "test: Add profile tests"

# Push to remote
git push -u origin feature/user-profile

# Create pull request (via UI)
# After review and approval, merge via UI or:
git checkout main
git pull origin main
git merge feature/user-profile
git push origin main

# Delete feature branch
git branch -d feature/user-profile
git push origin --delete feature/user-profile
```

### Exercise 20: Parallel Development Workflow

```bash
# Developer 1: Feature A
git checkout -b feature/feature-a
echo "Feature A" > feature-a.js
git add feature-a.js
git commit -m "feat: Add feature A"

# Developer 2: Feature B (from main)
git checkout main
git checkout -b feature/feature-b
echo "Feature B" > feature-b.js
git add feature-b.js
git commit -m "feat: Add feature B"

# Developer 3: Bug fix
git checkout main
git checkout -b fix/bug-123
echo "Bug fix" > bugfix.js
git add bugfix.js
git commit -m "fix: Resolve bug 123"

# Merge in order of completion
git checkout main
git merge fix/bug-123  # Merge bug fix first
git merge feature/feature-a
git merge feature/feature-b

# View history
git log --graph --oneline --all
```

## Best Practices

### Branch Management Best Practices

1. **Use descriptive names**: `feature/user-authentication` not `feature1`
2. **Keep branches short-lived**: Merge within days, not weeks
3. **Delete merged branches**: Keep repository clean
4. **Sync with main regularly**: Avoid large divergence
5. **One feature per branch**: Keep changes focused
6. **Use consistent naming**: Follow team conventions
7. **Protect important branches**: Use branch protection rules
8. **Review before merging**: Use pull requests

### Branching Strategy Selection

**Use GitFlow when:**
- Multiple versions in production
- Scheduled releases
- Large team
- Need for hotfixes

**Use GitHub Flow when:**
- Continuous deployment
- Single production version
- Smaller team
- Fast iteration

**Use Trunk-Based Development when:**
- Very frequent deployments
- Strong CI/CD
- Experienced team
- Feature flags available

## Validation Checklist

Before proceeding to the next module, ensure you can:

- ✓ Create and switch branches
- ✓ Delete and rename branches
- ✓ Compare branches
- ✓ Work with remote branches
- ✓ Set up tracking branches
- ✓ Understand GitFlow strategy
- ✓ Understand GitHub Flow strategy
- ✓ Understand trunk-based development
- ✓ Follow branch naming conventions
- ✓ Manage multiple parallel branches

## Quick Reference

```bash
# Create/Switch
git branch <name>           # Create branch
git checkout <name>         # Switch branch
git checkout -b <name>      # Create and switch
git switch <name>           # Switch (Git 2.23+)
git switch -c <name>        # Create and switch

# List
git branch                  # Local branches
git branch -r               # Remote branches
git branch -a               # All branches
git branch -v               # With last commit

# Delete
git branch -d <name>        # Delete (safe)
git branch -D <name>        # Force delete
git push origin --delete <name>  # Delete remote

# Rename
git branch -m <new-name>    # Rename current
git branch -m <old> <new>   # Rename any

# Compare
git diff <branch1>..<branch2>
git log <branch1>..<branch2>
```

## Next Steps

Once you've completed all exercises in this module, proceed to:
- **07-merging**: Learn merge strategies and conflict resolution

## Resources

- Git Branching Documentation: https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell
- GitFlow: https://nvie.com/posts/a-successful-git-branching-model/
- GitHub Flow: https://guides.github.com/introduction/flow/

---

**Completion Time**: 3-4 hours  
**Difficulty Level**: Intermediate  
**Prerequisites**: Modules 01-05 completed
