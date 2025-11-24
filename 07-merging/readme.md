# Merging - Combining Branches and Resolving Conflicts

## Overview
This module covers Git merging strategies, conflict resolution, and best practices for integrating changes from different branches.

## Learning Objectives
- Understand different merge strategies
- Perform fast-forward and three-way merges
- Resolve merge conflicts effectively
- Use merge tools
- Understand merge vs rebase trade-offs
- Handle complex merge scenarios

## Prerequisites
- Completed Modules 01-06
- Understanding of branching
- Familiarity with Git workflows

## Understanding Merging

### Types of Merges

1. **Fast-Forward Merge**: Linear history, no merge commit
2. **Three-Way Merge**: Creates merge commit
3. **Squash Merge**: Combines commits into one
4. **Octopus Merge**: Merges multiple branches

### Exercise 1: Fast-Forward Merge

```bash
# Initialize repository
mkdir merge-demo
cd merge-demo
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

# View history
git log --graph --oneline --all

# Merge feature into main (fast-forward)
git checkout main
git merge feature

# View history (linear)
git log --graph --oneline

# Clean up
git branch -d feature
```

### Exercise 2: Three-Way Merge

```bash
# Start fresh
cd ..
mkdir three-way-merge
cd three-way-merge
git init

# Create base commit
echo "Base" > file.txt
git add file.txt
git commit -m "Base commit"

# Create feature branch
git checkout -b feature
echo "Feature line" >> file.txt
git add file.txt
git commit -m "Add feature"

# Switch back and add commit to main
git checkout main
echo "Main line" >> file.txt
git add file.txt
git commit -m "Add main feature"

# View diverged history
git log --graph --oneline --all

# Merge feature into main (three-way merge)
git merge feature -m "Merge feature branch"

# View history with merge commit
git log --graph --oneline --all

# View merge commit
git show HEAD
```

### Exercise 3: No Fast-Forward Merge

```bash
# Create repository
mkdir no-ff-merge
cd no-ff-merge
git init

# Base commit
echo "Base" > file.txt
git add file.txt
git commit -m "Base"

# Feature branch
git checkout -b feature
echo "Feature" >> file.txt
git add file.txt
git commit -m "Add feature"

# Merge with --no-ff (creates merge commit even if fast-forward possible)
git checkout main
git merge --no-ff feature -m "Merge feature (no-ff)"

# View history (shows merge commit)
git log --graph --oneline

# This preserves feature branch history
```

## Merge Conflicts

### Exercise 4: Creating and Resolving Conflicts

```bash
# Initialize repository
mkdir conflict-demo
cd conflict-demo
git init

# Create base file
cat > app.js << EOF
function hello() {
    console.log("Hello");
}
EOF

git add app.js
git commit -m "Add hello function"

# Create feature branch
git checkout -b feature
cat > app.js << EOF
function hello() {
    console.log("Hello World");
}
EOF
git add app.js
git commit -m "Update hello message"

# Modify same file on main
git checkout main
cat > app.js << EOF
function hello() {
    console.log("Hello Universe");
}
EOF
git add app.js
git commit -m "Update hello message differently"

# Attempt merge (will conflict)
git merge feature

# View conflict status
git status

# View conflicted file
cat app.js
# Shows conflict markers:
# <<<<<<< HEAD
# Your changes
# =======
# Their changes
# >>>>>>> feature
```

### Exercise 5: Manual Conflict Resolution

```bash
# Continuing from previous exercise
# Edit app.js to resolve conflict
cat > app.js << EOF
function hello() {
    console.log("Hello World and Universe");
}
EOF

# Mark as resolved
git add app.js

# Complete merge
git commit -m "Merge feature: Resolve hello message conflict"

# View history
git log --graph --oneline --all

# View merge commit details
git show HEAD
```

### Exercise 6: Using Merge Tool

