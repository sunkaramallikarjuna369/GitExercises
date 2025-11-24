# Git Workflows - Complete Workflow Patterns

## Overview
This module covers complete Git workflow patterns used in enterprise environments, including GitFlow, GitHub Flow, GitLab Flow, and trunk-based development.

## Learning Objectives
- Understand different workflow models
- Implement GitFlow workflow
- Use GitHub Flow effectively
- Apply GitLab Flow patterns
- Practice trunk-based development
- Choose appropriate workflow for projects

## Prerequisites
- Completed Modules 01-18
- Understanding of branching and merging
- Familiarity with collaboration workflows
- Experience with pull requests

## Understanding Workflow Models

### Workflow Selection Criteria

Different workflows suit different team sizes, release cycles, and project types.

### Exercise 1: Workflow Comparison

```bash
# GitFlow: Feature branches, release branches, hotfixes
# - Best for: Scheduled releases, multiple versions
# - Branches: main, develop, feature/*, release/*, hotfix/*

# GitHub Flow: Simple, continuous deployment
# - Best for: Continuous deployment, web apps
# - Branches: main, feature/*

# GitLab Flow: Environment branches
# - Best for: Multiple environments, staged deployments
# - Branches: main, production, staging, feature/*

# Trunk-Based: Short-lived branches, frequent integration
# - Best for: High-velocity teams, CI/CD
# - Branches: main, short-lived feature branches
```

## GitFlow Workflow

### Exercise 2: GitFlow Setup

```bash
# Initialize repository
mkdir gitflow-demo
cd gitflow-demo
git init

# Create main branch
echo "# Project" > README.md
git add README.md
git commit -m "Initial commit"

# Create develop branch
git checkout -b develop
echo "Development" >> README.md
git add README.md
git commit -m "Initialize develop branch"

# Push both branches
git push origin main develop

# Set develop as default branch for development
git checkout develop
```

### Exercise 3: Feature Branch Workflow

```bash
# Start new feature from develop
git checkout develop
git pull origin develop
git checkout -b feature/user-authentication

# Develop feature
echo "Authentication module" > auth.js
git add auth.js
git commit -m "feat: add authentication module"

echo "Login function" >> auth.js
git add auth.js
git commit -m "feat: implement login"

echo "Logout function" >> auth.js
git add auth.js
git commit -m "feat: implement logout"

# Push feature branch
git push origin feature/user-authentication

# Create pull request to develop
# After review and approval, merge to develop
git checkout develop
git merge --no-ff feature/user-authentication -m "Merge feature/user-authentication"
git push origin develop

# Delete feature branch
git branch -d feature/user-authentication
git push origin --delete feature/user-authentication
```

### Exercise 4: Release Branch Workflow

```bash
# Prepare release from develop
git checkout develop
git pull origin develop
git checkout -b release/v1.0.0

# Update version
echo "1.0.0" > VERSION
git add VERSION
git commit -m "chore: bump version to 1.0.0"

# Update changelog
cat >> CHANGELOG.md << EOF
## [1.0.0] - $(date +%Y-%m-%d)
### Added
- User authentication
- Dashboard
- Settings page

### Fixed
- Login bug
- Performance issues
EOF
git add CHANGELOG.md
git commit -m "docs: update changelog for v1.0.0"

# Bug fixes only on release branch
echo "Fix" >> bugfix.js
git add bugfix.js
git commit -m "fix: resolve release blocker"

# Merge to main
git checkout main
git merge --no-ff release/v1.0.0 -m "Release v1.0.0"
git tag -a v1.0.0 -m "Release version 1.0.0"
git push origin main --tags

# Merge back to develop
git checkout develop
git merge --no-ff release/v1.0.0 -m "Merge release v1.0.0 back to develop"
git push origin develop

# Delete release branch
git branch -d release/v1.0.0
git push origin --delete release/v1.0.0
```

### Exercise 5: Hotfix Workflow

```bash
# Critical bug in production
git checkout main
git pull origin main
git checkout -b hotfix/v1.0.1

# Fix bug
echo "Critical fix" > hotfix.js
git add hotfix.js
git commit -m "fix: resolve critical security issue"

# Update version
echo "1.0.1" > VERSION
git add VERSION
git commit -m "chore: bump version to 1.0.1"

# Merge to main
git checkout main
git merge --no-ff hotfix/v1.0.1 -m "Hotfix v1.0.1"
git tag -a v1.0.1 -m "Hotfix version 1.0.1"
git push origin main --tags

# Merge to develop
git checkout develop
git merge --no-ff hotfix/v1.0.1 -m "Merge hotfix v1.0.1 to develop"
git push origin develop

# Delete hotfix branch
git branch -d hotfix/v1.0.1
git push origin --delete hotfix/v1.0.1
```

