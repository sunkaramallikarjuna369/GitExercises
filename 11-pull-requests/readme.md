# Pull Requests - Mastering the PR Workflow

## Overview
This module provides a deep dive into pull requests (PRs), covering creation, review, management, and best practices for effective code collaboration.

## Learning Objectives
- Create well-structured pull requests
- Write effective PR descriptions
- Review pull requests thoroughly
- Manage PR lifecycle
- Handle PR feedback and iterations
- Use PR templates and automation

## Prerequisites
- Completed Modules 01-10
- Understanding of collaboration workflows
- Familiarity with remote repositories

## Understanding Pull Requests

### What is a Pull Request?

A pull request is a request to merge changes from one branch into another, enabling code review and discussion before integration.

### Exercise 1: Anatomy of a Good PR

```bash
# Create feature branch
git checkout -b feature/user-authentication

# Implement feature with clear commits
echo "Auth module" > auth.js
git add auth.js
git commit -m "feat: Add authentication module"

echo "Auth tests" > auth.test.js
git add auth.test.js
git commit -m "test: Add authentication tests"

echo "Auth docs" > auth.md
git add auth.md
git commit -m "docs: Add authentication documentation"

# Push to remote
git push -u origin feature/user-authentication

# Create PR with comprehensive description:
# Title: feat: Add user authentication system
#
# Description:
# ## Summary
# Implements JWT-based authentication with refresh tokens
#
# ## Changes
# - Add authentication module with login/logout
# - Implement JWT token generation and validation
# - Add refresh token mechanism
# - Include comprehensive unit tests
# - Add API documentation
#
# ## Testing
# 1. Run `npm test` to verify all tests pass
# 2. Test login: POST /api/auth/login
# 3. Test token refresh: POST /api/auth/refresh
#
# ## Screenshots
# [Include relevant screenshots]
#
# ## Related Issues
# Closes #123
# Related to #456
#
# ## Checklist
# - [x] Tests added and passing
# - [x] Documentation updated
# - [x] No breaking changes
# - [x] Follows code style guidelines
```

### Exercise 2: PR Size Best Practices

```bash
# Bad: Large PR with multiple features
git checkout -b feature/everything
echo "Feature 1" > feature1.js
echo "Feature 2" > feature2.js
echo "Feature 3" > feature3.js
echo "Refactor" > refactor.js
echo "Bug fix" > bugfix.js
git add .
git commit -m "Add everything"
# This is hard to review!

# Good: Small, focused PRs
git checkout main

# PR 1: Single feature
git checkout -b feature/feature-1
echo "Feature 1" > feature1.js
git add feature1.js
git commit -m "feat: Add feature 1"
git push -u origin feature/feature-1
# Create PR

# PR 2: Another feature
git checkout main
git checkout -b feature/feature-2
echo "Feature 2" > feature2.js
git add feature2.js
git commit -m "feat: Add feature 2"
git push -u origin feature/feature-2
# Create PR

# Guideline: ~200-400 lines changed per PR
```

## Creating Pull Requests

### Exercise 3: PR Title Conventions

```bash
# Follow conventional commits format

# Features
# feat: Add user profile page
# feat(auth): Implement OAuth2 login

# Bug fixes
# fix: Resolve memory leak in data processor
# fix(api): Correct validation error handling

# Documentation
# docs: Update API documentation
# docs(readme): Add installation instructions

# Refactoring
# refactor: Extract validation logic
# refactor(utils): Simplify date formatting

# Tests
# test: Add integration tests for auth
# test(api): Increase coverage for endpoints

# Chores
# chore: Update dependencies
# chore(ci): Configure GitHub Actions

# Performance
# perf: Optimize database queries
# perf(render): Reduce component re-renders
```

### Exercise 4: PR Description Template

```bash
# Create PR template
mkdir -p .github
cat > .github/pull_request_template.md << 'EOF'
## Description
<!-- Provide a brief description of the changes -->

## Type of Change
- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature (non-breaking change which adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation update
- [ ] Refactoring (no functional changes)
- [ ] Performance improvement
- [ ] Test update

## Related Issues
<!-- Link to related issues -->
Closes #
Related to #

## Changes Made
<!-- List the main changes -->
- 
- 
- 

## Testing Performed
<!-- Describe the testing you've done -->
- [ ] Unit tests added/updated
- [ ] Integration tests added/updated
- [ ] Manual testing performed
- [ ] All tests passing locally

### Test Instructions
1. 
2. 
3. 

## Screenshots/Videos
<!-- If applicable, add screenshots or videos -->

## Checklist
- [ ] My code follows the project's style guidelines
- [ ] I have performed a self-review of my code
- [ ] I have commented my code, particularly in hard-to-understand areas
- [ ] I have made corresponding changes to the documentation
- [ ] My changes generate no new warnings
- [ ] I have added tests that prove my fix is effective or that my feature works
- [ ] New and existing unit tests pass locally with my changes
- [ ] Any dependent changes have been merged and published

## Additional Notes
<!-- Any additional information -->
EOF

git add .github/pull_request_template.md
git commit -m "chore: Add PR template"
git push origin main
```