```bash
# Configure merge tool (VS Code example)
git config --global merge.tool vscode
git config --global mergetool.vscode.cmd 'code --wait $MERGED'
git config --global mergetool.prompt false

# Create conflict scenario
mkdir mergetool-demo
cd mergetool-demo
git init

echo "Version 1" > file.txt
git add file.txt
git commit -m "Version 1"

git checkout -b feature
echo "Feature version" > file.txt
git add file.txt
git commit -m "Feature version"

git checkout main
echo "Main version" > file.txt
git add file.txt
git commit -m "Main version"

# Merge and use mergetool
git merge feature
# Conflict occurs

# Launch merge tool
git mergetool

# After resolving in tool, complete merge
git commit -m "Merge feature: Resolve with mergetool"
```

### Exercise 7: Aborting Merges

```bash
# Create conflict
mkdir abort-demo
cd abort-demo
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

# Start merge (conflicts)
git merge feature

# Decide to abort
git merge --abort

# Verify clean state
git status
cat file.txt  # Should show "Main"
```

## Advanced Merge Strategies

### Exercise 8: Merge Strategies

```bash
# Recursive strategy (default for two branches)
git merge -s recursive feature

# Ours strategy (keep our version)
git merge -s ours feature

# Theirs strategy (via recursive with theirs option)
git merge -X theirs feature

# Octopus strategy (multiple branches)
git merge branch1 branch2 branch3

# Subtree strategy
git merge -s subtree feature
```

### Exercise 9: Merge Strategy Options

```bash
# Initialize repository
mkdir strategy-options
cd strategy-options
git init

echo "Base" > file.txt
git add file.txt
git commit -m "Base"

# Create branches with conflicts
git checkout -b feature1
echo "Feature 1" > file.txt
git add file.txt
git commit -m "Feature 1"

git checkout main
git checkout -b feature2
echo "Feature 2" > file.txt
git add file.txt
git commit -m "Feature 2"

# Merge with ours option (prefer our changes in conflicts)
git checkout main
git merge -X ours feature1

# Merge with theirs option (prefer their changes)
git merge -X theirs feature2

# Merge with patience algorithm (better conflict detection)
git merge -X patience feature

# Merge ignoring whitespace
git merge -X ignore-space-change feature
```

### Exercise 10: Squash Merge

```bash
# Create repository
mkdir squash-demo
cd squash-demo
git init

echo "Base" > file.txt
git add file.txt
git commit -m "Base"

# Create feature with multiple commits
git checkout -b feature
echo "Change 1" >> file.txt
git add file.txt
git commit -m "Change 1"

echo "Change 2" >> file.txt
git add file.txt
git commit -m "Change 2"

echo "Change 3" >> file.txt
git add file.txt
git commit -m "Change 3"

# Squash merge (combines all commits into one)
git checkout main
git merge --squash feature

# Check status (changes staged but not committed)
git status

# Commit squashed changes
git commit -m "Add feature (squashed)"

# View history (single commit, no merge commit)
git log --oneline

# Note: feature branch still exists with original commits
git log --oneline --all --graph
```

## Complex Merge Scenarios

### Exercise 11: Multiple File Conflicts

```bash
# Initialize repository
mkdir multi-conflict
cd multi-conflict
git init

# Create multiple files
echo "File 1" > file1.txt
echo "File 2" > file2.txt
echo "File 3" > file3.txt
git add .
git commit -m "Add files"

# Modify on feature branch
git checkout -b feature
echo "Feature 1" > file1.txt
echo "Feature 2" > file2.txt
echo "Feature 3" > file3.txt
git add .
git commit -m "Update all files"

# Modify on main
git checkout main
echo "Main 1" > file1.txt
echo "Main 2" > file2.txt
echo "Main 3" > file3.txt
git add .
git commit -m "Update all files differently"

# Merge (multiple conflicts)
git merge feature

# View all conflicts
git status

# Resolve each file
echo "Resolved 1" > file1.txt
git add file1.txt

echo "Resolved 2" > file2.txt
git add file2.txt

echo "Resolved 3" > file3.txt
git add file3.txt

# Complete merge
git commit -m "Merge feature: Resolve all conflicts"
```

### Exercise 12: Binary File Conflicts

