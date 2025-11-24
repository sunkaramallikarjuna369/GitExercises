# Repository Initialization - Creating and Cloning Repositories

## Overview
This module covers all aspects of creating and cloning Git repositories, including local initialization, cloning from remote sources, and understanding repository structure.

## Learning Objectives
- Initialize new Git repositories
- Clone existing repositories
- Understand repository structure
- Configure new repositories properly
- Work with bare repositories
- Clone with different protocols (HTTPS, SSH, Git)

## Prerequisites
- Completed Modules 01-03
- Understanding of basic Git commands
- Git properly configured

## Repository Structure

### Understanding .git Directory

```
.git/
├── HEAD              # Points to current branch
├── config            # Repository configuration
├── description       # Repository description
├── hooks/            # Git hooks scripts
├── info/             # Global exclude file
├── objects/          # Git objects (commits, trees, blobs)
├── refs/             # References (branches, tags)
│   ├── heads/        # Local branches
│   ├── remotes/      # Remote branches
│   └── tags/         # Tags
├── logs/             # Reference logs
└── index             # Staging area
```

## Initializing Repositories

### Exercise 1: Basic Repository Initialization

```bash
# Create a new directory
mkdir my-project
cd my-project

# Initialize Git repository
git init

# Verify initialization
ls -la
# You should see .git directory

# Check repository status
git status

# View .git directory structure
ls -la .git/

# Check initial branch
git branch
# Note: No branches until first commit
```

### Exercise 2: Initialize with Specific Branch Name

```bash
# Initialize with custom default branch
mkdir project-main
cd project-main
git init --initial-branch=main

# Or using short form
mkdir project-develop
cd project-develop
git init -b develop

# Verify branch name
git branch --show-current
```

### Exercise 3: Initialize with Template

```bash
# Create a template directory
mkdir -p ~/.git-templates/hooks

# Create a pre-commit hook template
cat > ~/.git-templates/hooks/pre-commit << 'EOF'
#!/bin/bash
echo "Running pre-commit hook..."
# Add your checks here
EOF

chmod +x ~/.git-templates/hooks/pre-commit

# Configure Git to use template
git config --global init.templateDir ~/.git-templates

# Initialize new repository with template
mkdir templated-project
cd templated-project
git init

# Verify hook was copied
ls -la .git/hooks/
```

### Exercise 4: Initialize Bare Repository

```bash
# Create bare repository (no working directory)
mkdir my-project.git
cd my-project.git
git init --bare

# Verify it's bare
ls -la
# No .git directory, contents are at root level

# Check configuration
git config --local core.bare
# Should output: true

# Bare repositories are used as central repositories
# They cannot have files checked out
```

## Cloning Repositories

### Exercise 5: Clone via HTTPS

```bash
# Basic clone
git clone https://github.com/user/repository.git

# Clone to specific directory
git clone https://github.com/user/repository.git my-repo

# Clone specific branch
git clone -b develop https://github.com/user/repository.git

# Clone with depth (shallow clone)
git clone --depth 1 https://github.com/user/repository.git

# Clone single branch only
git clone --single-branch --branch main https://github.com/user/repository.git
```

### Exercise 6: Clone via SSH

```bash
# Clone using SSH (requires SSH key setup)
git clone git@github.com:user/repository.git

# Clone to specific directory
git clone git@github.com:user/repository.git my-ssh-repo

# Clone specific branch
git clone -b feature-branch git@github.com:user/repository.git
```

### Exercise 7: Shallow Cloning

```bash
# Clone only latest commit
git clone --depth 1 https://github.com/user/repository.git

# Clone last 5 commits
git clone --depth 5 https://github.com/user/repository.git

# Clone since specific date
git clone --shallow-since=2024-01-01 https://github.com/user/repository.git

# Convert shallow clone to full
cd repository
git fetch --unshallow

# Check if repository is shallow
git rev-parse --is-shallow-repository
```

### Exercise 8: Partial Cloning

```bash
# Clone without blobs (Git 2.19+)
git clone --filter=blob:none https://github.com/user/repository.git

# Clone without trees
git clone --filter=tree:0 https://github.com/user/repository.git

# Clone with blob size limit
git clone --filter=blob:limit=1m https://github.com/user/repository.git

# Useful for large repositories
# Objects are fetched on demand
```

### Exercise 9: Clone with Submodules

```bash
# Clone repository with submodules
git clone --recursive https://github.com/user/repository.git

# Or clone and then initialize submodules
git clone https://github.com/user/repository.git
cd repository
git submodule update --init --recursive

# Clone with specific submodule depth
git clone --recursive --shallow-submodules https://github.com/user/repository.git
```

### Exercise 10: Mirror Cloning