## GitHub Flow

### Exercise 6: GitHub Flow Setup

```bash
# Initialize repository
mkdir github-flow-demo
cd github-flow-demo
git init

# Create main branch
echo "# Project" > README.md
git add README.md
git commit -m "Initial commit"
git push origin main

# Main branch is always deployable
# All work happens in feature branches
```

### Exercise 7: GitHub Flow Feature Development

```bash
# Create feature branch from main
git checkout main
git pull origin main
git checkout -b feature/add-user-profile

# Develop feature with frequent commits
echo "Profile page" > profile.html
git add profile.html
git commit -m "feat: add profile page"

echo "Profile styles" > profile.css
git add profile.css
git commit -m "style: add profile styles"

echo "Profile logic" > profile.js
git add profile.js
git commit -m "feat: add profile logic"

# Push frequently
git push origin feature/add-user-profile

# Create pull request to main
# CI runs tests automatically
# Team reviews code
# After approval, merge to main
git checkout main
git merge --no-ff feature/add-user-profile
git push origin main

# Deploy immediately after merge
# Delete feature branch
git branch -d feature/add-user-profile
git push origin --delete feature/add-user-profile
```

### Exercise 8: GitHub Flow with Continuous Deployment

```bash
# Feature development
git checkout -b feature/new-dashboard

# Develop with tests
echo "Dashboard" > dashboard.js
echo "Tests" > dashboard.test.js
git add dashboard.js dashboard.test.js
git commit -m "feat: add dashboard with tests"

# Push and create PR
git push origin feature/new-dashboard

# CI pipeline runs:
# 1. Lint checks
# 2. Unit tests
# 3. Integration tests
# 4. Build verification

# After PR approval and merge to main:
# 1. CI runs again
# 2. Builds production assets
# 3. Deploys to production automatically
# 4. Runs smoke tests

# Rollback if issues detected
git revert HEAD
git push origin main
# Triggers automatic redeployment
```

## GitLab Flow

### Exercise 9: GitLab Flow with Environment Branches

```bash
# Initialize repository
mkdir gitlab-flow-demo
cd gitlab-flow-demo
git init

# Create main branch (development)
echo "# Project" > README.md
git add README.md
git commit -m "Initial commit"
git push origin main

# Create staging branch
git checkout -b staging
git push origin staging

# Create production branch
git checkout -b production
git push origin production

# Development happens on main
git checkout main
```

### Exercise 10: GitLab Flow Feature to Production

```bash
# Develop feature on main
git checkout main
git checkout -b feature/new-feature

echo "Feature" > feature.js
git add feature.js
git commit -m "feat: add new feature"

# Merge to main
git checkout main
git merge --no-ff feature/new-feature
git push origin main

# Deploy to staging
git checkout staging
git merge --no-ff main
git push origin staging
# Triggers staging deployment

# Test on staging
# If tests pass, promote to production
git checkout production
git merge --no-ff staging
git push origin production
# Triggers production deployment

# Tag production release
git tag -a v1.0.0 -m "Release v1.0.0"
git push origin v1.0.0
```

### Exercise 11: GitLab Flow Hotfix

```bash
# Hotfix from production
git checkout production
git checkout -b hotfix/critical-fix

echo "Fix" > fix.js
git add fix.js
git commit -m "fix: critical issue"

# Merge to production
git checkout production
git merge --no-ff hotfix/critical-fix
git push origin production
git tag -a v1.0.1 -m "Hotfix v1.0.1"
git push origin v1.0.1

# Merge back to staging
git checkout staging
git merge --no-ff production
git push origin staging

# Merge back to main
git checkout main
git merge --no-ff staging
git push origin main

# Delete hotfix branch
git branch -d hotfix/critical-fix
```

## Trunk-Based Development

### Exercise 12: Trunk-Based Setup

```bash
# Initialize repository
mkdir trunk-based-demo
cd trunk-based-demo
git init

# Create main/trunk branch
echo "# Project" > README.md
git add README.md
git commit -m "Initial commit"
git push origin main

# All developers work on main or very short-lived branches
# Feature flags used for incomplete features
```

### Exercise 13: Short-Lived Feature Branches

