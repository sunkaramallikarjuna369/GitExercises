# Git Hooks - Automating Git Workflows

## Overview
This module covers Git hooks, scripts that run automatically at specific points in the Git workflow, enabling automation, validation, and enforcement of standards.

## Learning Objectives
- Understand Git hooks types and lifecycle
- Create and manage client-side hooks
- Implement server-side hooks
- Use hooks for automation and validation
- Share hooks across teams
- Troubleshoot hook issues

## Prerequisites
- Completed Modules 01-16
- Basic shell scripting knowledge
- Understanding of Git workflow
- Familiarity with automation concepts

## Understanding Git Hooks

### What are Git Hooks?

Git hooks are scripts that Git executes before or after events such as commit, push, and receive. They're stored in `.git/hooks/` directory.

### Exercise 1: Exploring Hooks Directory

```bash
# Initialize repository
mkdir hooks-demo
cd hooks-demo
git init

# View hooks directory
ls -la .git/hooks/

# View sample hooks
cat .git/hooks/pre-commit.sample
cat .git/hooks/commit-msg.sample

# Hooks are disabled by default (have .sample extension)
# Remove .sample to enable
```

### Exercise 2: Hook Types Overview

```bash
# Client-side hooks (run on local operations)
# - pre-commit: Before commit is created
# - prepare-commit-msg: Before commit message editor
# - commit-msg: After commit message is entered
# - post-commit: After commit is created
# - pre-rebase: Before rebase
# - post-checkout: After checkout
# - post-merge: After merge
# - pre-push: Before push

# Server-side hooks (run on remote operations)
# - pre-receive: Before refs are updated
# - update: Once per ref being updated
# - post-receive: After refs are updated
# - post-update: After all refs are updated

# List all hook types
ls .git/hooks/*.sample | sed 's/.sample$//'
```

## Client-Side Hooks

### Exercise 3: Pre-Commit Hook

```bash
# Create pre-commit hook
cat > .git/hooks/pre-commit << 'EOF'
#!/bin/bash

echo "Running pre-commit hook..."

# Check for console.log statements
if git diff --cached --name-only | grep -E '\.(js|ts)$' | xargs grep -n 'console.log' 2>/dev/null; then
    echo "Error: console.log statements found. Please remove them."
    exit 1
fi

echo "Pre-commit checks passed!"
exit 0
EOF

# Make executable
chmod +x .git/hooks/pre-commit

# Test hook
echo "console.log('test');" > test.js
git add test.js
git commit -m "Test commit"  # Should fail

# Remove console.log and try again
echo "// clean code" > test.js
git add test.js
git commit -m "Test commit"  # Should succeed
```

### Exercise 4: Commit-Msg Hook

```bash
# Create commit-msg hook to enforce format
cat > .git/hooks/commit-msg << 'EOF'
#!/bin/bash

commit_msg_file=$1
commit_msg=$(cat "$commit_msg_file")

# Enforce conventional commits format
# feat: description
# fix: description
# docs: description
# etc.

if ! echo "$commit_msg" | grep -qE '^(feat|fix|docs|style|refactor|test|chore)(\(.+\))?: .+'; then
    echo "Error: Commit message must follow conventional commits format"
    echo "Examples:"
    echo "  feat: add new feature"
    echo "  fix: resolve bug"
    echo "  docs: update readme"
    exit 1
fi

echo "Commit message format valid!"
exit 0
EOF

chmod +x .git/hooks/commit-msg

# Test hook
git commit -m "invalid message"  # Should fail
git commit -m "feat: add feature"  # Should succeed
```

### Exercise 5: Pre-Push Hook

