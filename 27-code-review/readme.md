# Code Review - Best Practices for Git-Based Code Reviews

## Overview
This module covers code review best practices using Git, including pull request workflows, review techniques, automation, and fostering a healthy review culture.

## Learning Objectives
- Understand code review importance
- Create effective pull requests
- Conduct thorough code reviews
- Use review tools effectively
- Automate review processes
- Build positive review culture

## Prerequisites
- Completed Modules 01-26
- Understanding of Git workflows
- Experience with pull requests
- Familiarity with collaboration

## Understanding Code Review

### Exercise 1: Why Code Review Matters

```bash
# Benefits of code review:
# 1. Catch bugs early
# 2. Share knowledge
# 3. Maintain code quality
# 4. Ensure consistency
# 5. Mentor team members
# 6. Reduce technical debt

# Code review metrics to track:
# - Time to first review
# - Review cycle time
# - Number of review rounds
# - Defects found in review
# - Defects found in production
```

### Exercise 2: Review Workflow

```bash
# Standard review workflow:

# 1. Developer creates feature branch
git checkout -b feature/new-feature

# 2. Develop and commit
echo "Feature code" > feature.js
git add feature.js
git commit -m "feat: add new feature"

# 3. Push and create PR
git push origin feature/new-feature
# Create PR via GitHub/GitLab UI

# 4. Automated checks run
# - Linting
# - Tests
# - Security scans
# - Build verification

# 5. Reviewers assigned
# - Automatic assignment
# - Manual assignment
# - CODEOWNERS file

# 6. Review process
# - Reviewers examine code
# - Leave comments
# - Request changes or approve

# 7. Developer addresses feedback
git add .
git commit -m "fix: address review feedback"
git push origin feature/new-feature

# 8. Final approval and merge
# Merge via GitHub/GitLab UI
```

## Creating Effective Pull Requests

### Exercise 3: PR Description Template

```bash
# Create PR template
mkdir -p .github
cat > .github/pull_request_template.md << 'EOF'
## Description
<!-- Describe your changes in detail -->

## Type of Change
- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature (non-breaking change which adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation update

## Related Issues
<!-- Link to related issues: Fixes #123, Closes #456 -->

## How Has This Been Tested?
<!-- Describe the tests you ran -->
- [ ] Unit tests
- [ ] Integration tests
- [ ] Manual testing

## Screenshots (if applicable)
<!-- Add screenshots to help explain your changes -->

## Checklist
- [ ] My code follows the project's style guidelines
- [ ] I have performed a self-review of my own code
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
git commit -m "docs: add PR template"
```

### Exercise 4: Small, Focused PRs

```bash
# BAD: Large PR with multiple changes
git checkout -b feature/everything
# 50 files changed, 2000+ lines
# - New feature
# - Bug fixes
# - Refactoring
# - Documentation updates

# GOOD: Small, focused PRs
git checkout -b feature/user-authentication
# 5 files changed, 150 lines
# - Only authentication feature
# - Clear scope
# - Easy to review

# Guidelines:
# - Max 400 lines changed
# - Single responsibility
# - One logical change
# - Easy to understand
```

### Exercise 5: Commit Organization

```bash
# Organize commits logically
git checkout -b feature/api-endpoint

# Commit 1: Add endpoint structure
echo "API structure" > api.js
git add api.js
git commit -m "feat: add API endpoint structure"

# Commit 2: Add validation
echo "Validation" >> api.js
git add api.js
git commit -m "feat: add request validation"

# Commit 3: Add tests
echo "Tests" > api.test.js
git add api.test.js
git commit -m "test: add API endpoint tests"

# Commit 4: Add documentation
echo "Docs" > api.md
git add api.md
git commit -m "docs: document API endpoint"

# Each commit is:
# - Atomic (complete change)
# - Logical (single purpose)
# - Testable (can be tested independently)
# - Documented (clear message)
```

## Conducting Code Reviews

### Exercise 6: Review Checklist

