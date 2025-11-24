# Advanced Merging - Complex Merge Strategies and Techniques

## Overview
This module covers advanced merging techniques, including merge strategies, octopus merges, subtree merges, and handling complex merge scenarios in enterprise environments.

## Learning Objectives
- Master advanced merge strategies
- Use recursive merge options
- Perform octopus merges
- Implement subtree merging
- Handle complex conflicts
- Optimize merge workflows

## Prerequisites
- Completed Modules 01-19
- Strong understanding of basic merging
- Experience with conflict resolution
- Familiarity with Git internals

## Merge Strategies

### Exercise 1: Understanding Merge Strategies

```bash
# Initialize repository
mkdir merge-strategies
cd merge-strategies
git init

# Create base commit
echo "Base" > file.txt
git add file.txt
git commit -m "Base commit"

# Available merge strategies:
# - resolve: 3-way merge (simple)
# - recursive: 3-way merge with rename detection (default)
# - octopus: Merge 3+ branches
# - ours: Keep our version
# - subtree: Merge subtree

# View default strategy
git config merge.defaultToUpstream
```

### Exercise 2: Recursive Strategy (Default)

```bash
# Create branches
git checkout -b branch-a
echo "Change A" >> file.txt
git add file.txt
git commit -m "Change A"

git checkout main
git checkout -b branch-b
echo "Change B" >> file.txt
git add file.txt
git commit -m "Change B"

# Merge with recursive strategy (default)
git checkout main
git merge branch-a branch-b

# Recursive strategy features:
# - Rename detection
# - Multiple merge bases
# - Criss-cross merge handling
```

### Exercise 3: Recursive Strategy Options

```bash
# Create conflict scenario
git checkout -b feature-x
echo "Feature X" > feature.txt
git add feature.txt
git commit -m "Add feature X"

git checkout main
echo "Main version" > feature.txt
git add feature.txt
git commit -m "Add main version"

# Merge with "ours" option (keep our version in conflicts)
git merge -X ours feature-x

# Or use "theirs" option (keep their version in conflicts)
git reset --hard HEAD~1
git merge -X theirs feature-x

# Other recursive options:
# -X patience: Use patience diff algorithm
# -X ignore-space-change: Ignore whitespace changes
# -X ignore-all-space: Ignore all whitespace
# -X ignore-space-at-eol: Ignore whitespace at line end
# -X renormalize: Renormalize line endings
```

### Exercise 4: Ours Strategy

```bash
# Create divergent branches
git checkout -b experimental
echo "Experimental feature" > experiment.txt
git add experiment.txt
git commit -m "Add experimental feature"

echo "More experiments" >> experiment.txt
git add experiment.txt
git commit -m "More experiments"

# Merge but keep only our tree (discard their changes)
git checkout main
git merge -s ours experimental -m "Merge experimental (keep main)"

# Result: Merge commit created, but no changes from experimental
# Useful for marking branch as merged without applying changes
git log --oneline --graph
ls  # experiment.txt not present
```

### Exercise 5: Octopus Merge

```bash
# Create multiple feature branches
git checkout main

git checkout -b feature-a
echo "Feature A" > feature-a.txt
git add feature-a.txt
git commit -m "Add feature A"

git checkout main
git checkout -b feature-b
echo "Feature B" > feature-b.txt
git add feature-b.txt
git commit -m "Add feature B"

git checkout main
git checkout -b feature-c
echo "Feature C" > feature-c.txt
git add feature-c.txt
git commit -m "Add feature C"

# Octopus merge (3+ branches)
git checkout main
git merge feature-a feature-b feature-c -m "Octopus merge: A, B, C"

# View merge commit
git log --oneline --graph
git show HEAD  # Shows multiple parents

# Note: Octopus merge refuses to resolve conflicts
# All branches must merge cleanly
```

## Subtree Merging

### Exercise 6: Basic Subtree Merge

```bash
# Main project
mkdir main-project
cd main-project
git init

echo "Main project" > main.txt
git add main.txt
git commit -m "Main project init"

# Add library as remote
git remote add library https://github.com/example/library.git
git fetch library

# Merge library into subdirectory
git merge -s subtree --allow-unrelated-histories library/main

# Or with specific prefix
git read-tree --prefix=lib/ -u library/main
git commit -m "Add library as subtree"
```