```bash
# Create repository
mkdir binary-conflict
cd binary-conflict
git init

# Add binary file (simulated with text)
echo "Binary v1" > image.bin
git add image.bin
git commit -m "Add binary file"

# Modify on feature
git checkout -b feature
echo "Binary v2 feature" > image.bin
git add image.bin
git commit -m "Update binary"

# Modify on main
git checkout main
echo "Binary v2 main" > image.bin
git add image.bin
git commit -m "Update binary differently"

# Merge (conflict)
git merge feature

# For binary files, choose one version
# Keep ours
git checkout --ours image.bin
git add image.bin

# Or keep theirs
git checkout --theirs image.bin
git add image.bin

# Complete merge
git commit -m "Merge feature: Keep main version of binary"
```

### Exercise 13: Merge with Renames

```bash
# Initialize repository
mkdir rename-merge
cd rename-merge
git init

echo "Content" > oldname.txt
git add oldname.txt
git commit -m "Add file"

# Rename on feature
git checkout -b feature
git mv oldname.txt newname-feature.txt
echo "Feature change" >> newname-feature.txt
git add newname-feature.txt
git commit -m "Rename and modify"

# Rename differently on main
git checkout main
git mv oldname.txt newname-main.txt
echo "Main change" >> newname-main.txt
git add newname-main.txt
git commit -m "Rename and modify differently"

# Merge (Git detects rename conflict)
git merge feature

# Resolve by choosing one name
git rm newname-feature.txt
git add newname-main.txt
git commit -m "Merge feature: Keep main filename"
```

### Exercise 14: Merge with Deletions

```bash
# Initialize repository
mkdir deletion-merge
cd deletion-merge
git init

echo "File 1" > file1.txt
echo "File 2" > file2.txt
git add .
git commit -m "Add files"

# Delete on feature
git checkout -b feature
git rm file1.txt
git commit -m "Remove file1"

# Modify on main
git checkout main
echo "Modified" >> file1.txt
git add file1.txt
git commit -m "Modify file1"

# Merge (conflict: modified vs deleted)
git merge feature

# Choose to delete
git rm file1.txt
git commit -m "Merge feature: Accept deletion"

# Or choose to keep
# git add file1.txt
# git commit -m "Merge feature: Keep modified file"
```

## Merge Best Practices

### Exercise 15: Pre-Merge Checks

```bash
# Before merging, always:

# 1. Ensure working directory is clean
git status

# 2. Update main branch
git checkout main
git pull origin main

# 3. View what will be merged
git log main..feature
git diff main...feature

# 4. Check for conflicts before merging
git merge --no-commit --no-ff feature
git merge --abort  # If just checking

# 5. Run tests on feature branch
git checkout feature
# Run test suite

# 6. Perform merge
git checkout main
git merge feature

# 7. Run tests after merge
# Run test suite

# 8. Push if successful
git push origin main
```

### Exercise 16: Merge Commit Messages

```bash
# Good merge commit messages

# Simple merge
git merge feature -m "Merge feature: Add user authentication"

# Detailed merge
git merge feature -m "Merge feature: Add user authentication" \
  -m "Implements login, logout, and session management" \
  -m "Includes unit tests and documentation" \
  -m "Closes #123"

# View merge commit
git show HEAD

# Edit merge commit message
git commit --amend
```

### Exercise 17: Merge Tracking

```bash
# View merge commits only
git log --merges

# View non-merge commits only
git log --no-merges

# View first parent only (main branch history)
git log --first-parent

# Show which branches are merged
git branch --merged

# Show which branches are not merged
git branch --no-merged

# Find merge commit for a branch
git log --merges --grep="feature-name"
```

## Conflict Resolution Strategies

### Exercise 18: Conflict Resolution Patterns

```bash
# Pattern 1: Accept all ours
git merge feature
# Conflicts occur
git checkout --ours .
git add .
git commit -m "Merge feature: Keep our changes"

# Pattern 2: Accept all theirs
git merge feature
# Conflicts occur
git checkout --theirs .
git add .
git commit -m "Merge feature: Accept their changes"

# Pattern 3: Manual resolution
git merge feature
# Edit conflicted files manually
git add .
git commit -m "Merge feature: Manual resolution"

# Pattern 4: Use merge tool
git merge feature
git mergetool
git commit -m "Merge feature: Resolved with mergetool"
```