```bash
cat > REVIEW_CHECKLIST.md << 'EOF'
# Code Review Checklist

## Functionality
- [ ] Code does what it's supposed to do
- [ ] Edge cases are handled
- [ ] Error handling is appropriate
- [ ] No obvious bugs

## Code Quality
- [ ] Code is readable and maintainable
- [ ] No code duplication
- [ ] Functions are small and focused
- [ ] Variable names are clear
- [ ] No magic numbers or strings

## Testing
- [ ] Tests are included
- [ ] Tests cover edge cases
- [ ] Tests are meaningful
- [ ] All tests pass

## Security
- [ ] No security vulnerabilities
- [ ] Input is validated
- [ ] No sensitive data exposed
- [ ] Authentication/authorization correct

## Performance
- [ ] No obvious performance issues
- [ ] Efficient algorithms used
- [ ] Database queries optimized
- [ ] No memory leaks

## Documentation
- [ ] Code is commented where needed
- [ ] API documentation updated
- [ ] README updated if needed
- [ ] Breaking changes documented

## Style
- [ ] Follows project style guide
- [ ] Linter passes
- [ ] Consistent formatting
- [ ] No unnecessary changes
EOF

git add REVIEW_CHECKLIST.md
git commit -m "docs: add review checklist"
```

### Exercise 7: Effective Review Comments

```bash
# BAD comments:
# "This is wrong"
# "Why did you do this?"
# "This doesn't work"

# GOOD comments:
# "Consider using Array.map() here for better readability:
#  const names = users.map(u => u.name);"

# "This could cause a race condition if multiple requests
#  arrive simultaneously. Consider using a mutex or queue."

# "Great use of the factory pattern here! One suggestion:
#  we could extract the validation logic into a separate
#  function for reusability."

# Comment structure:
# 1. Be specific
# 2. Explain why
# 3. Suggest alternatives
# 4. Be constructive
# 5. Praise good code
```

### Exercise 8: Review Levels

```bash
# Level 1: Automated Review
# - Linting
# - Formatting
# - Tests
# - Security scans
# Run automatically in CI

# Level 2: Quick Review (5-10 minutes)
# - Overall structure
# - Obvious issues
# - Test coverage
# - Documentation

# Level 3: Detailed Review (30-60 minutes)
# - Logic correctness
# - Edge cases
# - Performance
# - Security
# - Maintainability

# Level 4: Deep Review (1-2 hours)
# - Architecture decisions
# - Design patterns
# - Long-term implications
# - Alternative approaches
# Reserved for critical changes
```

## Review Automation

### Exercise 9: CODEOWNERS File

```bash
# Create CODEOWNERS file
cat > .github/CODEOWNERS << 'EOF'
# Default owners for everything
* @team-leads

# Frontend code
/src/frontend/ @frontend-team
/src/components/ @frontend-team

# Backend code
/src/backend/ @backend-team
/src/api/ @backend-team

# Database migrations
/migrations/ @database-team @backend-team

# Infrastructure
/infrastructure/ @devops-team
/.github/workflows/ @devops-team

# Documentation
/docs/ @tech-writers

# Security-sensitive files
/src/auth/ @security-team
/src/encryption/ @security-team

# Specific files
package.json @team-leads
tsconfig.json @team-leads
EOF

git add .github/CODEOWNERS
git commit -m "chore: add CODEOWNERS file"
```

### Exercise 10: Automated Review Tools