```bash
# Create pre-push hook
cat > .git/hooks/pre-push << 'EOF'
#!/bin/bash

echo "Running pre-push hook..."

# Run tests before push
if command -v npm &> /dev/null; then
    echo "Running tests..."
    npm test
    if [ $? -ne 0 ]; then
        echo "Error: Tests failed. Push aborted."
        exit 1
    fi
fi

# Check branch name
current_branch=$(git symbolic-ref --short HEAD)
if [ "$current_branch" = "main" ] || [ "$current_branch" = "master" ]; then
    echo "Error: Direct push to $current_branch is not allowed."
    echo "Please create a feature branch and submit a PR."
    exit 1
fi

echo "Pre-push checks passed!"
exit 0
EOF

chmod +x .git/hooks/pre-push

# Test hook
git checkout -b feature/test
echo "change" > file.txt
git add file.txt
git commit -m "feat: test change"
git push origin feature/test  # Should run tests and succeed

git checkout main
git push origin main  # Should fail (direct push to main)
```

### Exercise 6: Post-Commit Hook

```bash
# Create post-commit hook for notifications
cat > .git/hooks/post-commit << 'EOF'
#!/bin/bash

# Get commit info
commit_hash=$(git rev-parse HEAD)
commit_msg=$(git log -1 --pretty=%B)
author=$(git log -1 --pretty=%an)

echo "================================"
echo "Commit created successfully!"
echo "Hash: $commit_hash"
echo "Author: $author"
echo "Message: $commit_msg"
echo "================================"

# Could send notification, update issue tracker, etc.
EOF

chmod +x .git/hooks/post-commit

# Test hook
echo "test" > file.txt
git add file.txt
git commit -m "feat: test post-commit hook"
# Should display commit info
```

### Exercise 7: Prepare-Commit-Msg Hook

```bash
# Create prepare-commit-msg hook
cat > .git/hooks/prepare-commit-msg << 'EOF'
#!/bin/bash

commit_msg_file=$1
commit_source=$2
sha=$3

# Add branch name to commit message
branch_name=$(git symbolic-ref --short HEAD 2>/dev/null)

# Only add for regular commits (not merge, squash, etc.)
if [ "$commit_source" = "" ]; then
    # Extract ticket number from branch name
    if [[ $branch_name =~ ^feature/([A-Z]+-[0-9]+) ]]; then
        ticket="${BASH_REMATCH[1]}"
        # Prepend ticket to commit message
        echo "[$ticket] $(cat $commit_msg_file)" > $commit_msg_file
    fi
fi
EOF

chmod +x .git/hooks/prepare-commit-msg

# Test hook
git checkout -b feature/JIRA-123-new-feature
echo "test" > file.txt
git add file.txt
git commit -m "add new feature"
# Commit message becomes: [JIRA-123] add new feature
```

## Advanced Hook Techniques

### Exercise 8: Linting Hook

```bash
# Create comprehensive linting hook
cat > .git/hooks/pre-commit << 'EOF'
#!/bin/bash

echo "Running linters..."

# JavaScript/TypeScript linting
if command -v eslint &> /dev/null; then
    echo "Running ESLint..."
    git diff --cached --name-only --diff-filter=ACM | grep -E '\.(js|jsx|ts|tsx)$' | xargs eslint
    if [ $? -ne 0 ]; then
        echo "ESLint failed. Please fix errors."
        exit 1
    fi
fi

# Python linting
if command -v flake8 &> /dev/null; then
    echo "Running flake8..."
    git diff --cached --name-only --diff-filter=ACM | grep '\.py$' | xargs flake8
    if [ $? -ne 0 ]; then
        echo "flake8 failed. Please fix errors."
        exit 1
    fi
fi

# Shell script linting
if command -v shellcheck &> /dev/null; then
    echo "Running shellcheck..."
    git diff --cached --name-only --diff-filter=ACM | grep '\.sh$' | xargs shellcheck
    if [ $? -ne 0 ]; then
        echo "shellcheck failed. Please fix errors."
        exit 1
    fi
fi

echo "All linters passed!"
exit 0
EOF

chmod +x .git/hooks/pre-commit
```

### Exercise 9: Code Formatting Hook