```bash
# Create mirror clone (includes all refs)
git clone --mirror https://github.com/user/repository.git repository-mirror.git

# Mirror is a bare repository with all refs
cd repository-mirror.git
ls -la

# Update mirror
git remote update

# Mirror clones are useful for backups and migrations
```

## Post-Clone Configuration

### Exercise 11: Configure Cloned Repository

```bash
# Clone a repository
git clone https://github.com/user/repository.git
cd repository

# Set user identity for this repository
git config --local user.name "Your Name"
git config --local user.email "your.email@company.com"

# View remote configuration
git remote -v

# View all branches (including remote)
git branch -a

# View repository configuration
git config --local --list

# Check repository info
git remote show origin
```

### Exercise 12: Add Multiple Remotes

```bash
# Clone repository
git clone https://github.com/user/repository.git
cd repository

# Add additional remote
git remote add upstream https://github.com/original/repository.git

# Add another remote (e.g., for deployment)
git remote add production https://git.company.com/repository.git

# View all remotes
git remote -v

# Fetch from specific remote
git fetch upstream

# View remote details
git remote show upstream
```

## Advanced Initialization Scenarios

### Exercise 13: Initialize Existing Project

```bash
# You have an existing project without Git
cd existing-project

# Initialize Git
git init

# Create .gitignore
cat > .gitignore << EOF
node_modules/
.env
*.log
dist/
EOF

# Add all files
git add .

# Make initial commit
git commit -m "Initial commit: Import existing project"

# Add remote
git remote add origin https://github.com/user/repository.git

# Push to remote
git push -u origin main
```

### Exercise 14: Convert Directory to Git Repository

```bash
# Navigate to directory
cd my-existing-code

# Initialize
git init

# Check what files exist
ls -la

# Create appropriate .gitignore
# (depends on your project type)

# Stage files
git add .

# Review what will be committed
git status

# Make initial commit
git commit -m "Initial commit"

# Optionally add remote
git remote add origin <repository-url>
```

### Exercise 15: Initialize Monorepo

```bash
# Create monorepo structure
mkdir monorepo
cd monorepo
git init

# Create project structure
mkdir -p packages/app1
mkdir -p packages/app2
mkdir -p packages/shared

# Create package files
echo "# App 1" > packages/app1/README.md
echo "# App 2" > packages/app2/README.md
echo "# Shared" > packages/shared/README.md

# Create root .gitignore
cat > .gitignore << EOF
node_modules/
.env
*.log
dist/
build/
EOF

# Add and commit
git add .
git commit -m "Initial monorepo structure"
```

## Working with Bare Repositories

### Exercise 16: Create and Use Bare Repository

```bash
# Create bare repository (acts as central repo)
mkdir -p ~/git-repos/project.git
cd ~/git-repos/project.git
git init --bare

# Clone from bare repository
cd ~
git clone ~/git-repos/project.git project-work

# Work in cloned repository
cd project-work
echo "# Project" > README.md
git add README.md
git commit -m "Initial commit"

# Push to bare repository
git push origin main

# Clone again from bare repository (simulating another developer)
cd ~
git clone ~/git-repos/project.git project-work2

# Verify both clones have the same content
cd project-work2
cat README.md
```

### Exercise 17: Migrate to Bare Repository

```bash
# You have a regular repository
cd my-project

# Create bare repository from it
cd ..
git clone --bare my-project my-project.git

# Verify it's bare
cd my-project.git
git config core.bare
# Should output: true

# Now you can use my-project.git as central repository
```

## Repository Templates

### Exercise 18: Create Project Template

```bash
# Create template repository structure
mkdir -p ~/project-template
cd ~/project-template

# Create standard files
cat > README.md << EOF
# Project Name

## Description
Brief description

## Installation
\`\`\`bash
npm install
\`\`\`

## Usage
\`\`\`bash
npm start
\`\`\`
EOF

cat > .gitignore << EOF
node_modules/
.env
*.log
dist/
.DS_Store
EOF

cat > LICENSE << EOF
MIT License
Copyright (c) 2024
EOF

# Create directory structure
mkdir -p src tests docs

# Initialize and commit
git init
git add .
git commit -m "Initial template commit"

# Use template for new project
cd ~
git clone ~/project-template new-project
cd new-project
rm -rf .git
git init
# Now customize for your project
```

## Cloning Strategies

### Exercise 19: Clone Large Repository Efficiently

```bash
# Strategy 1: Shallow clone
git clone --depth 1 --single-branch --branch main \
  https://github.com/large/repository.git

# Strategy 2: Partial clone
git clone --filter=blob:none \
  https://github.com/large/repository.git

# Strategy 3: Sparse checkout (clone only specific directories)
git clone --filter=blob:none --sparse \
  https://github.com/large/repository.git
cd repository
git sparse-checkout init --cone
git sparse-checkout set src/important-module

# Strategy 4: Bundle clone (if you have a bundle file)
git clone repository.bundle my-repo
```

