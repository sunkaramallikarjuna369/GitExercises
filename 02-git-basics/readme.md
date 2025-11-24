# Git Basics - Fundamental Commands and Concepts

## Overview
This module covers the fundamental Git commands and concepts that form the foundation of version control. Mastering these basics is essential for all Git workflows in enterprise environments.

## Learning Objectives
- Understand Git's three-tree architecture (working directory, staging area, repository)
- Master basic Git commands for daily use
- Learn to track file changes effectively
- Understand Git's data model and object types
- Navigate and inspect repository state

## Prerequisites
- Completed Module 01: Git Installation
- Git installed and configured on your system
- Basic command line knowledge

## Core Concepts

### The Three Trees of Git

1. **Working Directory**: Your actual files on disk
2. **Staging Area (Index)**: Prepared snapshot for next commit
3. **Repository (.git directory)**: Committed snapshots and history

```
Working Directory  →  Staging Area  →  Repository
     (edit)       →     (add)       →   (commit)
```

### Git Object Model

- **Blob**: File content
- **Tree**: Directory structure
- **Commit**: Snapshot with metadata
- **Tag**: Named reference to a commit

## Essential Git Commands

### Exercise 1: Initialize a Repository

```bash
# Create a new project directory
mkdir my-first-project
cd my-first-project

# Initialize Git repository
git init

# Verify initialization
ls -la
# You should see a .git directory

# Check repository status
git status
```

**Expected Output:**
```
Initialized empty Git repository in /path/to/my-first-project/.git/
On branch main
No commits yet
nothing to commit (create/copy files and use "git add" to track)
```

### Exercise 2: Understanding Git Status

```bash
# Check current status
git status

# Create a new file
echo "# My First Project" > README.md

# Check status again
git status

# Create multiple files
echo "console.log('Hello');" > app.js
echo "body { margin: 0; }" > style.css
mkdir src
echo "export const name = 'Project';" > src/config.js

# Check status with all files
git status
```

**Understanding Status Output:**
- **Untracked files**: New files Git doesn't know about
- **Changes not staged**: Modified tracked files
- **Changes to be committed**: Files in staging area

### Exercise 3: Adding Files to Staging Area

```bash
# Add a single file
git add README.md

# Check status
git status

# Add multiple specific files
git add app.js style.css

# Add all files in a directory
git add src/

# Check status
git status

# Add all files (use with caution)
git add .

# Check final status
git status
```

**Best Practices:**
- Review changes before adding: `git diff`
- Add specific files rather than using `git add .`
- Use `.gitignore` to exclude unwanted files

### Exercise 4: Making Your First Commit

```bash
# Commit staged changes
git commit -m "Initial commit: Add project files"

# View commit history
git log

# View compact log
git log --oneline

# View detailed commit information
git show
```

**Commit Message Best Practices:**
```bash
# Good commit messages:
git commit -m "Add user authentication module"
git commit -m "Fix: Resolve null pointer exception in login"
git commit -m "Refactor: Extract database connection logic"

# Bad commit messages (avoid):
git commit -m "updates"
git commit -m "fix"
git commit -m "asdf"
```

### Exercise 5: Viewing Changes

```bash
# Modify a file
echo "## Getting Started" >> README.md

# View unstaged changes
git diff

# Stage the change
git add README.md

# View staged changes
git diff --staged
# or
git diff --cached

# View all changes (staged and unstaged)
git diff HEAD
```

**Understanding Diff Output:**
```diff
--- a/README.md    (old version)
+++ b/README.md    (new version)
@@ -1 +1,2 @@      (line numbers)
 # My First Project
+## Getting Started  (added line)
```

### Exercise 6: Commit Workflow Practice

```bash
# Make multiple changes
echo "const version = '1.0.0';" >> app.js
echo "h1 { color: blue; }" >> style.css
echo "// TODO: Add tests" > src/tests.js

# View all changes
git status

# Add and commit in stages
git add app.js
git commit -m "Update app version to 1.0.0"

git add style.css
git commit -m "Add h1 styling"

git add src/tests.js
git commit -m "Add tests placeholder file"

# View commit history
git log --oneline
```

### Exercise 7: Viewing Commit History

```bash
# Basic log
git log

# Compact one-line format
git log --oneline

# Show last N commits
git log -3

# Show commits with diff
git log -p

# Show commits with stats
git log --stat

# Graphical representation
git log --graph --oneline --all

# Filter by author
git log --author="Your Name"

# Filter by date
git log --since="2 weeks ago"
git log --after="2024-01-01" --before="2024-12-31"

# Filter by commit message
git log --grep="fix"

# Show commits affecting specific file
git log -- README.md
```

### Exercise 8: Viewing Specific Commits