```bash
# Danger.js for automated reviews
cat > dangerfile.js << 'EOF'
import { danger, warn, fail, message } from 'danger';

// PR size check
const bigPRThreshold = 400;
const additions = danger.github.pr.additions;
const deletions = danger.github.pr.deletions;
const changes = additions + deletions;

if (changes > bigPRThreshold) {
  warn(`This PR is quite large (${changes} lines). Consider breaking it into smaller PRs.`);
}

// PR description check
if (danger.github.pr.body.length < 10) {
  fail('Please provide a detailed PR description.');
}

// Test file check
const hasAppChanges = danger.git.modified_files.some(f => 
  f.includes('src/') && !f.includes('.test.')
);
const hasTestChanges = danger.git.modified_files.some(f => 
  f.includes('.test.')
);

if (hasAppChanges && !hasTestChanges) {
  warn('Consider adding tests for your changes.');
}

// Changelog check
const hasChangelog = danger.git.modified_files.includes('CHANGELOG.md');
if (!hasChangelog) {
  warn('Consider updating the CHANGELOG.md');
}

// Congratulate on good practices
if (changes < 200 && hasTestChanges) {
  message('Great job on keeping the PR small and including tests! 🎉');
}
EOF

# GitHub Actions workflow for Danger
cat > .github/workflows/danger.yml << 'EOF'
name: Danger

on: [pull_request]

jobs:
  danger:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    - uses: actions/setup-node@v3
    - run: npm install -g danger
    - run: danger ci
      env:
        GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
EOF
```

### Exercise 11: Review Reminders

```bash
# GitHub Actions for review reminders
cat > .github/workflows/review-reminder.yml << 'EOF'
name: Review Reminder

on:
  schedule:
    - cron: '0 9 * * 1-5'  # 9 AM weekdays

jobs:
  remind:
    runs-on: ubuntu-latest
    steps:
    - name: Check pending reviews
      uses: actions/github-script@v6
      with:
        script: |
          const { data: prs } = await github.rest.pulls.list({
            owner: context.repo.owner,
            repo: context.repo.repo,
            state: 'open'
          });
          
          const oldPRs = prs.filter(pr => {
            const age = Date.now() - new Date(pr.created_at);
            return age > 2 * 24 * 60 * 60 * 1000; // 2 days
          });
          
          if (oldPRs.length > 0) {
            const message = `Reminder: ${oldPRs.length} PRs waiting for review:\n` +
              oldPRs.map(pr => `- ${pr.title} (${pr.html_url})`).join('\n');
            
            // Post to Slack or send notification
            console.log(message);
          }
EOF
```

## Review Best Practices

### Exercise 12: Review Timing

```bash
# Set review SLAs
cat > .github/REVIEW_POLICY.md << 'EOF'
# Code Review Policy

## Response Times
- **First response**: Within 4 hours during business hours
- **Full review**: Within 24 hours
- **Follow-up reviews**: Within 2 hours

## Priority Levels
- **P0 (Critical)**: Review immediately (hotfixes, security)
- **P1 (High)**: Review within 4 hours (blocking work)
- **P2 (Normal)**: Review within 24 hours (regular features)
- **P3 (Low)**: Review within 48 hours (refactoring, docs)

## Review Size Guidelines
- **Small** (<100 lines): 15-30 minutes
- **Medium** (100-400 lines): 30-60 minutes
- **Large** (>400 lines): Split into smaller PRs

## Approval Requirements
- **Regular PRs**: 1 approval
- **Critical code**: 2 approvals
- **Security changes**: Security team + 1 approval
- **Infrastructure**: DevOps team + 1 approval
EOF

git add .github/REVIEW_POLICY.md
git commit -m "docs: add review policy"
```

### Exercise 13: Self-Review Process

```bash
# Self-review checklist before requesting review
cat > SELF_REVIEW.md << 'EOF'
# Self-Review Checklist

Before requesting review, complete this checklist:

## Code Quality
- [ ] Ran linter and fixed all issues
- [ ] Ran tests and all pass
- [ ] Removed debug code and console.logs
- [ ] Removed commented-out code
- [ ] No TODO comments (or tracked in issues)

## Functionality
- [ ] Tested happy path
- [ ] Tested edge cases
- [ ] Tested error scenarios
- [ ] Verified in browser/app (if applicable)

## Documentation
- [ ] Updated README if needed
- [ ] Added/updated code comments
- [ ] Updated API documentation
- [ ] Added inline documentation for complex logic

## Git Hygiene
- [ ] Commits are logical and atomic
- [ ] Commit messages follow convention
- [ ] No merge commits (rebased if needed)
- [ ] Branch is up to date with main

## PR Description
- [ ] Clear title
- [ ] Detailed description
- [ ] Screenshots/videos if UI changes
- [ ] Linked related issues
- [ ] Listed breaking changes

## Review
- [ ] Reviewed own diff on GitHub/GitLab
- [ ] Checked for unintended changes
- [ ] Verified no sensitive data
- [ ] Ready for team review
EOF
```

