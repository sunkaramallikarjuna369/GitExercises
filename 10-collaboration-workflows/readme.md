# Collaboration Workflows - Team Development Patterns

## Overview
This module covers advanced collaboration workflows used in enterprise environments, including code review processes, team coordination, and best practices for working with distributed teams.

## Learning Objectives
- Understand different collaboration models
- Master pull request workflows
- Implement code review best practices
- Handle team coordination scenarios
- Manage release processes
- Work effectively in distributed teams

## Prerequisites
- Completed Modules 01-09
- Understanding of remote repositories
- Familiarity with branching strategies

## Collaboration Models

### Exercise 1: Centralized Workflow

```bash
# Single main branch, all developers commit to it
# Simple but can cause conflicts

# Developer setup
git clone https://github.com/team/project.git
cd project

# Developer 1: Make changes
git checkout main
git pull origin main
echo "Feature 1" > feature1.js
git add feature1.js
git commit -m "feat: Add feature 1"
git push origin main

# Developer 2: Make changes
git checkout main
git pull origin main  # Gets feature 1
echo "Feature 2" > feature2.js
git add feature2.js
git commit -m "feat: Add feature 2"
git push origin main

# View history (linear)
git log --oneline
```

### Exercise 2: Feature Branch Workflow

```bash
# Each feature developed in separate branch
# Merged via pull requests

# Developer 1: Feature A
git checkout main
git pull origin main
git checkout -b feature/feature-a
echo "Feature A" > featureA.js
git add featureA.js
git commit -m "feat: Add feature A"
git push -u origin feature/feature-a
# Create PR on GitHub

# Developer 2: Feature B (parallel)
git checkout main
git pull origin main
git checkout -b feature/feature-b
echo "Feature B" > featureB.js
git add featureB.js
git commit -m "feat: Add feature B"
git push -u origin feature/feature-b
# Create PR on GitHub

# After review and approval, merge PRs
# View history
git log --graph --oneline --all
```

### Exercise 3: Gitflow Workflow

```bash
# Multiple long-lived branches
# main: production, develop: integration

# Initialize
git checkout -b develop

# Feature development
git checkout -b feature/user-auth develop
echo "Auth module" > auth.js
git add auth.js
git commit -m "feat: Add authentication"
git push -u origin feature/user-auth

# Merge to develop
git checkout develop
git merge --no-ff feature/user-auth
git push origin develop
git branch -d feature/user-auth

# Release preparation
git checkout -b release/v1.0.0 develop
echo "v1.0.0" > version.txt
git add version.txt
git commit -m "chore: Bump version to 1.0.0"

# Merge to main
git checkout main
git merge --no-ff release/v1.0.0
git tag -a v1.0.0 -m "Release v1.0.0"
git push origin main --tags

# Merge back to develop
git checkout develop
git merge --no-ff release/v1.0.0
git push origin develop
git branch -d release/v1.0.0

# Hotfix
git checkout -b hotfix/critical-bug main
echo "Bug fix" > bugfix.js
git add bugfix.js
git commit -m "fix: Critical security issue"
git checkout main
git merge --no-ff hotfix/critical-bug
git tag -a v1.0.1 -m "Hotfix v1.0.1"
git checkout develop
git merge --no-ff hotfix/critical-bug
git push origin main develop --tags
git branch -d hotfix/critical-bug
```

### Exercise 4: Forking Workflow

```bash
# Each developer has their own fork
# Contributions via pull requests

# Fork repository on GitHub (via web)

# Clone your fork
git clone https://github.com/your-username/project.git
cd project

# Add upstream
git remote add upstream https://github.com/organization/project.git

# Create feature branch
git checkout -b feature/my-feature

# Make changes
echo "My feature" > feature.js
git add feature.js
git commit -m "feat: Add my feature"

# Push to your fork
git push -u origin feature/my-feature

# Create PR from your fork to upstream

# Keep fork updated
git fetch upstream
git checkout main
git merge upstream/main
git push origin main
```

## Pull Request Workflows

### Exercise 5: Creating Effective Pull Requests