### Exercise 7: Subtree Merge with Prefix

```bash
# Better approach: use subtree strategy with prefix
git checkout main

# Add remote
git remote add plugin https://github.com/example/plugin.git
git fetch plugin

# Merge into subdirectory
git merge -s subtree -Xsubtree=plugins/example plugin/main \
  --allow-unrelated-histories -m "Add plugin as subtree"

# Update subtree later
git fetch plugin
git merge -s subtree -Xsubtree=plugins/example plugin/main
```

### Exercise 8: Subtree Split

```bash
# Extract subdirectory history into separate branch
git subtree split --prefix=lib/library -b library-history

# Push to separate repository
git remote add library-repo https://github.com/user/library.git
git push library-repo library-history:main

# Useful for extracting component into separate repo
```

## Advanced Conflict Resolution

### Exercise 9: Three-Way Merge Conflicts

```bash
# Create complex conflict
git checkout -b branch-1
cat > file.txt << EOF
Line 1
Line 2 - Branch 1
Line 3
EOF
git add file.txt
git commit -m "Branch 1 changes"

git checkout main
cat > file.txt << EOF
Line 1
Line 2 - Main
Line 3
EOF
git add file.txt
git commit -m "Main changes"

# Merge with conflict
git merge branch-1

# View conflict markers
cat file.txt

# View three versions
git show :1:file.txt  # Common ancestor
git show :2:file.txt  # Ours (main)
git show :3:file.txt  # Theirs (branch-1)

# Resolve manually or use merge tool
git mergetool

# Or resolve programmatically
git checkout --ours file.txt    # Keep our version
# or
git checkout --theirs file.txt  # Keep their version
# or
git checkout --merge file.txt   # Restore conflict markers

git add file.txt
git commit -m "Resolve conflict"
```

### Exercise 10: Merge with Diff3 Style

```bash
# Configure diff3 conflict style
git config --global merge.conflictStyle diff3

# Create conflict
git checkout -b feature
echo "Feature line" >> file.txt
git add file.txt
git commit -m "Feature change"

git checkout main
echo "Main line" >> file.txt
git add file.txt
git commit -m "Main change"

# Merge with conflict
git merge feature

# View conflict with common ancestor
cat file.txt
# Shows:
# <<<<<<< HEAD
# Main line
# ||||||| merged common ancestors
# Original line
# =======
# Feature line
# >>>>>>> feature

# Helps understand what changed on both sides
```

### Exercise 11: Rerere (Reuse Recorded Resolution)

```bash
# Enable rerere
git config --global rerere.enabled true

# Create and resolve conflict
git checkout -b test-branch
echo "Test" >> file.txt
git add file.txt
git commit -m "Test change"

git checkout main
echo "Main" >> file.txt
git add file.txt
git commit -m "Main change"

git merge test-branch
# Resolve conflict
echo "Resolved" > file.txt
git add file.txt
git commit -m "Resolve conflict"

# Abort and try again
git reset --hard HEAD~1
git merge test-branch

# Rerere automatically applies previous resolution!
git status  # Shows resolution applied

# View rerere cache
ls .git/rr-cache/
```

## Merge Strategies for Large Projects

### Exercise 12: Patience Diff Algorithm

```bash
# Create file with many similar lines
cat > code.js << 'EOF'
function processData() {
  let data = getData();
  let result = [];
  
  for (let item of data) {
    result.push(process(item));
  }
  
  return result;
}
EOF
git add code.js
git commit -m "Initial code"

# Branch A: Add logging
git checkout -b add-logging
sed -i '2a\  console.log("Processing");' code.js
git add code.js
git commit -m "Add logging"

# Branch B: Add error handling
git checkout main
sed -i '3a\  if (!data) return [];' code.js
git add code.js
git commit -m "Add error handling"

# Merge with patience algorithm
git merge -X patience add-logging

# Patience algorithm better handles:
# - Code with many similar lines
# - Indentation changes
# - Moved code blocks
```

### Exercise 13: Ignore Whitespace in Merge