### Exercise 5: Draft Pull Requests

```bash
# Create work-in-progress branch
git checkout -b feature/experimental-feature

# Early implementation
echo "WIP implementation" > experimental.js
git add experimental.js
git commit -m "WIP: Initial experimental feature"
git push -u origin feature/experimental-feature

# Create draft PR on GitHub
# Title: [WIP] feat: Experimental feature
# Or mark as "Draft" in GitHub UI

# Continue development
echo "More implementation" >> experimental.js
git add experimental.js
git commit -m "feat: Continue experimental feature"
git push origin feature/experimental-feature

# When ready for review
# Remove [WIP] from title
# Mark as "Ready for review" in GitHub UI
```

## Reviewing Pull Requests

### Exercise 6: Effective Code Review

```bash
# Checkout PR locally for testing
git fetch origin pull/123/head:pr-123
git checkout pr-123

# Review changes
git log main..pr-123 --oneline
git diff main...pr-123

# Check specific files
git diff main...pr-123 -- path/to/file.js

# Run tests
npm test
npm run lint
npm run build

# Test functionality manually
npm start
# Test the feature

# Review checklist:
# - Code quality and readability
# - Test coverage
# - Performance implications
# - Security concerns
# - Documentation
# - Breaking changes
# - Edge cases handled
```

### Exercise 7: Providing Review Comments

```bash
# Good review comments:

# 1. Be specific
# "Consider using Array.map() instead of forEach for better readability"

# 2. Explain why
# "This could cause a memory leak because the event listener is never removed"

# 3. Ask questions
# "What happens if userId is null here?"

# 4. Suggest alternatives
# "Instead of nested if statements, consider using early returns"

# 5. Reference standards
# "This doesn't follow our naming convention (camelCase for functions)"

# 6. Praise good work
# "Great test coverage! This will help prevent regressions"

# 7. Use code suggestions (GitHub feature)
# ```suggestion
# const result = items.map(item => item.value);
# ```

# 8. Categorize feedback
# - Blocking: Must be fixed before merge
# - Non-blocking: Nice to have
# - Question: Seeking clarification
```

### Exercise 8: Review States

```bash
# Comment: General feedback without approval
# - Use for questions or minor suggestions
# - Doesn't block merge

# Approve: Changes look good
# - Code meets standards
# - Tests pass
# - Ready to merge

# Request Changes: Issues must be addressed
# - Blocking issues found
# - Must be fixed before merge
# - Re-review required

# Example workflow:
# 1. Initial review: Request Changes
#    "Please add error handling for null values"
#
# 2. Author updates code
#
# 3. Re-review: Approve
#    "LGTM! Thanks for addressing the feedback"
```

## Managing PR Lifecycle

### Exercise 9: Updating PRs Based on Feedback

```bash
# PR created
git checkout feature/my-feature

# Feedback received: "Add error handling"
echo "// Added error handling" >> code.js
git add code.js
git commit -m "fix: Add error handling as requested"
git push origin feature/my-feature

# Feedback: "Extract this into a function"
echo "// Extracted function" >> code.js
git add code.js
git commit -m "refactor: Extract logic into separate function"
git push origin feature/my-feature

# Clean up commits before merge (optional)
git rebase -i main
# Squash fixup commits
git push --force-with-lease origin feature/my-feature
```

### Exercise 10: Keeping PR Up to Date

```bash
# Main branch has progressed
git checkout feature/my-feature
git fetch origin

# Option 1: Merge main into feature
git merge origin/main
git push origin feature/my-feature

# Option 2: Rebase onto main (cleaner history)
git rebase origin/main
# Resolve any conflicts
git push --force-with-lease origin feature/my-feature

# Option 3: Auto-update via GitHub
# Enable "Update branch" button in GitHub settings
```

### Exercise 11: Handling Merge Conflicts in PRs

```bash
# PR has conflicts with main
git checkout feature/my-feature
git fetch origin
git merge origin/main

# Conflicts occur
git status

# Resolve conflicts
# Edit conflicted files
git add .
git commit -m "Merge main and resolve conflicts"
git push origin feature/my-feature

# Or use rebase
git fetch origin
git rebase origin/main
# Resolve conflicts
git add .
git rebase --continue
git push --force-with-lease origin feature/my-feature
```

### Exercise 12: Closing PRs

```bash
# Merge PR (via GitHub UI or CLI)
# Options:
# 1. Create merge commit (preserves history)
# 2. Squash and merge (single commit)
# 3. Rebase and merge (linear history)