### Exercise 20: Clone with Authentication

```bash
# Clone with username in URL (will prompt for password)
git clone https://username@github.com/user/private-repo.git

# Clone using credential helper
git config --global credential.helper manager
git clone https://github.com/user/private-repo.git

# Clone using SSH (recommended for private repos)
git clone git@github.com:user/private-repo.git

# Clone using personal access token
git clone https://TOKEN@github.com/user/private-repo.git
```

## Troubleshooting

### Common Issues and Solutions

```bash
# Issue: Permission denied when cloning
# Solution: Check SSH keys or use HTTPS
ssh -T git@github.com  # Test SSH connection
git clone https://github.com/user/repo.git  # Use HTTPS instead

# Issue: Repository not found
# Solution: Verify URL and access permissions
git ls-remote https://github.com/user/repo.git

# Issue: Clone is too slow
# Solution: Use shallow clone
git clone --depth 1 https://github.com/user/repo.git

# Issue: SSL certificate problem
# Solution: Update certificates or temporarily disable verification
git config --global http.sslVerify false  # Not recommended
# Better: Update CA certificates

# Issue: Clone fails due to large files
# Solution: Use Git LFS or partial clone
git lfs install
git clone https://github.com/user/repo.git
```

## Best Practices

### Repository Initialization Best Practices

1. **Always create .gitignore first**: Before initial commit
2. **Use meaningful initial commit message**: "Initial commit: Project setup"
3. **Set up README.md early**: Document project from the start
4. **Configure user identity**: Especially for work projects
5. **Choose appropriate default branch name**: main, master, develop
6. **Initialize with template**: For consistent project structure
7. **Don't commit sensitive data**: Use .gitignore and .env files

### Cloning Best Practices

1. **Use SSH for private repositories**: More secure than HTTPS
2. **Clone to organized directory structure**: ~/projects/company/repo
3. **Use shallow clones for CI/CD**: Faster builds
4. **Configure immediately after cloning**: Set user identity
5. **Verify remote URLs**: Ensure correct repository
6. **Use --recursive for submodules**: Don't forget submodules
7. **Consider partial clones for large repos**: Save bandwidth and disk space

## Practical Scenarios

### Scenario 1: Start New Project from Scratch

```bash
# Create project directory
mkdir awesome-project
cd awesome-project

# Initialize Git
git init -b main

# Create initial files
echo "# Awesome Project" > README.md
echo "node_modules/" > .gitignore
echo "console.log('Hello');" > index.js

# Initial commit
git add .
git commit -m "Initial commit: Project setup"

# Create remote repository (on GitHub/GitLab)
# Then add remote
git remote add origin https://github.com/user/awesome-project.git
git push -u origin main
```

### Scenario 2: Fork and Clone Workflow

```bash
# Fork repository on GitHub (via web interface)

# Clone your fork
git clone https://github.com/your-username/forked-repo.git
cd forked-repo

# Add upstream remote
git remote add upstream https://github.com/original/repo.git

# Verify remotes
git remote -v

# Fetch from upstream
git fetch upstream

# Create feature branch
git checkout -b feature-branch

# Make changes and push to your fork
git push origin feature-branch
```

### Scenario 3: Clone for Code Review

```bash
# Clone repository for review
git clone --depth 1 https://github.com/user/repo.git review-repo
cd review-repo

# Checkout specific branch or PR
git fetch origin pull/123/head:pr-123
git checkout pr-123

# Review code
git log --oneline
git diff main...pr-123

# Clean up after review
cd ..
rm -rf review-repo
```

## Validation Checklist

Before proceeding to the next module, ensure you can:

- ✓ Initialize a new Git repository
- ✓ Initialize with specific branch name
- ✓ Create bare repositories
- ✓ Clone repositories via HTTPS
- ✓ Clone repositories via SSH
- ✓ Perform shallow clones
- ✓ Clone with submodules
- ✓ Configure cloned repositories
- ✓ Add multiple remotes
- ✓ Understand repository structure
- ✓ Use repository templates
- ✓ Troubleshoot cloning issues

## Quick Reference

```bash
# Initialize
git init
git init -b main
git init --bare

# Clone
git clone <url>
git clone <url> <directory>
git clone -b <branch> <url>
git clone --depth 1 <url>
git clone --recursive <url>

# Repository info
git remote -v
git remote show origin
git branch -a
ls -la .git/
```

## Next Steps

Once you've completed all exercises in this module, proceed to:
- **05-staging-and-commits**: Master the commit workflow

## Resources

- Git Repository Documentation: https://git-scm.com/book/en/v2/Git-Basics-Getting-a-Git-Repository
- Git Clone Documentation: https://git-scm.com/docs/git-clone

---

**Completion Time**: 2-3 hours  
**Difficulty Level**: Beginner to Intermediate  
**Prerequisites**: Modules 01-03 completed
