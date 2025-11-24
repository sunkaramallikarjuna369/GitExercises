# Staging and Commits - Mastering the Commit Workflow

## Overview
This module covers the staging area and commit workflow in depth, teaching you how to create meaningful, atomic commits that form a clean project history.

## Learning Objectives
- Master the staging area (index)
- Create atomic, meaningful commits
- Write effective commit messages
- Use interactive staging
- Understand commit best practices
- Handle complex staging scenarios

## Prerequisites
- Completed Modules 01-04
- Understanding of basic Git commands
- Familiarity with repository initialization

## Understanding the Staging Area

### The Three States of Files

1. **Modified**: Changed but not staged
2. **Staged**: Marked for next commit
3. **Committed**: Stored in repository

```
Working Directory → Staging Area → Repository
    (modify)     →    (stage)    →  (commit)
```

### Exercise 1: Understanding File States

```bash
# Initialize repository
mkdir staging-demo
cd staging-demo
git init

# Create file (untracked)
echo "Hello" > file1.txt
git status
# File is untracked

# Stage file
git add file1.txt
git status
# File is staged (new file)

# Commit file
git commit -m "Add file1"
git status
# Working tree clean

# Modify file
echo "World" >> file1.txt
git status
# File is modified (not staged)

# Stage modification
git add file1.txt
git status
# Changes staged for commit

# Modify again before committing
echo "!" >> file1.txt
git status
# File has both staged and unstaged changes
```

## Staging Files

### Exercise 2: Basic Staging Operations

```bash
# Create multiple files
echo "File 1" > file1.txt
echo "File 2" > file2.txt
echo "File 3" > file3.txt

# Stage single file
git add file1.txt

# Stage multiple specific files
git add file2.txt file3.txt

# Stage all files with specific extension
echo "Test 1" > test1.js
echo "Test 2" > test2.js
git add *.js

# Stage all files in directory
mkdir src
echo "Code" > src/app.js
git add src/

# Check what's staged
git status
```

### Exercise 3: Selective Staging

```bash
# Create file with multiple changes
cat > app.js << EOF
function hello() {
    console.log("Hello");
}

function goodbye() {
    console.log("Goodbye");
}

function test() {
    console.log("Test");
}
EOF

git add app.js
git commit -m "Add initial functions"

# Make multiple changes
cat > app.js << EOF
function hello() {
    console.log("Hello World");  // Changed
}

function goodbye() {
    console.log("Goodbye World");  // Changed
}

function test() {
    console.log("Test Function");  // Changed
}

function newFunction() {
    console.log("New");  // Added
}
EOF

# Stage only part of the file
git add -p app.js
# Interactive prompt:
# y - stage this hunk
# n - do not stage this hunk
# s - split into smaller hunks
# e - manually edit the hunk
# q - quit
```

### Exercise 4: Interactive Staging

```bash
# Create multiple files with changes
echo "Change 1" > file1.txt
echo "Change 2" > file2.txt
echo "Change 3" > file3.txt
mkdir docs
echo "Doc 1" > docs/doc1.md

# Interactive add
git add -i

# Menu options:
# 1: status - show paths with changes
# 2: update - add working tree state to staged set
# 3: revert - revert staged set to HEAD version
# 4: add untracked - add untracked paths to staged set
# 5: patch - choose hunks and update selectively
# 6: diff - view diff between HEAD and index
# 7: quit - quit

# Try each option to understand functionality
```

### Exercise 5: Staging with Patterns

```bash
# Create various files
touch file1.txt file2.txt file3.txt
touch test1.js test2.js test3.js
touch app.css style.css

# Stage all .txt files
git add *.txt

# Stage all .js files
git add *.js

# Stage files matching pattern
git add file*.txt

# Stage all files in current directory
git add .

# Stage all files in repository (from root)
git add -A

# Stage only modified and deleted files (not new)
git add -u

# Check what's staged
git status
```

## Creating Commits

### Exercise 6: Basic Commits

