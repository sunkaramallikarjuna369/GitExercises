# Git Tags - Version Tagging and Releases

## Overview
This module covers Git tags, used for marking specific points in history as important, typically for releases. Learn to create, manage, and use tags effectively.

## Learning Objectives
- Understand lightweight vs annotated tags
- Create and manage tags
- Tag releases properly
- Push and fetch tags
- Use tags for version management
- Handle tag-related workflows

## Prerequisites
- Completed Modules 01-12
- Understanding of commits and history
- Familiarity with semantic versioning

## Understanding Tags

### What are Git Tags?

Tags are references that point to specific commits. They're typically used to mark release points (v1.0, v2.0, etc.).

### Types of Tags

1. **Lightweight Tags**: Simple pointer to a commit
2. **Annotated Tags**: Full objects with tagger info, date, message

### Exercise 1: Creating Lightweight Tags

```bash
# Initialize repository
mkdir tag-demo
cd tag-demo
git init

# Create commits
echo "Version 1" > app.js
git add app.js
git commit -m "Initial version"

# Create lightweight tag
git tag v1.0

# View tags
git tag

# View tag details
git show v1.0

# Tag specific commit
echo "Version 2" > app.js
git add app.js
git commit -m "Update to version 2"

git tag v1.1 HEAD~1  # Tag previous commit

# List tags
git tag
```

### Exercise 2: Creating Annotated Tags

```bash
# Create annotated tag (recommended for releases)
git tag -a v1.0.0 -m "Release version 1.0.0"

# View tag with full information
git show v1.0.0

# Create annotated tag with detailed message
git tag -a v1.1.0 -m "Release version 1.1.0" \
  -m "Features:" \
  -m "- User authentication" \
  -m "- Dashboard improvements" \
  -m "- Bug fixes"

# View tag message
git tag -n  # Show first line
git tag -n5  # Show first 5 lines

# Create tag with editor
git tag -a v1.2.0
# Opens editor for message
```

### Exercise 3: Listing and Viewing Tags

```bash
# List all tags
git tag

# List tags with pattern
git tag -l "v1.*"
git tag -l "v2.*"

# List tags with messages
git tag -n

# Show tag details
git show v1.0.0

# List tags sorted by version
git tag --sort=version:refname

# List tags sorted by date
git tag --sort=-creatordate

# Show tags with commit info
git log --oneline --decorate
```

## Tagging Workflows

### Exercise 4: Semantic Versioning with Tags

```bash
# Semantic Versioning: MAJOR.MINOR.PATCH

# Initial release
git tag -a v1.0.0 -m "Initial release"

# Patch release (bug fixes)
echo "Bug fix" > fix.js
git add fix.js
git commit -m "fix: Critical bug"
git tag -a v1.0.1 -m "Patch release: Bug fixes"

# Minor release (new features, backward compatible)
echo "New feature" > feature.js
git add feature.js
git commit -m "feat: Add new feature"
git tag -a v1.1.0 -m "Minor release: New features"

# Major release (breaking changes)
echo "Breaking change" > breaking.js
git add breaking.js
git commit -m "feat!: Redesign API (BREAKING)"
git tag -a v2.0.0 -m "Major release: Breaking changes"

# View version history
git tag --sort=version:refname
```

### Exercise 5: Tagging Releases

```bash
# Prepare release
git checkout main
git pull origin main

# Ensure tests pass
# npm test

# Update version in files
echo "2.0.0" > VERSION
git add VERSION
git commit -m "chore: Bump version to 2.0.0"

# Create release tag
git tag -a v2.0.0 -m "Release v2.0.0" \
  -m "" \
  -m "## Features" \
  -m "- User profiles" \
  -m "- Real-time notifications" \
  -m "- Dark mode" \
  -m "" \
  -m "## Bug Fixes" \
  -m "- Fixed memory leak" \
  -m "- Resolved login issue" \
  -m "" \
  -m "## Breaking Changes" \
  -m "- API endpoint changes"

# Push tag
git push origin v2.0.0

# View release
git show v2.0.0
```