```bash
# Create feature branch
git checkout -b feature/user-profile

# Implement feature with multiple commits
echo "Profile component" > profile.js
git add profile.js
git commit -m "feat: Add profile component"

echo "Profile styles" > profile.css
git add profile.css
git commit -m "feat: Add profile styling"

echo "Profile tests" > profile.test.js
git add profile.test.js
git commit -m "test: Add profile tests"

# Update with main before PR
git fetch origin
git rebase origin/main

# Push
git push -u origin feature/user-profile

# Create PR with description:
# Title: feat: Add user profile feature
# Description:
# - Implements user profile component
# - Adds styling and responsive design
# - Includes comprehensive unit tests
# - Closes #123
```

### Exercise 6: Code Review Process

```bash
# Reviewer: Checkout PR locally
git fetch origin pull/123/head:pr-123
git checkout pr-123

# Review code
git log --oneline
git diff main...pr-123

# Test locally
# Run tests, build, etc.

# Leave comments on GitHub

# Author: Address feedback
git checkout feature/user-profile
echo "// Addressed review comments" >> profile.js
git add profile.js
git commit -m "refactor: Address code review feedback"
git push origin feature/user-profile

# Reviewer: Approve and merge
# Via GitHub UI or:
git checkout main
git merge --no-ff feature/user-profile
git push origin main
```

### Exercise 7: PR Update Strategies

```bash
# Strategy 1: Rebase and force push
git checkout feature/my-feature
git fetch origin
git rebase origin/main
git push --force-with-lease origin feature/my-feature

# Strategy 2: Merge main into feature
git checkout feature/my-feature
git fetch origin
git merge origin/main
git push origin feature/my-feature

# Strategy 3: Interactive rebase to clean up
git checkout feature/my-feature
git rebase -i origin/main
# Squash, reorder, edit commits
git push --force-with-lease origin feature/my-feature
```

### Exercise 8: Draft Pull Requests

```bash
# Create feature branch
git checkout -b feature/experimental

# Early work
echo "WIP" > experimental.js
git add experimental.js
git commit -m "WIP: Experimental feature"
git push -u origin feature/experimental

# Create draft PR on GitHub
# Mark as "Draft" or add [WIP] to title

# Continue development
echo "More work" >> experimental.js
git add experimental.js
git commit -m "feat: Continue experimental feature"
git push origin feature/experimental

# When ready, mark as "Ready for review"
```

## Team Coordination

### Exercise 9: Handling Concurrent Development

```bash
# Developer 1: Working on feature A
git checkout -b feature/feature-a
echo "Feature A" > featureA.js
git add featureA.js
git commit -m "feat: Add feature A"

# Developer 2: Working on feature B (same file)
git checkout -b feature/feature-b
echo "Feature B" > featureA.js  # Same file!
git add featureA.js
git commit -m "feat: Add feature B"

# Developer 1: Merges first
git checkout main
git merge feature/feature-a
git push origin main

# Developer 2: Must resolve conflict
git checkout feature/feature-b
git fetch origin
git rebase origin/main
# Resolve conflict
echo "Feature A and B" > featureA.js
git add featureA.js
git rebase --continue
git push --force-with-lease origin feature/feature-b
```

### Exercise 10: Coordinating Releases

```bash
# Create release branch
git checkout -b release/v2.0.0 develop

# Freeze features, only bug fixes
echo "Bug fix 1" > fix1.js
git add fix1.js
git commit -m "fix: Critical bug in release"

# Update version
echo "2.0.0" > version.txt
git add version.txt
git commit -m "chore: Bump version to 2.0.0"

# Merge to main
git checkout main
git merge --no-ff release/v2.0.0
git tag -a v2.0.0 -m "Release v2.0.0"

# Merge back to develop
git checkout develop
git merge --no-ff release/v2.0.0

# Push everything
git push origin main develop --tags

# Clean up
git branch -d release/v2.0.0
git push origin --delete release/v2.0.0
```

### Exercise 11: Handling Dependencies Between Features

```bash
# Feature A (base feature)
git checkout -b feature/base-feature
echo "Base feature" > base.js
git add base.js
git commit -m "feat: Add base feature"
git push -u origin feature/base-feature

# Feature B (depends on A)
git checkout -b feature/dependent-feature feature/base-feature
echo "Dependent feature" > dependent.js
git add dependent.js
git commit -m "feat: Add dependent feature"
git push -u origin feature/dependent-feature

# When base feature is merged
git checkout feature/dependent-feature
git rebase origin/main
git push --force-with-lease origin feature/dependent-feature
```