```bash
# Create branches with whitespace differences
git checkout -b fix-indentation
# Change tabs to spaces
sed -i 's/\t/    /g' code.js
git add code.js
git commit -m "Fix indentation"

git checkout main
# Make functional change
echo "// New feature" >> code.js
git add code.js
git commit -m "Add feature"

# Merge ignoring whitespace
git merge -X ignore-all-space fix-indentation

# Options:
# -X ignore-space-change: Ignore whitespace changes
# -X ignore-all-space: Ignore all whitespace
# -X ignore-space-at-eol: Ignore whitespace at line end
```

### Exercise 14: Rename Detection

```bash
# Create file
echo "Content" > oldname.txt
git add oldname.txt
git commit -m "Add file"

# Branch A: Rename file
git checkout -b rename-file
git mv oldname.txt newname.txt
git commit -m "Rename file"

# Branch B: Modify file
git checkout main
echo "More content" >> oldname.txt
git add oldname.txt
git commit -m "Modify file"

# Merge with rename detection (automatic)
git merge rename-file

# Git detects rename and applies changes to new name
cat newname.txt  # Contains both original and new content

# Configure rename detection threshold
git config merge.renameLimit 999
git config diff.renameLimit 999
```

## Complex Merge Scenarios

### Exercise 15: Criss-Cross Merge

```bash
# Create criss-cross scenario
git checkout -b branch-a
echo "A1" > file.txt
git add file.txt
git commit -m "A1"

git checkout main
git checkout -b branch-b
echo "B1" > file.txt
git add file.txt
git commit -m "B1"

# Merge A into B
git merge branch-a -m "Merge A into B"

# Merge B into A
git checkout branch-a
git merge branch-b -m "Merge B into A"

# Now merge A into main (criss-cross)
git checkout main
git merge branch-a

# Recursive strategy handles multiple merge bases
```

### Exercise 16: Evil Merge

```bash
# Evil merge: merge that compiles but introduces bugs
# Should be avoided, but understanding helps detect them

git checkout -b feature
cat > api.js << 'EOF'
function newAPI() {
  return processData();
}
EOF
git add api.js
git commit -m "Add new API"

git checkout main
cat > utils.js << 'EOF'
function processData(data) {
  return data.map(x => x * 2);
}
EOF
git add utils.js
git commit -m "Add processData"

# Merge creates code that compiles but is wrong
git merge feature -m "Merge feature"

# newAPI() calls processData() without argument
# This is an "evil merge" - syntactically correct but semantically wrong

# Prevention:
# - Always run tests after merge
# - Code review merge commits
# - Use CI/CD to catch issues
```

### Exercise 17: Merge with Custom Driver

```bash
# Create custom merge driver for specific files
git config merge.custom-driver.name "Custom merge driver"
git config merge.custom-driver.driver "custom-merge.sh %O %A %B %L"

# Create merge driver script
cat > custom-merge.sh << 'EOF'
#!/bin/bash
# $1 = base, $2 = ours, $3 = theirs, $4 = marker size

# Custom merge logic
# Example: Always use newer file
if [ "$2" -nt "$3" ]; then
  cat "$2" > "$1"
else
  cat "$3" > "$1"
fi
exit 0
EOF
chmod +x custom-merge.sh

# Configure in .gitattributes
echo "*.config merge=custom-driver" > .gitattributes
git add .gitattributes
git commit -m "Add custom merge driver"
```

## Merge Performance Optimization

### Exercise 18: Shallow Merge

```bash
# For large repositories, use shallow clone
git clone --depth 1 https://github.com/large/repo.git
cd repo

# Merge still works with shallow history
git checkout -b feature
echo "Change" > file.txt
git add file.txt
git commit -m "Change"

git checkout main
git merge feature

# Limited history, faster operations
```

### Exercise 19: Sparse Checkout with Merge

```bash
# Work with subset of large repository
git clone --filter=blob:none --sparse https://github.com/large/repo.git
cd repo

# Configure sparse checkout
git sparse-checkout init --cone
git sparse-checkout set src/module-a

# Merge only affects checked out files
git checkout -b feature
echo "Change" > src/module-a/file.txt
git add src/module-a/file.txt
git commit -m "Change module A"

git checkout main
git merge feature

# Other modules not affected
```

### Exercise 20: Merge with Partial Clone

```bash
# Clone without all objects
git clone --filter=blob:limit=1m https://github.com/repo.git
cd repo

# Objects fetched on demand
git checkout -b feature
# Make changes
git commit -am "Changes"

git checkout main
git merge feature

# Git fetches necessary objects automatically
```