```bash
# Create auto-formatting hook
cat > .git/hooks/pre-commit << 'EOF'
#!/bin/bash

echo "Running code formatters..."

# Format JavaScript/TypeScript with Prettier
if command -v prettier &> /dev/null; then
    echo "Running Prettier..."
    git diff --cached --name-only --diff-filter=ACM | grep -E '\.(js|jsx|ts|tsx|json|css|md)$' | xargs prettier --write
    git diff --cached --name-only --diff-filter=ACM | grep -E '\.(js|jsx|ts|tsx|json|css|md)$' | xargs git add
fi

# Format Python with Black
if command -v black &> /dev/null; then
    echo "Running Black..."
    git diff --cached --name-only --diff-filter=ACM | grep '\.py$' | xargs black
    git diff --cached --name-only --diff-filter=ACM | grep '\.py$' | xargs git add
fi

echo "Code formatting complete!"
exit 0
EOF

chmod +x .git/hooks/pre-commit
```

### Exercise 10: Security Scanning Hook

```bash
# Create security scanning hook
cat > .git/hooks/pre-commit << 'EOF'
#!/bin/bash

echo "Running security checks..."

# Check for secrets
if git diff --cached | grep -iE '(password|api_key|secret|token|private_key).*=.*["\047][^"\047]+["\047]'; then
    echo "Error: Potential secrets detected in commit!"
    echo "Please remove sensitive data before committing."
    exit 1
fi

# Check for common sensitive files
sensitive_files=".env .env.local .env.production credentials.json secrets.yaml"
for file in $sensitive_files; do
    if git diff --cached --name-only | grep -q "^$file$"; then
        echo "Error: Attempting to commit sensitive file: $file"
        exit 1
    fi
done

# Run security scanner if available
if command -v gitleaks &> /dev/null; then
    echo "Running gitleaks..."
    gitleaks protect --staged
    if [ $? -ne 0 ]; then
        echo "Gitleaks found potential secrets!"
        exit 1
    fi
fi

echo "Security checks passed!"
exit 0
EOF

chmod +x .git/hooks/pre-commit
```

### Exercise 11: Testing Hook

```bash
# Create comprehensive testing hook
cat > .git/hooks/pre-push << 'EOF'
#!/bin/bash

echo "Running tests before push..."

# Run unit tests
if [ -f "package.json" ]; then
    echo "Running npm tests..."
    npm test
    if [ $? -ne 0 ]; then
        echo "Tests failed!"
        exit 1
    fi
fi

# Run Python tests
if [ -f "pytest.ini" ] || [ -f "setup.py" ]; then
    echo "Running pytest..."
    pytest
    if [ $? -ne 0 ]; then
        echo "Tests failed!"
        exit 1
    fi
fi

# Run integration tests
if [ -f "test/integration.sh" ]; then
    echo "Running integration tests..."
    ./test/integration.sh
    if [ $? -ne 0 ]; then
        echo "Integration tests failed!"
        exit 1
    fi
fi

echo "All tests passed!"
exit 0
EOF

chmod +x .git/hooks/pre-push
```

## Server-Side Hooks

### Exercise 12: Pre-Receive Hook

```bash
# Create pre-receive hook (on server)
cat > .git/hooks/pre-receive << 'EOF'
#!/bin/bash

# Read stdin (old-sha new-sha ref-name)
while read oldrev newrev refname; do
    # Prevent force push
    if [ "$oldrev" != "0000000000000000000000000000000000000000" ]; then
        # Check if this is a force push
        if ! git merge-base --is-ancestor $oldrev $newrev; then
            echo "Error: Force push detected and rejected!"
            echo "Ref: $refname"
            exit 1
        fi
    fi
    
    # Prevent deletion of protected branches
    if [ "$newrev" = "0000000000000000000000000000000000000000" ]; then
        branch_name=$(echo $refname | sed 's/refs\/heads\///')
        if [ "$branch_name" = "main" ] || [ "$branch_name" = "master" ]; then
            echo "Error: Cannot delete protected branch: $branch_name"
            exit 1
        fi
    fi
done

exit 0
EOF

chmod +x .git/hooks/pre-receive
```

### Exercise 13: Update Hook