```bash
# Stage and commit in one command (tracked files only)
echo "Update" >> file1.txt
git commit -am "Update file1"

# Commit with message
git add file2.txt
git commit -m "Add file2"

# Commit with multiline message
git commit -m "Add feature X" -m "This feature does Y" -m "Closes #123"

# Commit with editor
git commit
# Opens editor for detailed message

# View commit
git show
git log -1
```

### Exercise 7: Commit Message Best Practices

```bash
# Good commit message structure:
# <type>: <subject>
# 
# <body>
# 
# <footer>

# Examples of good commits:

# Simple commit
git commit -m "feat: Add user authentication"

# Detailed commit
git commit -m "fix: Resolve memory leak in data processor" \
  -m "The data processor was not releasing memory after processing large files." \
  -m "Added proper cleanup in the finally block." \
  -m "Fixes #456"

# Commit types:
# feat: New feature
# fix: Bug fix
# docs: Documentation changes
# style: Code style changes (formatting)
# refactor: Code refactoring
# test: Adding tests
# chore: Maintenance tasks
# perf: Performance improvements

# Examples:
git commit -m "feat: Add password reset functionality"
git commit -m "fix: Correct calculation in tax module"
git commit -m "docs: Update API documentation"
git commit -m "refactor: Extract validation logic to separate module"
git commit -m "test: Add unit tests for authentication"
git commit -m "chore: Update dependencies"
git commit -m "perf: Optimize database queries"
```

### Exercise 8: Atomic Commits

```bash
# Atomic commit = one logical change per commit

# Bad: Multiple unrelated changes in one commit
echo "Feature A" > featureA.js
echo "Feature B" > featureB.js
echo "Fix bug" > bugfix.js
git add .
git commit -m "Add features and fix bug"  # DON'T DO THIS

# Good: Separate commits for each logical change
git reset HEAD~1  # Undo the bad commit

# Commit feature A
git add featureA.js
git commit -m "feat: Add feature A"

# Commit feature B
git add featureB.js
git commit -m "feat: Add feature B"

# Commit bug fix
git add bugfix.js
git commit -m "fix: Resolve issue in module X"

# View clean history
git log --oneline
```

### Exercise 9: Partial File Commits

```bash
# Create file with multiple independent changes
cat > calculator.js << EOF
function add(a, b) {
    return a + b;
}

function subtract(a, b) {
    return a - b;
}

function multiply(a, b) {
    return a * b;
}
EOF

git add calculator.js
git commit -m "Add calculator functions"

# Make multiple independent changes
cat > calculator.js << EOF
function add(a, b) {
    // Add two numbers
    return a + b;
}

function subtract(a, b) {
    // Subtract two numbers
    return a - b;
}

function multiply(a, b) {
    // Multiply two numbers
    return a * b;
}

function divide(a, b) {
    // Divide two numbers
    if (b === 0) throw new Error("Division by zero");
    return a / b;
}
EOF

# Stage only the divide function (new feature)
git add -p calculator.js
# Select 'n' for documentation changes
# Select 'y' for divide function

git commit -m "feat: Add divide function"

# Stage documentation changes separately
git add calculator.js
git commit -m "docs: Add function comments"
```

### Exercise 10: Amending Commits

```bash
# Make a commit
echo "Version 1.0" > version.txt
git add version.txt
git commit -m "Add version file"

# Realize you forgot something
echo "Release Date: 2024-01-01" >> version.txt

# Amend the previous commit
git add version.txt
git commit --amend -m "Add version file with release date"

# Amend without changing message
echo "Author: John Doe" >> version.txt
git add version.txt
git commit --amend --no-edit

# View result
git log --oneline
git show

# WARNING: Only amend commits that haven't been pushed!
```

## Advanced Staging Techniques

### Exercise 11: Unstaging Files

```bash
# Stage files
echo "File 1" > file1.txt
echo "File 2" > file2.txt
git add file1.txt file2.txt

# Unstage specific file (Git 2.23+)
git restore --staged file1.txt

# Unstage specific file (older Git)
git reset HEAD file1.txt

# Unstage all files
git restore --staged .
# or
git reset HEAD

# Verify
git status
```