# After merge, clean up
git checkout main
git pull origin main
git branch -d feature/my-feature
git push origin --delete feature/my-feature

# If PR is obsolete, close without merging
# Comment explaining why
# Close via GitHub UI
```

## Advanced PR Techniques

### Exercise 13: Stacked PRs

```bash
# PR 1: Base feature
git checkout -b feature/base
echo "Base feature" > base.js
git add base.js
git commit -m "feat: Add base feature"
git push -u origin feature/base
# Create PR #1: feature/base -> main

# PR 2: Builds on PR 1
git checkout -b feature/dependent feature/base
echo "Dependent feature" > dependent.js
git add dependent.js
git commit -m "feat: Add dependent feature"
git push -u origin feature/dependent
# Create PR #2: feature/dependent -> feature/base

# When PR #1 merges:
git checkout feature/dependent
git rebase origin/main
# Update PR #2 to target main
git push --force-with-lease origin feature/dependent
```

### Exercise 14: PR with Multiple Commits

```bash
# Create feature with logical commits
git checkout -b feature/user-dashboard

# Commit 1: Setup
echo "Dashboard component" > dashboard.js
git add dashboard.js
git commit -m "feat: Add dashboard component structure"

# Commit 2: Functionality
echo "// Add data fetching" >> dashboard.js
git add dashboard.js
git commit -m "feat: Implement dashboard data fetching"

# Commit 3: Styling
echo "Dashboard styles" > dashboard.css
git add dashboard.css
git commit -m "feat: Add dashboard styling"

# Commit 4: Tests
echo "Dashboard tests" > dashboard.test.js
git add dashboard.test.js
git commit -m "test: Add dashboard tests"

# Push all commits
git push -u origin feature/user-dashboard

# Each commit tells a story
# Reviewer can understand progression
```

### Exercise 15: Squashing Commits

```bash
# Feature with messy commits
git checkout -b feature/messy
echo "v1" > file.js
git add file.js
git commit -m "WIP"

echo "v2" > file.js
git add file.js
git commit -m "More work"

echo "v3" > file.js
git add file.js
git commit -m "Fix typo"

echo "v4" > file.js
git add file.js
git commit -m "Actually done"

# Squash before creating PR
git rebase -i HEAD~4
# Change all but first to 'squash'
# Edit commit message to:
# "feat: Add feature implementation"

git push -u origin feature/messy

# Or squash when merging via GitHub UI
```

### Exercise 16: PR Labels and Milestones

```bash
# Use labels to categorize PRs
# - bug: Bug fixes
# - feature: New features
# - documentation: Documentation updates
# - performance: Performance improvements
# - breaking-change: Breaking changes
# - needs-review: Awaiting review
# - work-in-progress: Not ready for review
# - ready-to-merge: Approved and ready

# Use milestones to track releases
# - v1.0.0: PRs for version 1.0.0
# - v1.1.0: PRs for version 1.1.0
# - Q1-2024: PRs for Q1 release

# Assign PRs to team members
# - Assignee: Person responsible for PR
# - Reviewers: People who should review

# Link PRs to projects
# - Track progress on project boards
```

## PR Automation

### Exercise 17: GitHub Actions for PRs

```bash
# Create CI workflow
mkdir -p .github/workflows
cat > .github/workflows/pr-checks.yml << 'EOF'
name: PR Checks

on:
  pull_request:
    branches: [ main, develop ]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      - name: Install dependencies
        run: npm ci
      - name: Run tests
        run: npm test
      - name: Run linter
        run: npm run lint
      - name: Build
        run: npm run build

  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Run security audit
        run: npm audit

  size-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Check bundle size
        run: npm run size-check
EOF

git add .github/workflows/pr-checks.yml
git commit -m "ci: Add PR checks workflow"
git push origin main
```

### Exercise 18: Auto-assign Reviewers

```bash
# Create CODEOWNERS file
cat > .github/CODEOWNERS << 'EOF'
# Default owners for everything
* @team-leads

# Frontend code
/src/components/ @frontend-team
/src/styles/ @frontend-team

# Backend code
/src/api/ @backend-team
/src/database/ @backend-team

# DevOps
/.github/ @devops-team
/docker/ @devops-team

# Documentation
/docs/ @tech-writers
*.md @tech-writers

# Specific files
package.json @team-leads
tsconfig.json @team-leads
EOF

git add .github/CODEOWNERS
git commit -m "chore: Add CODEOWNERS file"
git push origin main