### Exercise 14: Handling Review Feedback

```bash
# Responding to review comments

# 1. Acknowledge feedback
# Comment: "Thanks for catching that! I'll fix it."

# 2. Discuss if you disagree
# Comment: "I considered that approach, but chose this because...
#          What do you think?"

# 3. Make changes
git checkout feature/my-feature
# Make changes based on feedback
git add .
git commit -m "fix: address review feedback"
git push origin feature/my-feature

# 4. Respond to comments
# Mark as resolved or reply with explanation

# 5. Request re-review
# Comment: "Ready for another look!"

# 6. Don't take it personally
# Reviews are about code, not you
# Learn from feedback
# Appreciate thorough reviews
```

## Advanced Review Techniques

### Exercise 15: Reviewing Large Changes

```bash
# Strategy for large PRs:

# 1. Review commit by commit
git log --oneline feature-branch

# Review each commit individually
git show commit-hash

# 2. Review by file type
# First: Tests
# Then: Implementation
# Finally: Documentation

# 3. Use GitHub's review features
# - Review in multiple sessions
# - Mark files as viewed
# - Leave comments as you go

# 4. Focus on high-risk areas
# - Security-sensitive code
# - Complex algorithms
# - Database changes
# - API changes

# 5. Request breakdown if too large
# Comment: "This PR is quite large. Could you split it into:
#          1. Refactoring (current code)
#          2. New feature (new code)
#          3. Tests and docs"
```

### Exercise 16: Pair Review

```bash
# Synchronous code review (pair review)

# Schedule review session
# - Screen sharing
# - Walk through changes together
# - Discuss design decisions
# - Immediate feedback

# Benefits:
# - Faster feedback loop
# - Better understanding
# - Knowledge sharing
# - Relationship building

# When to use:
# - Complex changes
# - Architecture decisions
# - New team members
# - Critical features
```

### Exercise 17: Review Metrics

```bash
# Track review metrics
cat > tools/review-metrics.sh << 'EOF'
#!/bin/bash

# Time to first review
gh pr list --state all --json number,createdAt,reviews | \
  jq -r '.[] | select(.reviews | length > 0) | 
    "\(.number),\(.createdAt),\(.reviews[0].submittedAt)"' | \
  while IFS=, read -r pr created reviewed; do
    diff=$(($(date -d "$reviewed" +%s) - $(date -d "$created" +%s)))
    hours=$((diff / 3600))
    echo "PR #$pr: $hours hours to first review"
  done

# Review cycle time
gh pr list --state closed --json number,createdAt,mergedAt | \
  jq -r '.[] | "\(.number),\(.createdAt),\(.mergedAt)"' | \
  while IFS=, read -r pr created merged; do
    diff=$(($(date -d "$merged" +%s) - $(date -d "$created" +%s)))
    days=$((diff / 86400))
    echo "PR #$pr: $days days to merge"
  done

# PRs by size
gh pr list --state all --json number,additions,deletions | \
  jq -r '.[] | "\(.number),\(.additions + .deletions)"' | \
  awk -F, '{
    if ($2 < 100) small++
    else if ($2 < 400) medium++
    else large++
  }
  END {
    print "Small (<100): " small
    print "Medium (100-400): " medium
    print "Large (>400): " large
  }'
EOF

chmod +x tools/review-metrics.sh
```

## Building Review Culture

### Exercise 18: Review Guidelines