### Exercise 6: Pre-release Tags

```bash
# Alpha release
git tag -a v2.0.0-alpha.1 -m "Alpha release 1"

# Beta release
git tag -a v2.0.0-beta.1 -m "Beta release 1"
git tag -a v2.0.0-beta.2 -m "Beta release 2"

# Release candidate
git tag -a v2.0.0-rc.1 -m "Release candidate 1"
git tag -a v2.0.0-rc.2 -m "Release candidate 2"

# Final release
git tag -a v2.0.0 -m "Final release"

# List pre-release tags
git tag -l "v2.0.0-*"

# Semantic versioning order:
# v2.0.0-alpha.1 < v2.0.0-beta.1 < v2.0.0-rc.1 < v2.0.0
```

### Exercise 7: Tagging Old Commits

```bash
# View commit history
git log --oneline

# Tag old commit
git tag -a v0.9.0 <commit-hash> -m "Version 0.9.0"

# Or use commit reference
git tag -a v0.8.0 HEAD~5 -m "Version 0.8.0"

# Verify
git tag --sort=version:refname
git log --oneline --decorate
```

## Managing Tags

### Exercise 8: Deleting Tags

```bash
# Create test tags
git tag test-tag-1
git tag test-tag-2

# Delete local tag
git tag -d test-tag-1

# Delete multiple local tags
git tag -d test-tag-2 test-tag-3

# Verify deletion
git tag

# Delete remote tag
git push origin --delete v1.0.0-beta.1

# Alternative syntax
git push origin :refs/tags/v1.0.0-beta.1
```

### Exercise 9: Renaming Tags

```bash
# Git doesn't support renaming directly
# Must delete and recreate

# Create tag with wrong name
git tag v1.0.0-typo -m "Release"

# Get the commit hash
git rev-parse v1.0.0-typo

# Create new tag with correct name
git tag -a v1.0.0 <commit-hash> -m "Release v1.0.0"

# Delete old tag
git tag -d v1.0.0-typo

# If already pushed, delete from remote
git push origin --delete v1.0.0-typo
git push origin v1.0.0
```

### Exercise 10: Moving Tags

```bash
# Create tag
git tag v1.0.0

# Realize it should point to different commit
# Delete and recreate
git tag -d v1.0.0
git tag -a v1.0.0 <correct-commit> -m "Release v1.0.0"

# Force update if already pushed (use with caution!)
git push origin v1.0.0 --force

# Or delete and push new
git push origin --delete v1.0.0
git push origin v1.0.0
```

## Remote Tags

### Exercise 11: Pushing Tags

```bash
# Push single tag
git push origin v1.0.0

# Push all tags
git push origin --tags

# Push only annotated tags
git push origin --follow-tags

# Configure to always push tags
git config --global push.followTags true

# Now regular push includes tags
git push origin main
```

### Exercise 12: Fetching Tags

```bash
# Fetch all tags
git fetch --tags origin

# Fetch specific tag
git fetch origin tag v1.0.0

# Fetch and prune deleted tags
git fetch --prune --prune-tags origin

# Update existing tags (force)
git fetch --tags --force origin
```

### Exercise 13: Checking Out Tags

```bash
# Checkout tag (detached HEAD state)
git checkout v1.0.0

# View files at this version
ls
cat app.js

# Make changes (not recommended in detached HEAD)
echo "Change" >> app.js

# Create branch from tag
git checkout -b hotfix-v1.0.0 v1.0.0

# Now you can commit changes
git add app.js
git commit -m "Hotfix for v1.0.0"

# Return to main
git checkout main
```

## Advanced Tag Techniques

### Exercise 14: Signed Tags