```bash
# Show latest commit
git show

# Show specific commit (use commit hash from git log)
git show <commit-hash>

# Show specific file in a commit
git show <commit-hash>:path/to/file

# Show commit with word diff
git show --word-diff

# Show commit statistics
git show --stat
```

### Exercise 9: Working with .gitignore

```bash
# Create .gitignore file
cat > .gitignore << EOF
# Dependencies
node_modules/
vendor/

# Build outputs
dist/
build/
*.exe
*.dll

# IDE files
.vscode/
.idea/
*.swp
*.swo

# OS files
.DS_Store
Thumbs.db

# Environment files
.env
.env.local

# Logs
*.log
logs/

# Temporary files
*.tmp
temp/
EOF

# Create some files that should be ignored
mkdir node_modules
echo "test" > node_modules/package.json
echo "SECRET=12345" > .env
echo "debug info" > debug.log

# Check status (ignored files won't appear)
git status

# Add and commit .gitignore
git add .gitignore
git commit -m "Add .gitignore file"

# Force add an ignored file (if really needed)
git add -f .env
```

**Common .gitignore Patterns:**
```gitignore
# Ignore specific file
config.local.js

# Ignore all files with extension
*.log

# Ignore directory
node_modules/

# Ignore files in any directory
**/temp

# Negate pattern (don't ignore)
!important.log

# Ignore files only in root
/TODO.txt
```

### Exercise 10: Removing and Moving Files

```bash
# Create a file to remove
echo "temporary" > temp.txt
git add temp.txt
git commit -m "Add temp file"

# Remove file from Git and filesystem
git rm temp.txt
git status
git commit -m "Remove temp file"

# Remove file from Git but keep in filesystem
echo "local-config" > local.txt
git add local.txt
git commit -m "Add local config"
git rm --cached local.txt
git commit -m "Stop tracking local config"

# Move/rename a file
git mv app.js main.js
git status
git commit -m "Rename app.js to main.js"

# This is equivalent to:
# mv app.js main.js
# git rm app.js
# git add main.js
```

### Exercise 11: Checking File History

```bash
# View file history
git log -- README.md

# View file history with diffs
git log -p -- README.md

# View who changed each line (blame)
git blame README.md

# View blame with more context
git blame -L 1,10 README.md

# View file at specific commit
git show <commit-hash>:README.md

# View file differences between commits
git diff <commit1> <commit2> -- README.md
```

### Exercise 12: Comparing Commits

```bash
# Compare working directory with last commit
git diff HEAD

# Compare working directory with specific commit
git diff <commit-hash>

# Compare two commits
git diff <commit1> <commit2>

# Compare branches
git diff main..feature-branch

# Show only file names that changed
git diff --name-only <commit1> <commit2>

# Show statistics
git diff --stat <commit1> <commit2>
```

## Advanced Basic Commands

### Exercise 13: Amending Commits

```bash
# Make a commit
echo "Version 1.0" > version.txt
git add version.txt
git commit -m "Add version file"

# Realize you forgot something
echo "Release Date: 2024" >> version.txt
git add version.txt

# Amend the previous commit
git commit --amend -m "Add version file with release date"

# Amend without changing message
git commit --amend --no-edit

# View the result
git log --oneline
```

**Warning**: Only amend commits that haven't been pushed to shared repositories!

### Exercise 14: Viewing Repository Information

```bash
# Show remote repositories
git remote -v

# Show branch information
git branch -v

# Show all branches (including remote)
git branch -a

# Show repository configuration
git config --list

# Show repository statistics
git count-objects -v

# Show repository size
du -sh .git

# Verify repository integrity
git fsck
```

### Exercise 15: Using Git Aliases for Efficiency

```bash
# Create useful aliases
git config --global alias.st "status"
git config --global alias.co "checkout"
git config --global alias.br "branch"
git config --global alias.ci "commit"
git config --global alias.last "log -1 HEAD"
git config --global alias.unstage "reset HEAD --"
git config --global alias.visual "log --graph --oneline --all --decorate"
git config --global alias.amend "commit --amend --no-edit"

# Use aliases
git st
git visual
git last
```

## Practical Exercises

### Exercise 16: Complete Workflow Simulation

```bash
# 1. Create a new project
mkdir blog-project
cd blog-project
git init

# 2. Create initial files
echo "# Blog Project" > README.md
echo "<!DOCTYPE html><html><body><h1>Blog</h1></body></html>" > index.html
echo "body { font-family: Arial; }" > style.css

# 3. Create .gitignore
echo "*.log" > .gitignore
echo ".env" >> .gitignore

# 4. Stage and commit
git add .
git commit -m "Initial commit: Add blog structure"

# 5. Make changes
echo "<p>Welcome to my blog</p>" >> index.html
echo "p { color: #333; }" >> style.css

# 6. Review changes
git status
git diff

# 7. Commit changes separately
git add index.html
git commit -m "Add welcome message"

git add style.css
git commit -m "Add paragraph styling"

# 8. View history
git log --oneline --graph

# 9. Check specific file history
git log -- index.html
```