### Exercise 12: Discarding Changes

```bash
# Make changes
echo "Change" >> file1.txt
echo "Change" >> file2.txt

# Discard changes in working directory (Git 2.23+)
git restore file1.txt

# Discard changes (older Git)
git checkout -- file2.txt

# Discard all changes
git restore .
# or
git checkout -- .

# WARNING: This permanently deletes unstaged changes!
```

### Exercise 13: Staging Deleted Files

```bash
# Create and commit files
echo "File 1" > file1.txt
echo "File 2" > file2.txt
git add .
git commit -m "Add files"

# Delete files
rm file1.txt
rm file2.txt

# Stage deletions
git add file1.txt
# or
git rm file1.txt

# Stage all deletions
git add -u

# Commit
git commit -m "Remove files"
```

### Exercise 14: Moving and Renaming Files

```bash
# Create file
echo "Content" > oldname.txt
git add oldname.txt
git commit -m "Add file"

# Rename using git mv
git mv oldname.txt newname.txt
git status
# Shows rename

# Commit rename
git commit -m "Rename oldname to newname"

# Manual rename (Git detects it)
echo "Content" > file1.txt
git add file1.txt
git commit -m "Add file1"

mv file1.txt file2.txt
git add file2.txt
git rm file1.txt
git status
# Git detects rename

# Or use git add -A to stage both operations
mv file2.txt file3.txt
git add -A
git status
```

### Exercise 15: Staging with Intent to Add

```bash
# Create new file
echo "New file" > newfile.txt

# Add intent to add (doesn't stage content)
git add -N newfile.txt
# or
git add --intent-to-add newfile.txt

# Now you can see it in diff
git diff

# Stage the content
git add newfile.txt

# Commit
git commit -m "Add new file"
```

## Commit Workflow Patterns

### Exercise 16: Feature Development Workflow

```bash
# Start feature
git checkout -b feature-login

# Implement step 1
echo "Login form HTML" > login.html
git add login.html
git commit -m "feat: Add login form HTML"

# Implement step 2
echo "Login form CSS" > login.css
git add login.css
git commit -m "feat: Add login form styling"

# Implement step 3
echo "Login form JS" > login.js
git add login.js
git commit -m "feat: Add login form validation"

# Implement step 4
echo "Login API" > api.js
git add api.js
git commit -m "feat: Add login API integration"

# View feature history
git log --oneline
```

### Exercise 17: Bug Fix Workflow

```bash
# Create bug fix branch
git checkout -b fix-validation-bug

# Identify the bug
echo "// Bug: validation not working" > validation.js
git add validation.js
git commit -m "Reproduce validation bug"

# Fix the bug
echo "// Fixed: validation now works" > validation.js
git add validation.js
git commit -m "fix: Correct validation logic for email field"

# Add test
echo "// Test for validation" > validation.test.js
git add validation.test.js
git commit -m "test: Add test for email validation"

# View fix history
git log --oneline
```

### Exercise 18: Refactoring Workflow

```bash
# Create refactoring branch
git checkout -b refactor-auth

# Step 1: Extract function
echo "Extracted function" > auth-helper.js
git add auth-helper.js
git commit -m "refactor: Extract authentication helper"

# Step 2: Update imports
echo "Updated imports" > app.js
git add app.js
git commit -m "refactor: Update imports to use auth helper"

# Step 3: Remove old code
git rm old-auth.js
git commit -m "refactor: Remove deprecated auth code"

# Step 4: Update tests
echo "Updated tests" > auth.test.js
git add auth.test.js
git commit -m "test: Update tests for refactored auth"

# View refactoring history
git log --oneline
```

## Commit History Management

### Exercise 19: Viewing Commit Details

```bash
# View commit history
git log

# Compact view
git log --oneline

# With graph
git log --graph --oneline --all

# With stats
git log --stat

# With full diff
git log -p

# Last N commits
git log -3

# Specific file history
git log -- file.txt

# Commits by author
git log --author="John"

# Commits in date range
git log --since="2 weeks ago"
git log --after="2024-01-01" --before="2024-12-31"

# Commits with specific message
git log --grep="fix"

# Commits that changed specific code
git log -S "function_name"
```