```bash
# Configure GPG key
git config --global user.signingkey YOUR_GPG_KEY_ID

# Create signed tag
git tag -s v1.0.0 -m "Signed release v1.0.0"

# Verify signed tag
git tag -v v1.0.0

# Push signed tag
git push origin v1.0.0

# Configure to always sign tags
git config --global tag.gpgSign true
```

### Exercise 15: Tag with Specific Format

```bash
# Create tag with custom format
git tag -a v1.0.0 -m "$(cat << EOF
Release v1.0.0

Date: $(date +%Y-%m-%d)
Author: $(git config user.name)

## Changes
- Feature A
- Feature B
- Bug fix C

## Contributors
- Developer 1
- Developer 2
EOF
)"

# View formatted tag
git show v1.0.0
```

### Exercise 16: Finding Tags

```bash
# Find tags containing specific commit
git tag --contains <commit-hash>

# Find tags pointing to specific commit
git tag --points-at <commit-hash>

# Find tags merged into branch
git tag --merged main

# Find tags not merged
git tag --no-merged main

# Search tag messages
git tag -l -n | grep "bug fix"
```

### Exercise 17: Tag Descriptions

```bash
# Add description to existing tag
git tag -a -f v1.0.0 -m "Updated description"

# View tag with description
git show v1.0.0

# List tags with descriptions
git tag -n9

# Format tag output
git for-each-ref --format='%(refname:short) %(taggerdate:short) %(subject)' refs/tags
```

## Tag Workflows

### Exercise 18: Release Workflow with Tags

```bash
# 1. Prepare release branch
git checkout -b release/v2.0.0 develop

# 2. Update version files
echo "2.0.0" > VERSION
git add VERSION
git commit -m "chore: Bump version to 2.0.0"

# 3. Update changelog
cat >> CHANGELOG.md << EOF
## [2.0.0] - $(date +%Y-%m-%d)
### Added
- New feature X
### Fixed
- Bug Y
EOF
git add CHANGELOG.md
git commit -m "docs: Update changelog"

# 4. Merge to main
git checkout main
git merge --no-ff release/v2.0.0

# 5. Create tag
git tag -a v2.0.0 -m "Release v2.0.0"

# 6. Merge back to develop
git checkout develop
git merge --no-ff release/v2.0.0

# 7. Push everything
git push origin main develop --tags

# 8. Clean up
git branch -d release/v2.0.0
```

### Exercise 19: Hotfix Workflow with Tags

```bash
# 1. Create hotfix from latest release tag
git checkout -b hotfix/v1.0.1 v1.0.0

# 2. Fix bug
echo "Bug fix" > fix.js
git add fix.js
git commit -m "fix: Critical security issue"

# 3. Update version
echo "1.0.1" > VERSION
git add VERSION
git commit -m "chore: Bump version to 1.0.1"

# 4. Merge to main
git checkout main
git merge --no-ff hotfix/v1.0.1

# 5. Create tag
git tag -a v1.0.1 -m "Hotfix v1.0.1: Security fix"

# 6. Merge to develop
git checkout develop
git merge --no-ff hotfix/v1.0.1

# 7. Push
git push origin main develop --tags

# 8. Clean up
git branch -d hotfix/v1.0.1
```

### Exercise 20: Comparing Tagged Versions

```bash
# Compare two tags
git diff v1.0.0 v2.0.0

# Show files changed between tags
git diff --name-only v1.0.0 v2.0.0

# Show commits between tags
git log v1.0.0..v2.0.0 --oneline

# Show detailed changes
git log v1.0.0..v2.0.0 --stat

# Generate changelog between tags
git log v1.0.0..v2.0.0 --pretty=format:"- %s" --no-merges

# Compare with current HEAD
git diff v1.0.0 HEAD
```

## Tag Best Practices

### Best Practices