```bash
# Create update hook (runs per ref)
cat > .git/hooks/update << 'EOF'
#!/bin/bash

refname=$1
oldrev=$2
newrev=$3

# Extract branch name
branch=$(echo $refname | sed 's/refs\/heads\///')

# Enforce branch naming convention
if ! echo "$branch" | grep -qE '^(main|master|develop|release/.*|hotfix/.*|feature/.*)$'; then
    echo "Error: Invalid branch name: $branch"
    echo "Must match: main, master, develop, release/*, hotfix/*, feature/*"
    exit 1
fi

# Require signed commits on main
if [ "$branch" = "main" ]; then
    # Check if commits are signed
    for commit in $(git rev-list $oldrev..$newrev); do
        if ! git verify-commit $commit 2>/dev/null; then
            echo "Error: Unsigned commit detected on main branch"
            echo "Commit: $commit"
            echo "All commits to main must be signed"
            exit 1
        fi
    done
fi

exit 0
EOF

chmod +x .git/hooks/update
```

### Exercise 14: Post-Receive Hook

```bash
# Create post-receive hook for notifications
cat > .git/hooks/post-receive << 'EOF'
#!/bin/bash

# Read stdin
while read oldrev newrev refname; do
    branch=$(echo $refname | sed 's/refs\/heads\///')
    
    echo "Push received to branch: $branch"
    
    # Trigger CI/CD
    if [ "$branch" = "main" ]; then
        echo "Triggering production deployment..."
        # curl -X POST https://ci.example.com/deploy/production
    elif [ "$branch" = "develop" ]; then
        echo "Triggering staging deployment..."
        # curl -X POST https://ci.example.com/deploy/staging
    fi
    
    # Send notification
    commits=$(git rev-list $oldrev..$newrev --pretty=oneline)
    echo "New commits:"
    echo "$commits"
    
    # Could send to Slack, email, etc.
done

exit 0
EOF

chmod +x .git/hooks/post-receive
```

## Sharing Hooks

### Exercise 15: Version Control Hooks

```bash
# Hooks in .git/hooks are not version controlled
# Create hooks directory in repository
mkdir -p hooks

# Create hook script
cat > hooks/pre-commit << 'EOF'
#!/bin/bash
echo "Running pre-commit checks..."
npm run lint
npm run test
EOF

chmod +x hooks/pre-commit

# Create installation script
cat > hooks/install.sh << 'EOF'
#!/bin/bash

echo "Installing Git hooks..."

# Copy hooks to .git/hooks
cp hooks/* .git/hooks/

echo "Hooks installed successfully!"
EOF

chmod +x hooks/install.sh

# Add to version control
git add hooks/
git commit -m "chore: add git hooks"

# Team members run:
# ./hooks/install.sh
```

### Exercise 16: Husky Integration

```bash
# Install Husky (Node.js projects)
npm install --save-dev husky

# Initialize Husky
npx husky install

# Create pre-commit hook
npx husky add .husky/pre-commit "npm test"

# Create commit-msg hook
npx husky add .husky/commit-msg 'npx --no -- commitlint --edit "$1"'

# Configure in package.json
cat >> package.json << 'EOF'
{
  "scripts": {
    "prepare": "husky install"
  }
}
EOF

# Hooks are now version controlled in .husky/
git add .husky/ package.json
git commit -m "chore: setup husky"
```

### Exercise 17: Pre-Commit Framework

```bash
# Install pre-commit framework (Python)
pip install pre-commit

# Create .pre-commit-config.yaml
cat > .pre-commit-config.yaml << 'EOF'
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.4.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-added-large-files
      - id: check-merge-conflict
      
  - repo: https://github.com/psf/black
    rev: 23.3.0
    hooks:
      - id: black
      
  - repo: https://github.com/pycqa/flake8
    rev: 6.0.0
    hooks:
      - id: flake8
EOF

# Install hooks
pre-commit install

# Run manually
pre-commit run --all-files

# Add to version control
git add .pre-commit-config.yaml
git commit -m "chore: setup pre-commit"
```

## Hook Best Practices

### Exercise 18: Fast Hooks