### Exercise 17: Handling Mistakes

```bash
# Create a file with wrong content
echo "Wrong content" > article.md
git add article.md
git commit -m "Add article"

# Realize the mistake - amend the commit
echo "Correct content" > article.md
git add article.md
git commit --amend -m "Add article with correct content"

# Verify
git show
```

### Exercise 18: Working with Multiple Files

```bash
# Create multiple files
mkdir posts
echo "Post 1" > posts/post1.md
echo "Post 2" > posts/post2.md
echo "Post 3" > posts/post3.md

# Add all files in directory
git add posts/

# Check what will be committed
git status

# Commit
git commit -m "Add initial blog posts"

# Modify multiple files
echo "Updated" >> posts/post1.md
echo "Updated" >> posts/post2.md

# View changes in all files
git diff

# Add and commit all changes
git add posts/
git commit -m "Update posts 1 and 2"
```

### Exercise 19: Exploring Git Objects

```bash
# View Git objects
ls .git/objects/

# Find commit hash
git log --oneline

# View commit object
git cat-file -p <commit-hash>

# View tree object
git cat-file -p <tree-hash>

# View blob object
git cat-file -p <blob-hash>

# Check object type
git cat-file -t <object-hash>
```

### Exercise 20: Repository Inspection

```bash
# Show repository summary
git show-ref

# Show all commits reachable from HEAD
git rev-list HEAD

# Count commits
git rev-list --count HEAD

# Show commit graph
git log --graph --all --oneline --decorate

# Show file tree at specific commit
git ls-tree -r <commit-hash>

# Show files tracked by Git
git ls-files
```

## Common Scenarios and Solutions

### Scenario 1: Accidentally Added Wrong File

```bash
# Added wrong file
git add wrong-file.txt

# Remove from staging area
git reset HEAD wrong-file.txt
# or
git restore --staged wrong-file.txt
```

### Scenario 2: Want to See What Changed

```bash
# See changes before staging
git diff

# See changes after staging
git diff --staged

# See changes in specific file
git diff README.md
```

### Scenario 3: Forgot What You Committed

```bash
# Show last commit
git show

# Show last 3 commits
git log -3

# Show what changed in last commit
git show HEAD
```

### Scenario 4: Need to Find When Something Changed

```bash
# Search commit messages
git log --grep="feature"

# Search code changes
git log -S "function_name"

# Search by author
git log --author="John"
```

## Best Practices for Git Basics

1. **Commit Often**: Make small, logical commits
2. **Write Clear Messages**: Describe what and why, not how
3. **Review Before Committing**: Use `git diff` and `git status`
4. **Use .gitignore**: Don't track generated or sensitive files
5. **Keep Commits Atomic**: One logical change per commit
6. **Don't Commit Broken Code**: Ensure code works before committing
7. **Use Meaningful File Names**: Clear, descriptive names
8. **Check Status Frequently**: Know your repository state

## Commit Message Conventions

### Standard Format:
```
<type>: <subject>

<body>

<footer>
```

### Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting)
- `refactor`: Code refactoring
- `test`: Adding tests
- `chore`: Maintenance tasks

### Examples:
```bash
git commit -m "feat: Add user login functionality"
git commit -m "fix: Resolve memory leak in data processing"
git commit -m "docs: Update API documentation"
git commit -m "refactor: Simplify authentication logic"
```

## Validation Checklist

Before proceeding to the next module, ensure you can:

- ✓ Initialize a Git repository
- ✓ Check repository status
- ✓ Add files to staging area
- ✓ Make commits with meaningful messages
- ✓ View commit history
- ✓ View file changes (diff)
- ✓ Create and use .gitignore
- ✓ Remove and rename files with Git
- ✓ Amend commits
- ✓ View file history and blame
- ✓ Use basic Git aliases
- ✓ Understand Git's three-tree architecture

## Quick Reference

```bash
# Initialize
git init

# Status
git status

# Add files
git add <file>
git add .

# Commit
git commit -m "message"
git commit --amend

# View history
git log
git log --oneline
git log --graph

# View changes
git diff
git diff --staged
git show

# Remove/Move
git rm <file>
git mv <old> <new>

# File history
git log -- <file>
git blame <file>
```

## Next Steps

Once you've completed all exercises in this module, proceed to:
- **03-git-configuration**: Advanced Git configuration and customization

## Resources

- Git Basics Documentation: https://git-scm.com/book/en/v2/Git-Basics-Getting-a-Git-Repository
- Git Reference: https://git-scm.com/docs
- Interactive Git Tutorial: https://learngitbranching.js.org/

---

**Completion Time**: 2-3 hours  
**Difficulty Level**: Beginner  
**Prerequisites**: Module 01 completed