1. **Use annotated tags for releases**: Include metadata
2. **Follow semantic versioning**: MAJOR.MINOR.PATCH
3. **Tag after merging to main**: Not on feature branches
4. **Write meaningful tag messages**: Describe release
5. **Sign important tags**: Verify authenticity
6. **Don't move tags**: Create new ones instead
7. **Use consistent naming**: v1.0.0 or 1.0.0
8. **Document releases**: Include changelog
9. **Push tags explicitly**: Don't rely on --tags always
10. **Clean up old tags**: Remove obsolete pre-release tags

### Tag Naming Conventions

```bash
# Semantic versioning
v1.0.0, v1.1.0, v2.0.0

# With prefix
release-1.0.0, version-1.0.0

# Date-based
2024.01.15, 2024-Q1

# Pre-release
v1.0.0-alpha.1
v1.0.0-beta.1
v1.0.0-rc.1

# Build metadata
v1.0.0+20240115
v1.0.0+build.123

# Complete example
v1.0.0-beta.1+build.123
```

## Troubleshooting Tags

### Common Issues and Solutions

```bash
# Issue: Tag already exists
# Solution: Delete and recreate or use -f
git tag -d v1.0.0
git tag -a v1.0.0 -m "Release"

# Issue: Pushed wrong tag
# Solution: Delete from remote and push correct one
git push origin --delete v1.0.0
git tag -d v1.0.0
git tag -a v1.0.0 <correct-commit> -m "Release"
git push origin v1.0.0

# Issue: Tag not showing in GitHub releases
# Solution: Push tags explicitly
git push origin --tags

# Issue: Can't delete remote tag
# Solution: Use correct syntax
git push origin --delete refs/tags/v1.0.0

# Issue: Tag points to wrong commit
# Solution: Move tag (force)
git tag -f v1.0.0 <correct-commit>
git push origin v1.0.0 --force

# Issue: Lost tag after rebase
# Solution: Check reflog and recreate
git reflog
git tag v1.0.0 <commit-hash>
```

## Validation Checklist

Before proceeding to the next module, ensure you can:

- ✓ Create lightweight tags
- ✓ Create annotated tags
- ✓ List and view tags
- ✓ Delete tags locally and remotely
- ✓ Push and fetch tags
- ✓ Checkout tags
- ✓ Tag old commits
- ✓ Follow semantic versioning
- ✓ Use tags in release workflows
- ✓ Compare tagged versions
- ✓ Sign tags (if using GPG)
- ✓ Follow tag best practices

## Quick Reference

```bash
# Create tags
git tag <name>                  # Lightweight tag
git tag -a <name> -m "msg"      # Annotated tag
git tag -s <name> -m "msg"      # Signed tag
git tag <name> <commit>         # Tag specific commit

# List tags
git tag                         # List all tags
git tag -l "v1.*"              # List with pattern
git tag -n                      # Show messages
git tag --sort=version:refname  # Sort by version

# View tags
git show <tag>                  # Show tag details
git log --oneline --decorate    # Show tags in log

# Delete tags
git tag -d <name>               # Delete local tag
git push origin --delete <name> # Delete remote tag

# Push tags
git push origin <tag>           # Push single tag
git push origin --tags          # Push all tags
git push --follow-tags          # Push annotated tags

# Fetch tags
git fetch --tags                # Fetch all tags
git fetch origin tag <name>     # Fetch specific tag

# Checkout tags
git checkout <tag>              # Checkout tag (detached)
git checkout -b <branch> <tag>  # Create branch from tag

# Compare tags
git diff <tag1> <tag2>          # Compare tags
git log <tag1>..<tag2>          # Commits between tags
```

## Next Steps

Once you've completed all exercises in this module, proceed to:
- **14-git-log-and-history**: Master history navigation and analysis

## Resources

- Git Tag Documentation: https://git-scm.com/docs/git-tag
- Semantic Versioning: https://semver.org/
- Git Tagging: https://git-scm.com/book/en/v2/Git-Basics-Tagging

---

**Completion Time**: 2-3 hours  
**Difficulty Level**: Intermediate  
**Prerequisites**: Modules 01-12 completed