## Code Review Best Practices

### Exercise 12: Self-Review Before PR

```bash
# Before creating PR, review your own changes

# View all changes
git diff main...feature/my-feature

# View commit history
git log main..feature/my-feature --oneline

# Check for issues
# - Debugging code
# - Console.log statements
# - TODO comments
# - Commented code
# - Large files
# - Secrets

# Clean up commits
git rebase -i main

# Run tests
# npm test
# npm run lint

# Then create PR
git push -u origin feature/my-feature
```

### Exercise 13: Providing Constructive Feedback

```bash
# Good review comments:

# Specific and actionable
# "Consider extracting this logic into a separate function for reusability"

# Ask questions
# "What happens if this value is null?"

# Suggest alternatives
# "Instead of a loop, we could use Array.map() here"

# Praise good work
# "Great test coverage!"

# Reference standards
# "This doesn't follow our naming convention (see CONTRIBUTING.md)"

# Bad review comments:
# "This is wrong" (not specific)
# "Why did you do it this way?" (confrontational)
# "I would have done it differently" (not helpful)
```

### Exercise 14: Responding to Review Feedback

```bash
# Address each comment

# Make changes
git checkout feature/my-feature
echo "// Refactored based on feedback" >> code.js
git add code.js
git commit -m "refactor: Extract logic into separate function"

# Respond to comments on GitHub
# "Good catch! Fixed in commit abc123"
# "I chose this approach because..."
# "Added tests as suggested"

# Push updates
git push origin feature/my-feature

# Request re-review
```

## Conflict Resolution in Teams

### Exercise 15: Preventing Conflicts

```bash
# Strategy 1: Small, frequent PRs
# Don't let branches live too long

# Strategy 2: Communicate
# Let team know what you're working on

# Strategy 3: Sync regularly
git fetch origin
git rebase origin/main

# Strategy 4: Modular code
# Minimize overlap in files

# Strategy 5: Feature flags
# Deploy incomplete features behind flags
echo "if (featureFlag) { /* new code */ }" > feature.js
```

### Exercise 16: Resolving Team Conflicts

```bash
# Conflict occurs during merge

# Option 1: Resolve locally
git checkout feature/my-feature
git fetch origin
git rebase origin/main
# Resolve conflicts
git add .
git rebase --continue
git push --force-with-lease origin feature/my-feature

# Option 2: Pair with other developer
# Discuss best resolution together

# Option 3: Escalate to tech lead
# If architectural decision needed
```

### Exercise 17: Merge Conflict in PR

```bash
# PR has conflicts with main

# Update branch
git checkout feature/my-feature
git fetch origin
git merge origin/main

# Resolve conflicts
# Edit conflicted files
git add .
git commit -m "Merge main and resolve conflicts"

# Push
git push origin feature/my-feature

# Alternative: Rebase
git fetch origin
git rebase origin/main
# Resolve conflicts
git add .
git rebase --continue
git push --force-with-lease origin feature/my-feature
```

## Release Management

### Exercise 18: Semantic Versioning

```bash
# Version format: MAJOR.MINOR.PATCH

# PATCH: Bug fixes (1.0.0 -> 1.0.1)
git checkout -b hotfix/bug-fix
echo "Bug fix" > fix.js
git add fix.js
git commit -m "fix: Resolve critical bug"
git checkout main
git merge hotfix/bug-fix
git tag v1.0.1
git push origin main --tags

# MINOR: New features (1.0.1 -> 1.1.0)
git checkout -b feature/new-feature
echo "New feature" > feature.js
git add feature.js
git commit -m "feat: Add new feature"
git checkout main
git merge feature/new-feature
git tag v1.1.0
git push origin main --tags

# MAJOR: Breaking changes (1.1.0 -> 2.0.0)
git checkout -b feature/breaking-change
echo "Breaking change" > breaking.js
git add breaking.js
git commit -m "feat!: Redesign API (BREAKING CHANGE)"
git checkout main
git merge feature/breaking-change
git tag v2.0.0
git push origin main --tags
```

### Exercise 19: Release Branches