```bash
cat > REVIEW_GUIDELINES.md << 'EOF'
# Code Review Guidelines

## For Authors

### Before Creating PR
- Self-review your changes
- Run all tests locally
- Update documentation
- Write clear PR description

### During Review
- Respond promptly to feedback
- Be open to suggestions
- Ask questions if unclear
- Don't take feedback personally

### After Approval
- Thank reviewers
- Merge promptly
- Monitor deployment

## For Reviewers

### Mindset
- Be kind and constructive
- Assume good intent
- Focus on code, not person
- Praise good work

### Review Process
- Review promptly (within SLA)
- Be thorough but pragmatic
- Explain your reasoning
- Suggest alternatives

### Communication
- Use "we" instead of "you"
- Ask questions, don't demand
- Provide examples
- Link to documentation

## Examples

### Good Comments
✅ "We could improve performance here by caching this result. What do you think?"
✅ "Great use of the factory pattern! Consider extracting this into a utility function for reusability."
✅ "This might cause issues if the array is empty. Could we add a check?"

### Bad Comments
❌ "This is wrong"
❌ "Why would you do it this way?"
❌ "This will never work"

## Conflict Resolution
- Discuss in comments first
- Schedule call if needed
- Involve tech lead if no agreement
- Document decision
EOF

git add REVIEW_GUIDELINES.md
git commit -m "docs: add review guidelines"
```

### Exercise 19: Review Training

```bash
# Create review training materials
cat > docs/REVIEW_TRAINING.md << 'EOF'
# Code Review Training

## Module 1: Review Basics
- Why code review matters
- Review workflow
- Tools and processes

## Module 2: Effective Reviews
- What to look for
- How to provide feedback
- Common pitfalls

## Module 3: Advanced Techniques
- Reviewing large changes
- Security reviews
- Performance reviews

## Module 4: Culture
- Building trust
- Handling disagreements
- Continuous improvement

## Exercises
1. Review sample PRs
2. Practice giving feedback
3. Receive feedback on your reviews
4. Pair review session

## Resources
- [Review checklist](../REVIEW_CHECKLIST.md)
- [Review guidelines](../REVIEW_GUIDELINES.md)
- [Review policy](../.github/REVIEW_POLICY.md)
EOF
```

### Exercise 20: Continuous Improvement

```bash
# Regular review retrospectives
cat > tools/review-retrospective.md << 'EOF'
# Review Retrospective Template

## Metrics (Last Sprint)
- Average time to first review: ___
- Average time to merge: ___
- Number of PRs: ___
- Average PR size: ___

## What Went Well
- 
- 
- 

## What Could Improve
- 
- 
- 

## Action Items
- [ ] 
- [ ] 
- [ ] 

## Process Changes
- 
- 

## Next Retrospective
Date: ___
EOF

# Schedule monthly retrospectives
# Review metrics
# Discuss pain points
# Implement improvements
# Track progress
```

## Validation Checklist

Before proceeding to the next module, ensure you can:

- ✓ Understand code review importance
- ✓ Create effective pull requests
- ✓ Write clear PR descriptions
- ✓ Conduct thorough code reviews
- ✓ Provide constructive feedback
- ✓ Use review tools effectively
- ✓ Automate review processes
- ✓ Set up CODEOWNERS
- ✓ Track review metrics
- ✓ Handle review feedback
- ✓ Build positive review culture
- ✓ Train team on reviews

## Quick Reference

```bash
# Create PR
git checkout -b feature/name
git push origin feature/name
# Create PR via UI

# Review locally
git fetch origin
git checkout pr-branch
git log main..pr-branch
git diff main..pr-branch

# CODEOWNERS
.github/CODEOWNERS

# PR template
.github/pull_request_template.md

# Review metrics
gh pr list --state all --json number,reviews
```

## Next Steps

Once you've completed all exercises in this module, proceed to:
- **28-troubleshooting**: Learn Git troubleshooting techniques

## Resources

- GitHub Code Review: https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests
- GitLab Code Review: https://docs.gitlab.com/ee/development/code_review.html
- Google Code Review Guide: https://google.github.io/eng-practices/review/

---

**Completion Time**: 2-3 hours  
**Difficulty Level**: Intermediate to Advanced  
**Prerequisites**: Modules 01-26 completed