```bash
# Create short-lived branch (< 1 day)
git checkout main
git pull origin main
git checkout -b feature/quick-fix

# Make small, focused change
echo "Quick fix" > fix.js
git add fix.js
git commit -m "feat: quick improvement"

# Immediately create PR and merge
git push origin feature/quick-fix
# PR reviewed and merged within hours

git checkout main
git merge --no-ff feature/quick-fix
git push origin main

# Delete branch immediately
git branch -d feature/quick-fix
git push origin --delete feature/quick-fix
```

### Exercise 14: Feature Flags

```bash
# Develop incomplete feature on main with feature flag
git checkout main

# Add feature behind flag
cat > feature.js << 'EOF'
const FEATURE_FLAGS = {
  newDashboard: false  // Not ready yet
};

function renderDashboard() {
  if (FEATURE_FLAGS.newDashboard) {
    return renderNewDashboard();
  }
  return renderOldDashboard();
}
EOF

git add feature.js
git commit -m "feat: add new dashboard (behind feature flag)"
git push origin main

# Continue development
cat >> feature.js << 'EOF'

function renderNewDashboard() {
  // New implementation
  return "New Dashboard";
}
EOF

git add feature.js
git commit -m "feat: implement new dashboard"
git push origin main

# Enable when ready
sed -i 's/newDashboard: false/newDashboard: true/' feature.js
git add feature.js
git commit -m "feat: enable new dashboard"
git push origin main
```

### Exercise 15: Continuous Integration in Trunk-Based

```bash
# Every commit to main triggers CI
git checkout main

# Make change
echo "Change" > file.js
git add file.js
git commit -m "feat: add change"
git push origin main

# CI pipeline runs:
# 1. Fast unit tests (< 10 minutes)
# 2. Build verification
# 3. Deploy to staging
# 4. Automated tests on staging
# 5. Deploy to production if all pass

# If CI fails, fix immediately (< 10 minutes)
echo "Fix" >> file.js
git add file.js
git commit -m "fix: resolve CI failure"
git push origin main
```

## Workflow Best Practices

### Exercise 16: Branch Protection Rules

```bash
# Configure branch protection (via GitHub/GitLab UI or API)

# For main branch:
# - Require pull request reviews (2 approvals)
# - Require status checks to pass
# - Require branches to be up to date
# - Require signed commits
# - Restrict who can push
# - Require linear history

# For develop branch (GitFlow):
# - Require pull request reviews (1 approval)
# - Require status checks to pass
# - Allow force pushes by admins only

# For production branch (GitLab Flow):
# - Require pull request reviews (3 approvals)
# - Require all status checks
# - No force pushes allowed
# - Require deployment approval
```

### Exercise 17: Commit Message Conventions

```bash
# Use conventional commits
# Format: <type>(<scope>): <subject>

# Types:
# feat: New feature
# fix: Bug fix
# docs: Documentation
# style: Formatting
# refactor: Code restructuring
# test: Adding tests
# chore: Maintenance

# Examples:
git commit -m "feat(auth): add OAuth login"
git commit -m "fix(api): resolve timeout issue"
git commit -m "docs(readme): update installation steps"
git commit -m "refactor(database): optimize queries"
git commit -m "test(auth): add login tests"
git commit -m "chore(deps): update dependencies"

# Breaking changes:
git commit -m "feat(api)!: redesign REST endpoints

BREAKING CHANGE: API endpoints now use /v2/ prefix"
```

### Exercise 18: Code Review Workflow

```bash
# Create feature branch
git checkout -b feature/new-api

# Develop with atomic commits
echo "API endpoint" > api.js
git add api.js
git commit -m "feat: add API endpoint"

echo "Tests" > api.test.js
git add api.test.js
git commit -m "test: add API tests"

echo "Documentation" > api.md
git add api.md
git commit -m "docs: document API"

# Push and create PR
git push origin feature/new-api

# PR checklist:
# - Description explains what and why
# - Tests included and passing
# - Documentation updated
# - No merge conflicts
# - Follows code style
# - Reviewed by 2+ team members

# Address review feedback
echo "Improvement" >> api.js
git add api.js
git commit -m "refactor: address review feedback"
git push origin feature/new-api

# After approval, squash and merge
git checkout main
git merge --squash feature/new-api
git commit -m "feat: add new API endpoint (#123)"
git push origin main
```

## Advanced Workflow Patterns

### Exercise 19: Release Train Model

```bash
# Regular release schedule (e.g., every 2 weeks)

# Week 1: Development
git checkout develop
git checkout -b feature/feature-a
# Develop feature A
git checkout develop
git merge feature/feature-a

git checkout -b feature/feature-b
# Develop feature B
git checkout develop
git merge feature/feature-b

# Week 2: Release preparation
git checkout -b release/2024.11.1
# Bug fixes only
# Testing and QA

# Release day
git checkout main
git merge release/2024.11.1
git tag v2024.11.1
git push origin main --tags

# Start next cycle
git checkout develop
git merge release/2024.11.1
```