```bash
# Create release branch from develop
git checkout -b release/v3.0.0 develop

# Only bug fixes and release prep
echo "3.0.0" > VERSION
git add VERSION
git commit -m "chore: Bump version to 3.0.0"

echo "Release notes" > CHANGELOG.md
git add CHANGELOG.md
git commit -m "docs: Add release notes"

# Bug fix found during release
echo "Bug fix" > fix.js
git add fix.js
git commit -m "fix: Last minute bug fix"

# Merge to main
git checkout main
git merge --no-ff release/v3.0.0
git tag -a v3.0.0 -m "Release v3.0.0"

# Merge back to develop
git checkout develop
git merge --no-ff release/v3.0.0

# Push
git push origin main develop --tags

# Delete release branch
git branch -d release/v3.0.0
```

### Exercise 20: Changelog Management

```bash
# Maintain CHANGELOG.md

cat > CHANGELOG.md << EOF
# Changelog

## [2.0.0] - 2024-01-15

### Added
- User authentication system
- Dashboard with analytics
- Export functionality

### Changed
- Redesigned navigation (BREAKING)
- Updated API endpoints (BREAKING)

### Fixed
- Memory leak in data processor
- Login redirect issue

### Removed
- Deprecated v1 API

## [1.5.0] - 2023-12-01

### Added
- Dark mode support
- Keyboard shortcuts

### Fixed
- Performance issues on large datasets
EOF

git add CHANGELOG.md
git commit -m "docs: Update changelog for v2.0.0"
```

## Distributed Team Practices

### Exercise 21: Asynchronous Collaboration

```bash
# Write detailed commit messages
git commit -m "feat: Add user search" \
  -m "Implements full-text search across user profiles" \
  -m "Uses Elasticsearch for indexing" \
  -m "Includes pagination and filtering" \
  -m "Closes #456"

# Write detailed PR descriptions
# Include:
# - What changed
# - Why it changed
# - How to test
# - Screenshots/videos
# - Related issues

# Use PR templates
cat > .github/pull_request_template.md << EOF
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing
How to test these changes

## Checklist
- [ ] Tests pass
- [ ] Lint passes
- [ ] Documentation updated
- [ ] Changelog updated
EOF
```

### Exercise 22: Time Zone Coordination

```bash
# Tag commits with time zone info
git commit -m "feat: Add feature" \
  -m "Developed during APAC hours" \
  -m "Available for review during EU/US hours"

# Use GitHub Actions for CI
# Automated testing across time zones

# Schedule sync meetings
# Rotate meeting times to be fair

# Use async communication
# Detailed PR descriptions
# Comprehensive documentation
# Video demos
```

### Exercise 23: Documentation in Code

```bash
# Document complex changes
cat > feature.js << EOF
/**
 * User Authentication Module
 * 
 * Implements JWT-based authentication with refresh tokens.
 * 
 * @author John Doe
 * @date 2024-01-15
 * @see https://wiki.company.com/auth-design
 */

// Implementation details...
EOF

git add feature.js
git commit -m "feat: Add authentication module" \
  -m "See inline documentation for architecture details"
```

## Validation Checklist

Before proceeding to the next module, ensure you can:

- ✓ Understand different collaboration models
- ✓ Create effective pull requests
- ✓ Perform code reviews
- ✓ Handle concurrent development
- ✓ Coordinate releases
- ✓ Resolve team conflicts
- ✓ Manage dependencies between features
- ✓ Follow semantic versioning
- ✓ Maintain changelogs
- ✓ Work effectively in distributed teams

## Quick Reference

```bash
# Pull Requests
git checkout -b feature/name
# Make changes
git push -u origin feature/name
# Create PR on GitHub

# Code Review
git fetch origin pull/ID/head:pr-ID
git checkout pr-ID
# Review and test

# Update PR
git checkout feature/name
git rebase origin/main
git push --force-with-lease

# Release
git checkout -b release/vX.Y.Z
# Prepare release
git tag vX.Y.Z
git push --tags
```

## Next Steps

Once you've completed all exercises in this module, proceed to:
- **11-pull-requests**: Deep dive into pull request workflows

## Resources

- GitHub Flow: https://guides.github.com/introduction/flow/
- Atlassian Git Workflows: https://www.atlassian.com/git/tutorials/comparing-workflows
- Semantic Versioning: https://semver.org/

---

**Completion Time**: 3-4 hours  
**Difficulty Level**: Advanced  
**Prerequisites**: Modules 01-09 completed