## Merge Best Practices

### Best Practices

1. **Use --no-ff for feature merges**: Preserve branch history
2. **Enable rerere**: Reuse conflict resolutions
3. **Use diff3 conflict style**: See common ancestor
4. **Test after every merge**: Catch evil merges
5. **Review merge commits**: Especially complex ones
6. **Use appropriate strategy**: Choose based on scenario
7. **Keep branches short-lived**: Reduce merge complexity
8. **Merge frequently**: Avoid large divergence
9. **Use merge tools**: For complex conflicts
10. **Document merge decisions**: In commit messages

### Exercise 21: Merge Commit Messages

```bash
# Good merge commit message
git merge feature-branch -m "Merge feature-branch: Add user authentication

This merge includes:
- OAuth integration
- Session management
- User profile endpoints

Resolves: #123, #124
Reviewed-by: @reviewer"

# Include:
# - What is being merged
# - Why it's being merged
# - What it includes
# - Issue references
# - Reviewers
```

### Exercise 22: Merge Verification

```bash
# Before merge
git checkout main
git pull origin main

# Check what will be merged
git log main..feature-branch --oneline
git diff main...feature-branch

# Perform merge
git merge --no-ff feature-branch

# Verify merge
git log -1
git diff HEAD~1 HEAD

# Run tests
npm test

# If issues, abort
git merge --abort

# Or revert
git revert -m 1 HEAD
```

### Exercise 23: Automated Merge Checks

```bash
# Pre-merge checks script
cat > pre-merge.sh << 'EOF'
#!/bin/bash

BRANCH=$1

echo "Checking merge of $BRANCH..."

# Check if branch is up to date
git fetch origin
if ! git merge-base --is-ancestor origin/main $BRANCH; then
  echo "Error: Branch is not up to date with main"
  exit 1
fi

# Check for conflicts
if ! git merge --no-commit --no-ff $BRANCH; then
  echo "Error: Merge conflicts detected"
  git merge --abort
  exit 1
fi

# Run tests
if ! npm test; then
  echo "Error: Tests failed"
  git merge --abort
  exit 1
fi

# Abort test merge
git merge --abort

echo "Pre-merge checks passed!"
exit 0
EOF

chmod +x pre-merge.sh

# Use before merging
./pre-merge.sh feature-branch
git merge --no-ff feature-branch
```

## Validation Checklist

Before proceeding to the next module, ensure you can:

- ✓ Understand merge strategies
- ✓ Use recursive strategy options
- ✓ Perform octopus merges
- ✓ Implement subtree merging
- ✓ Handle complex conflicts
- ✓ Use rerere for conflict resolution
- ✓ Apply patience diff algorithm
- ✓ Ignore whitespace in merges
- ✓ Handle rename detection
- ✓ Optimize merge performance
- ✓ Write good merge commit messages
- ✓ Verify merges properly

## Quick Reference

```bash
# Merge strategies
git merge -s recursive branch    # Default
git merge -s ours branch         # Keep our tree
git merge -s octopus b1 b2 b3   # Merge 3+ branches
git merge -s subtree branch      # Subtree merge

# Recursive options
git merge -X ours branch         # Prefer our changes
git merge -X theirs branch       # Prefer their changes
git merge -X patience branch     # Patience algorithm
git merge -X ignore-all-space branch  # Ignore whitespace

# Conflict resolution
git checkout --ours file         # Keep our version
git checkout --theirs file       # Keep their version
git show :1:file                 # Common ancestor
git show :2:file                 # Ours
git show :3:file                 # Theirs

# Rerere
git config rerere.enabled true   # Enable rerere
git rerere diff                  # Show resolutions

# Verification
git merge --no-commit branch     # Merge without commit
git merge --abort                # Abort merge
```

## Next Steps

Once you've completed all exercises in this module, proceed to:
- **21-git-bisect**: Learn binary search for bugs

## Resources

- Git Merge Documentation: https://git-scm.com/docs/git-merge
- Merge Strategies: https://git-scm.com/docs/merge-strategies
- Advanced Merging: https://git-scm.com/book/en/v2/Git-Tools-Advanced-Merging

---

**Completion Time**: 3-4 hours  
**Difficulty Level**: Advanced  
**Prerequisites**: Modules 01-19 completed