### Exercise 20: Microservices Workflow

```bash
# Each microservice has own repository

# Service A repository
mkdir service-a
cd service-a
git init
git remote add origin https://github.com/company/service-a.git

# Independent development
git checkout -b feature/new-endpoint
# Develop and deploy independently

# Service B repository
cd ../service-b
git init
git remote add origin https://github.com/company/service-b.git

# Can deploy without affecting Service A
git checkout -b feature/new-feature
# Develop and deploy independently

# Shared libraries as submodules or packages
git submodule add https://github.com/company/shared-lib.git lib/shared
```

### Exercise 21: Monorepo Workflow

```bash
# Single repository for multiple projects
mkdir monorepo
cd monorepo
git init

# Structure
mkdir -p packages/service-a
mkdir -p packages/service-b
mkdir -p packages/shared

# Develop across packages
git checkout -b feature/cross-service-feature

# Change in service-a
echo "Feature" > packages/service-a/feature.js
git add packages/service-a/feature.js
git commit -m "feat(service-a): add feature"

# Change in shared
echo "Shared" > packages/shared/util.js
git add packages/shared/util.js
git commit -m "feat(shared): add utility"

# Change in service-b
echo "Integration" > packages/service-b/integration.js
git add packages/service-b/integration.js
git commit -m "feat(service-b): integrate feature"

# Single PR for coordinated changes
git push origin feature/cross-service-feature
```

## Workflow Selection Guide

### Exercise 22: Choosing the Right Workflow

```bash
# GitFlow - Use when:
# - Scheduled releases (monthly, quarterly)
# - Multiple versions in production
# - Large team (10+ developers)
# - Complex release process
# - Need release branches for testing

# GitHub Flow - Use when:
# - Continuous deployment
# - Single production version
# - Small to medium team
# - Fast-moving web applications
# - Simple release process

# GitLab Flow - Use when:
# - Multiple environments (dev, staging, prod)
# - Staged deployments
# - Need environment-specific branches
# - Gradual rollout required

# Trunk-Based - Use when:
# - High-velocity team
# - Strong CI/CD pipeline
# - Mature testing practices
# - Feature flags available
# - Quick feedback loops
```

### Exercise 23: Hybrid Workflows

```bash
# Combine elements from different workflows

# Example: GitFlow + Feature Flags
# - Use GitFlow structure
# - Deploy incomplete features behind flags
# - Faster integration, safer releases

# Example: GitHub Flow + Environment Branches
# - Simple feature branches
# - Promote through environments
# - Continuous deployment with safety

# Example: Trunk-Based + Release Branches
# - Develop on trunk
# - Create release branch for stabilization
# - Hotfixes to both trunk and release
```

## Validation Checklist

Before proceeding to the next module, ensure you can:

- ✓ Understand different workflow models
- ✓ Implement GitFlow workflow
- ✓ Use GitHub Flow effectively
- ✓ Apply GitLab Flow patterns
- ✓ Practice trunk-based development
- ✓ Create and manage feature branches
- ✓ Handle release branches
- ✓ Implement hotfix workflows
- ✓ Use feature flags
- ✓ Choose appropriate workflow
- ✓ Configure branch protection
- ✓ Follow commit conventions

## Quick Reference

```bash
# GitFlow
git checkout -b feature/name develop
git checkout -b release/x.y.z develop
git checkout -b hotfix/x.y.z main

# GitHub Flow
git checkout -b feature/name main
# Merge to main after PR approval

# GitLab Flow
git checkout -b feature/name main
# Merge: main → staging → production

# Trunk-Based
git checkout -b feature/name main
# Merge within 1 day

# Common commands
git merge --no-ff branch-name
git tag -a v1.0.0 -m "Release"
git push origin main --tags
```

## Next Steps

Once you've completed all exercises in this module, proceed to:
- **20-advanced-merging**: Learn advanced merge strategies

## Resources

- GitFlow: https://nvie.com/posts/a-successful-git-branching-model/
- GitHub Flow: https://guides.github.com/introduction/flow/
- GitLab Flow: https://docs.gitlab.com/ee/topics/gitlab_flow.html
- Trunk-Based Development: https://trunkbaseddevelopment.com/

---

**Completion Time**: 3-4 hours  
**Difficulty Level**: Advanced  
**Prerequisites**: Modules 01-18 completed