### Exercise 20: Commit Formatting

```bash
# Custom format
git log --pretty=format:"%h - %an, %ar : %s"

# With colors
git log --pretty=format:"%C(yellow)%h%C(reset) - %C(blue)%an%C(reset), %C(green)%ar%C(reset) : %s"

# Create alias for custom log
git config --global alias.lg "log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit"

# Use alias
git lg

# Show commit with files
git show --name-only

# Show commit with stats
git show --stat
```

## Best Practices

### Commit Best Practices

1. **Make atomic commits**: One logical change per commit
2. **Write clear messages**: Describe what and why, not how
3. **Commit often**: Small, frequent commits are better
4. **Review before committing**: Use `git diff` and `git status`
5. **Don't commit broken code**: Ensure code works
6. **Don't commit generated files**: Use .gitignore
7. **Don't commit secrets**: Use environment variables
8. **Use conventional commits**: Follow team conventions

### Staging Best Practices

1. **Review changes before staging**: Use `git diff`
2. **Stage related changes together**: Logical grouping
3. **Use interactive staging**: For complex changes
4. **Don't use `git add .` blindly**: Review what you're adding
5. **Keep staging area clean**: Don't leave files staged unnecessarily

## Practical Scenarios

### Scenario 1: Committing Part of a File

```bash
# You made multiple changes to a file
cat > app.js << EOF
// Feature A
function featureA() {}

// Feature B  
function featureB() {}

// Bug fix
function bugFix() {}
EOF

# Stage only feature A
git add -p app.js
# Select hunks for feature A only

git commit -m "feat: Add feature A"

# Stage feature B
git add -p app.js
git commit -m "feat: Add feature B"

# Stage bug fix
git add app.js
git commit -m "fix: Resolve bug in module"
```

### Scenario 2: Fixing a Commit Message

```bash
# Made commit with typo
git commit -m "feat: Add usre authentication"

# Fix the message (if not pushed)
git commit --amend -m "feat: Add user authentication"

# If already pushed, you'll need to force push (dangerous)
# git push --force-with-lease
```

### Scenario 3: Adding Forgotten Files

```bash
# Made commit
git commit -m "feat: Add login feature"

# Forgot to add a file
echo "Login CSS" > login.css

# Add to previous commit
git add login.css
git commit --amend --no-edit
```

## Validation Checklist

Before proceeding to the next module, ensure you can:

- ✓ Understand the three states of files
- ✓ Stage files selectively
- ✓ Use interactive staging
- ✓ Create atomic commits
- ✓ Write meaningful commit messages
- ✓ Amend commits
- ✓ Unstage files
- ✓ Discard changes
- ✓ Handle file deletions and renames
- ✓ View commit history effectively
- ✓ Follow commit best practices

## Quick Reference

```bash
# Staging
git add <file>              # Stage file
git add -p                  # Interactive staging
git add -i                  # Interactive mode
git add -A                  # Stage all changes
git add -u                  # Stage modified/deleted only

# Unstaging
git restore --staged <file> # Unstage file
git reset HEAD <file>       # Unstage (older Git)

# Committing
git commit -m "message"     # Commit with message
git commit -am "message"    # Stage and commit tracked files
git commit --amend          # Amend last commit

# Discarding
git restore <file>          # Discard changes
git checkout -- <file>      # Discard (older Git)

# Viewing
git status                  # Show status
git diff                    # Show unstaged changes
git diff --staged           # Show staged changes
git log                     # Show history
```

## Next Steps

Once you've completed all exercises in this module, proceed to:
- **06-branching-strategies**: Learn branch management and strategies

## Resources

- Git Staging Documentation: https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository
- Commit Message Guidelines: https://chris.beams.io/posts/git-commit/

---

**Completion Time**: 3-4 hours  
**Difficulty Level**: Intermediate  
**Prerequisites**: Modules 01-04 completed