### Exercise 19: Complex Conflict Resolution

```bash
# Initialize repository
mkdir complex-conflict
cd complex-conflict
git init

# Create complex file
cat > app.js << EOF
class App {
    constructor() {
        this.name = "App";
    }
    
    start() {
        console.log("Starting");
    }
    
    stop() {
        console.log("Stopping");
    }
}
EOF

git add app.js
git commit -m "Add App class"

# Modify on feature
git checkout -b feature
cat > app.js << EOF
class App {
    constructor(name) {
        this.name = name;
        this.version = "1.0";
    }
    
    start() {
        console.log("Starting " + this.name);
    }
    
    stop() {
        console.log("Stopping " + this.name);
    }
    
    restart() {
        this.stop();
        this.start();
    }
}
EOF
git add app.js
git commit -m "Enhance App class"

# Modify on main
git checkout main
cat > app.js << EOF
class Application {
    constructor() {
        this.name = "Application";
        this.status = "stopped";
    }
    
    start() {
        this.status = "running";
        console.log("Starting");
    }
    
    stop() {
        this.status = "stopped";
        console.log("Stopping");
    }
}
EOF
git add app.js
git commit -m "Refactor to Application class"

# Merge and resolve thoughtfully
git merge feature
# Resolve by combining best of both
cat > app.js << EOF
class Application {
    constructor(name) {
        this.name = name || "Application";
        this.version = "1.0";
        this.status = "stopped";
    }
    
    start() {
        this.status = "running";
        console.log("Starting " + this.name);
    }
    
    stop() {
        this.status = "stopped";
        console.log("Stopping " + this.name);
    }
    
    restart() {
        this.stop();
        this.start();
    }
}
EOF
git add app.js
git commit -m "Merge feature: Combine enhancements"
```

### Exercise 20: Rerere (Reuse Recorded Resolution)

```bash
# Enable rerere
git config --global rerere.enabled true

# Create conflict scenario
mkdir rerere-demo
cd rerere-demo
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

# First merge (conflict)
git merge feature
# Resolve conflict
echo "Resolved" > file.txt
git add file.txt
git commit -m "Merge feature"

# Abort and try again
git reset --hard HEAD~1

# Merge again (rerere remembers resolution)
git merge feature
# Git automatically applies previous resolution
git commit -m "Merge feature (rerere)"
```

## Validation Checklist

Before proceeding to the next module, ensure you can:

- ✓ Perform fast-forward merges
- ✓ Perform three-way merges
- ✓ Create and resolve merge conflicts
- ✓ Use merge tools
- ✓ Abort merges when needed
- ✓ Use different merge strategies
- ✓ Perform squash merges
- ✓ Handle complex conflict scenarios
- ✓ Resolve binary file conflicts
- ✓ Use rerere for repeated conflicts
- ✓ Follow merge best practices

## Quick Reference

```bash
# Merge
git merge <branch>              # Merge branch
git merge --no-ff <branch>      # No fast-forward
git merge --squash <branch>     # Squash merge
git merge --abort               # Abort merge

# Conflict resolution
git status                      # View conflicts
git diff                        # View conflict details
git checkout --ours <file>      # Keep our version
git checkout --theirs <file>    # Keep their version
git add <file>                  # Mark resolved
git mergetool                   # Launch merge tool

# Merge strategies
git merge -s recursive <branch>
git merge -X ours <branch>
git merge -X theirs <branch>

# View merges
git log --merges                # Merge commits only
git branch --merged             # Merged branches
git branch --no-merged          # Unmerged branches
```

## Next Steps

Once you've completed all exercises in this module, proceed to:
- **08-rebasing**: Learn rebasing and history rewriting

## Resources

- Git Merge Documentation: https://git-scm.com/docs/git-merge
- Merge Strategies: https://git-scm.com/docs/merge-strategies

---

**Completion Time**: 3-4 hours  
**Difficulty Level**: Intermediate to Advanced  
**Prerequisites**: Modules 01-06 completed