```bash
# Create efficient hook
cat > .git/hooks/pre-commit << 'EOF'
#!/bin/bash

# Only check staged files (fast)
staged_files=$(git diff --cached --name-only --diff-filter=ACM)

if [ -z "$staged_files" ]; then
    exit 0
fi

# Run checks only on staged files
echo "$staged_files" | grep '\.js$' | xargs eslint

exit $?
EOF

chmod +x .git/hooks/pre-commit
```

### Exercise 19: Skippable Hooks

```bash
# Allow bypassing hooks when needed
# Users can use: git commit --no-verify

# But log when hooks are skipped
cat > .git/hooks/pre-commit << 'EOF'
#!/bin/bash

# Check if being bypassed
if [ -n "$GIT_AUTHOR_DATE" ]; then
    echo "Warning: Hooks are being bypassed!"
fi

# Run checks
npm run lint

exit $?
EOF

chmod +x .git/hooks/pre-commit

# Bypass when necessary
git commit --no-verify -m "emergency fix"
```

### Exercise 20: Error Handling in Hooks

```bash
# Create robust hook with error handling
cat > .git/hooks/pre-commit << 'EOF'
#!/bin/bash

set -e  # Exit on error

echo "Running pre-commit checks..."

# Function to handle errors
handle_error() {
    echo "Error: $1"
    exit 1
}

# Check for required tools
command -v npm >/dev/null 2>&1 || handle_error "npm not found"

# Run linter
echo "Running linter..."
npm run lint || handle_error "Linting failed"

# Run tests
echo "Running tests..."
npm test || handle_error "Tests failed"

echo "All checks passed!"
exit 0
EOF

chmod +x .git/hooks/pre-commit
```

## Troubleshooting Hooks

### Common Issues

```bash
# Issue: Hook not executing
# Solution: Check permissions
chmod +x .git/hooks/pre-commit

# Issue: Hook fails silently
# Solution: Add debugging
cat > .git/hooks/pre-commit << 'EOF'
#!/bin/bash
set -x  # Enable debugging
# ... rest of hook
EOF

# Issue: Hook uses wrong interpreter
# Solution: Verify shebang
head -1 .git/hooks/pre-commit
# Should be: #!/bin/bash or #!/usr/bin/env bash

# Issue: Hook can't find commands
# Solution: Use full paths or check PATH
which npm
# Use: /usr/local/bin/npm instead of npm

# Issue: Hook blocks legitimate commits
# Solution: Allow bypass for emergencies
git commit --no-verify -m "emergency fix"
```

## Validation Checklist

Before proceeding to the next module, ensure you can:

- ✓ Understand hook types and lifecycle
- ✓ Create pre-commit hooks
- ✓ Create commit-msg hooks
- ✓ Create pre-push hooks
- ✓ Create post-commit hooks
- ✓ Implement server-side hooks
- ✓ Share hooks with team
- ✓ Use hook frameworks (Husky, pre-commit)
- ✓ Write efficient hooks
- ✓ Handle hook errors
- ✓ Troubleshoot hook issues

## Quick Reference

```bash
# Hook locations
.git/hooks/                 # Local hooks directory

# Common client-side hooks
pre-commit                  # Before commit
commit-msg                  # Validate commit message
pre-push                    # Before push
post-commit                 # After commit

# Common server-side hooks
pre-receive                 # Before refs updated
update                      # Per ref update
post-receive                # After refs updated

# Hook management
chmod +x .git/hooks/pre-commit  # Make executable
git commit --no-verify      # Bypass hooks

# Hook frameworks
npm install husky           # Node.js
pip install pre-commit      # Python
```

## Next Steps

Once you've completed all exercises in this module, proceed to:
- **18-submodules**: Learn Git submodule management

## Resources

- Git Hooks Documentation: https://git-scm.com/docs/githooks
- Husky: https://typicode.github.io/husky/
- Pre-commit Framework: https://pre-commit.com/

---

**Completion Time**: 3-4 hours  
**Difficulty Level**: Advanced  
**Prerequisites**: Modules 01-16 completed, basic scripting knowledge