# Now PRs automatically request reviews from code owners
```

### Exercise 19: PR Templates for Different Types

```bash
# Create multiple PR templates
mkdir -p .github/PULL_REQUEST_TEMPLATE

# Bug fix template
cat > .github/PULL_REQUEST_TEMPLATE/bug_fix.md << 'EOF'
## Bug Description
<!-- Describe the bug being fixed -->

## Root Cause
<!-- Explain what caused the bug -->

## Solution
<!-- Describe how you fixed it -->

## Testing
- [ ] Added regression test
- [ ] Verified fix works
- [ ] Tested edge cases

## Related Issues
Fixes #
EOF

# Feature template
cat > .github/PULL_REQUEST_TEMPLATE/feature.md << 'EOF'
## Feature Description
<!-- Describe the new feature -->

## Implementation Details
<!-- Technical details -->

## Testing
- [ ] Unit tests added
- [ ] Integration tests added
- [ ] Manual testing completed

## Documentation
- [ ] API docs updated
- [ ] User docs updated
- [ ] README updated

## Related Issues
Closes #
EOF

# Refactoring template
cat > .github/PULL_REQUEST_TEMPLATE/refactor.md << 'EOF'
## Refactoring Goal
<!-- What are you improving? -->

## Changes Made
<!-- List the changes -->

## Testing
- [ ] All existing tests pass
- [ ] No functional changes
- [ ] Performance verified

## Related Issues
Related to #
EOF

git add .github/PULL_REQUEST_TEMPLATE/
git commit -m "chore: Add PR templates"
git push origin main
```

### Exercise 20: Automated PR Comments

```bash
# Create workflow to comment on PRs
cat > .github/workflows/pr-comment.yml << 'EOF'
name: PR Comment

on:
  pull_request:
    types: [opened]

jobs:
  comment:
    runs-on: ubuntu-latest
    steps:
      - name: Comment on PR
        uses: actions/github-script@v6
        with:
          script: |
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: '👋 Thanks for opening this PR! Please ensure:\n\n- [ ] Tests are added\n- [ ] Documentation is updated\n- [ ] Changelog is updated\n\nA maintainer will review your PR soon!'
            })
EOF

git add .github/workflows/pr-comment.yml
git commit -m "ci: Add automated PR comment"
git push origin main
```

## PR Best Practices

### Best Practices Summary

1. **Keep PRs small**: 200-400 lines changed
2. **Write clear titles**: Use conventional commits
3. **Provide context**: Detailed descriptions
4. **Self-review first**: Check your own code
5. **Add tests**: Prove your changes work
6. **Update documentation**: Keep docs in sync
7. **Respond promptly**: Address feedback quickly
8. **Be respectful**: Professional communication
9. **Link issues**: Connect PRs to issues
10. **Clean up after merge**: Delete branches

### Common PR Mistakes to Avoid

1. **Too large**: Hard to review
2. **Vague description**: Unclear purpose
3. **No tests**: Can't verify functionality
4. **Mixing concerns**: Multiple unrelated changes
5. **Ignoring feedback**: Not addressing comments
6. **Force pushing carelessly**: Losing work
7. **Not updating**: Falling behind main
8. **Poor commit messages**: Unclear history
9. **Breaking changes without notice**: Surprises team
10. **No documentation**: Others can't understand

## Validation Checklist

Before proceeding to the next module, ensure you can:

- ✓ Create well-structured pull requests
- ✓ Write effective PR descriptions
- ✓ Use PR templates
- ✓ Review pull requests thoroughly
- ✓ Provide constructive feedback
- ✓ Handle PR feedback and iterations
- ✓ Keep PRs up to date with main
- ✓ Resolve conflicts in PRs
- ✓ Use PR labels and milestones
- ✓ Set up PR automation
- ✓ Follow PR best practices

## Quick Reference

```bash
# Create PR
git checkout -b feature/name
# Make changes
git push -u origin feature/name
# Create PR on GitHub

# Review PR locally
git fetch origin pull/ID/head:pr-ID
git checkout pr-ID

# Update PR
git checkout feature/name
# Make changes
git push origin feature/name

# Keep PR updated
git fetch origin
git rebase origin/main
git push --force-with-lease

# After merge
git checkout main
git pull origin main
git branch -d feature/name
git push origin --delete feature/name
```

## Next Steps

Once you've completed all exercises in this module, proceed to:
- **12-git-stash**: Learn to temporarily save changes

## Resources

- GitHub PR Documentation: https://docs.github.com/en/pull-requests
- Code Review Best Practices: https://google.github.io/eng-practices/review/
- Conventional Commits: https://www.conventionalcommits.org/

---

**Completion Time**: 3-4 hours  
**Difficulty Level**: Intermediate to Advanced  
**Prerequisites**: Modules 01-10 completed
