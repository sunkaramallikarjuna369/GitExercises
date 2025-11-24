# Git Security - Security Best Practices and GPG Signing

## Overview
This module covers Git security best practices, including GPG commit signing, credential management, secret detection, and security policies for enterprise environments.

## Learning Objectives
- Understand Git security risks
- Configure GPG signing for commits
- Manage credentials securely
- Detect and remove secrets
- Implement security policies
- Audit repository security

## Prerequisites
- Completed Modules 01-23
- Understanding of Git workflows
- Basic cryptography knowledge
- Familiarity with authentication

## Understanding Git Security

### Exercise 1: Security Risks in Git

```bash
# Common security risks:

# 1. Committed secrets
echo "API_KEY=secret123" > .env
git add .env
git commit -m "Add config"  # BAD!

# 2. Unsigned commits (impersonation)
git config user.name "Someone Else"
git config user.email "someone@example.com"
git commit -m "Malicious commit"  # Appears from someone else

# 3. Malicious code in history
# Even if removed, still in history
git log --all --full-history

# 4. Insecure credentials
git config credential.helper store  # Stores plaintext!

# 5. Public repository with private data
# Once pushed, consider it public forever
```

### Exercise 2: Security Audit

```bash
# Audit repository for security issues

# Check for secrets
git log -p | grep -i "password\|api_key\|secret\|token"

# Check commit authors
git log --pretty=format:"%an <%ae>" | sort -u

# Check unsigned commits
git log --show-signature

# Check file permissions
find . -type f -perm /111

# Check for large files (potential data leak)
git rev-list --objects --all | \
  git cat-file --batch-check='%(objecttype) %(objectname) %(objectsize) %(rest)' | \
  awk '/^blob/ {print substr($0,6)}' | sort -n -k2 | tail -20
```

## GPG Signing

### Exercise 3: Setting Up GPG

```bash
# Generate GPG key
gpg --full-generate-key

# Choose:
# - RSA and RSA
# - 4096 bits
# - Key does not expire (or set expiration)
# - Your name and email

# List keys
gpg --list-secret-keys --keyid-format=long

# Output shows:
# sec   rsa4096/ABCD1234EFGH5678 2024-01-01 [SC]
# Key ID is: ABCD1234EFGH5678

# Export public key
gpg --armor --export ABCD1234EFGH5678

# Add to GitHub/GitLab
# Copy output and add to account settings
```

### Exercise 4: Configuring Git to Sign Commits

```bash
# Configure Git with GPG key
git config --global user.signingkey ABCD1234EFGH5678

# Enable commit signing
git config --global commit.gpgsign true

# Enable tag signing
git config --global tag.gpgsign true

# Configure GPG program (if needed)
git config --global gpg.program gpg

# Test signing
echo "Test" > test.txt
git add test.txt
git commit -m "Signed commit"

# Verify signature
git log --show-signature -1
```

### Exercise 5: Signing Commits and Tags

```bash
# Sign specific commit
git commit -S -m "Signed commit"

# Sign tag
git tag -s v1.0.0 -m "Signed release"

# Verify commit signature
git verify-commit HEAD

# Verify tag signature
git verify-tag v1.0.0

# Show signature in log
git log --show-signature

# Show only signed commits
git log --show-signature | grep "Good signature"
```

### Exercise 6: Managing GPG Keys

```bash
# List keys
gpg --list-keys
gpg --list-secret-keys

# Export key for backup
gpg --export-secret-keys ABCD1234EFGH5678 > private-key.asc

# Import key on another machine
gpg --import private-key.asc

# Trust imported key
gpg --edit-key ABCD1234EFGH5678
# Type: trust
# Choose: 5 (ultimate)
# Type: quit

# Revoke key (if compromised)
gpg --gen-revoke ABCD1234EFGH5678 > revoke.asc
gpg --import revoke.asc

# Delete key
gpg --delete-secret-keys ABCD1234EFGH5678
gpg --delete-keys ABCD1234EFGH5678
```

## Credential Management

### Exercise 7: Secure Credential Storage

```bash
# NEVER use store (plaintext)
# git config credential.helper store  # BAD!

# Use cache (temporary, in memory)
git config --global credential.helper cache
git config --global credential.helper 'cache --timeout=3600'

# Use OS keychain (macOS)
git config --global credential.helper osxkeychain

# Use Windows Credential Manager
git config --global credential.helper manager

# Use Linux secret service
git config --global credential.helper libsecret

# View stored credentials
git credential fill
# Enter: protocol=https
# Enter: host=github.com
# Press Enter twice
```

### Exercise 8: SSH Keys

```bash
# Generate SSH key
ssh-keygen -t ed25519 -C "your.email@example.com"

# Or RSA (if ed25519 not supported)
ssh-keygen -t rsa -b 4096 -C "your.email@example.com"

# Add to SSH agent
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519

# Copy public key
cat ~/.ssh/id_ed25519.pub

# Add to GitHub/GitLab
# Paste in account settings

# Test connection
ssh -T git@github.com

# Use SSH URL
git remote set-url origin git@github.com:user/repo.git
```

### Exercise 9: Personal Access Tokens

```bash
# Generate token on GitHub/GitLab
# Settings → Developer settings → Personal access tokens

# Use token as password
git clone https://github.com/user/repo.git
# Username: your-username
# Password: ghp_token123...

# Store token securely
git config --global credential.helper cache
git clone https://github.com/user/repo.git
# Enter token once, cached for timeout period

# Use token in URL (not recommended)
# git clone https://token@github.com/user/repo.git  # BAD!

# Better: Use environment variable
export GITHUB_TOKEN=ghp_token123...
git clone https://${GITHUB_TOKEN}@github.com/user/repo.git
```

## Secret Detection

### Exercise 10: Detecting Secrets

```bash
# Install gitleaks
wget https://github.com/gitleaks/gitleaks/releases/download/v8.18.0/gitleaks_8.18.0_linux_x64.tar.gz
tar -xzf gitleaks_8.18.0_linux_x64.tar.gz
sudo mv gitleaks /usr/local/bin/

# Scan repository
gitleaks detect --source . --verbose

# Scan specific commit
gitleaks detect --log-opts="HEAD~1..HEAD"

# Generate report
gitleaks detect --report-path=gitleaks-report.json

# Scan before commit (pre-commit hook)
gitleaks protect --staged
```

### Exercise 11: Removing Secrets from History

```bash
# IMPORTANT: This rewrites history!
# Coordinate with team before doing this

# Install BFG Repo-Cleaner
wget https://repo1.maven.org/maven2/com/madgag/bfg/1.14.0/bfg-1.14.0.jar

# Create file with secrets to remove
cat > secrets.txt << EOF
password123
api_key_abc123
secret_token_xyz
EOF

# Remove secrets
java -jar bfg-1.14.0.jar --replace-text secrets.txt repo.git

# Or remove entire file
java -jar bfg-1.14.0.jar --delete-files credentials.json repo.git

# Clean up
cd repo.git
git reflog expire --expire=now --all
git gc --prune=now --aggressive

# Force push (WARNING: Destructive!)
git push origin --force --all
git push origin --force --tags

# Alternative: git filter-repo
pip install git-filter-repo
git filter-repo --path-glob '*.env' --invert-paths
```

### Exercise 12: Preventing Secret Commits

```bash
# Create pre-commit hook
cat > .git/hooks/pre-commit << 'EOF'
#!/bin/bash

# Check for common secret patterns
if git diff --cached | grep -iE '(password|api_key|secret|token|private_key).*=.*["\047][^"\047]+["\047]'; then
    echo "Error: Potential secret detected!"
    echo "Please remove secrets before committing."
    exit 1
fi

# Check for specific files
if git diff --cached --name-only | grep -E '\.env$|credentials\.json$|secrets\.yaml$'; then
    echo "Error: Attempting to commit sensitive file!"
    exit 1
fi

# Run gitleaks if available
if command -v gitleaks &> /dev/null; then
    gitleaks protect --staged
    if [ $? -ne 0 ]; then
        echo "Error: Gitleaks found potential secrets!"
        exit 1
    fi
fi

exit 0
EOF

chmod +x .git/hooks/pre-commit
```

## Security Policies

### Exercise 13: Branch Protection

```bash
# Configure via GitHub/GitLab UI or API

# GitHub branch protection rules:
# - Require pull request reviews
# - Require status checks to pass
# - Require signed commits
# - Require linear history
# - Restrict who can push
# - Restrict force pushes
# - Restrict deletions

# Example: GitHub API
curl -X PUT \
  -H "Authorization: token $GITHUB_TOKEN" \
  -H "Accept: application/vnd.github.v3+json" \
  https://api.github.com/repos/user/repo/branches/main/protection \
  -d '{
    "required_status_checks": {
      "strict": true,
      "contexts": ["ci/test"]
    },
    "enforce_admins": true,
    "required_pull_request_reviews": {
      "required_approving_review_count": 2
    },
    "restrictions": null,
    "required_signatures": true
  }'
```

### Exercise 14: Commit Signature Verification

```bash
# Require signed commits on server
# Server-side hook: update

cat > .git/hooks/update << 'EOF'
#!/bin/bash

refname=$1
oldrev=$2
newrev=$3

# Check all commits in push
for commit in $(git rev-list $oldrev..$newrev); do
    # Verify signature
    if ! git verify-commit $commit 2>/dev/null; then
        echo "Error: Unsigned commit detected: $commit"
        echo "All commits must be signed with GPG."
        exit 1
    fi
done

exit 0
EOF

chmod +x .git/hooks/update
```

### Exercise 15: Security Scanning in CI/CD

```bash
# GitHub Actions workflow
cat > .github/workflows/security.yml << 'EOF'
name: Security Scan

on: [push, pull_request]

jobs:
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
        with:
          fetch-depth: 0
      
      - name: Run Gitleaks
        uses: gitleaks/gitleaks-action@v2
      
      - name: Run Trivy
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: 'fs'
          scan-ref: '.'
      
      - name: Verify Signatures
        run: |
          git log --show-signature -10 | grep "Good signature" || exit 1
EOF

# GitLab CI
cat > .gitlab-ci.yml << 'EOF'
security_scan:
  stage: test
  script:
    - gitleaks detect --source . --verbose
    - trivy fs --security-checks vuln,config .
  only:
    - merge_requests
    - main
EOF
```

## Access Control

### Exercise 16: Repository Permissions

```bash
# GitHub: Organization settings
# - Repository roles: Read, Triage, Write, Maintain, Admin
# - Team permissions
# - Branch protection rules
# - Required reviews

# GitLab: Project settings
# - Guest, Reporter, Developer, Maintainer, Owner
# - Protected branches
# - Protected tags
# - Merge request approvals

# Best practices:
# - Principle of least privilege
# - Regular access reviews
# - Remove inactive users
# - Use teams/groups
# - Audit access logs
```

### Exercise 17: Audit Logging

```bash
# Enable audit logging (GitHub Enterprise)
# Settings → Audit log

# View audit log
gh api /orgs/ORG/audit-log

# GitLab audit events
# Admin Area → Monitoring → Audit Events

# Local audit with hooks
cat > .git/hooks/post-receive << 'EOF'
#!/bin/bash

while read oldrev newrev refname; do
    # Log push event
    echo "$(date): Push to $refname by $USER" >> /var/log/git-audit.log
    
    # Log commits
    git log --pretty=format:"%H %an %ae %s" $oldrev..$newrev >> /var/log/git-audit.log
done
EOF

chmod +x .git/hooks/post-receive
```

## Security Best Practices

### Exercise 18: Secure Development Workflow

```bash
# 1. Use signed commits
git config --global commit.gpgsign true

# 2. Never commit secrets
# Use .gitignore
cat >> .gitignore << EOF
.env
.env.*
credentials.json
secrets.yaml
*.key
*.pem
EOF

# 3. Use environment variables
# Not: API_KEY=secret123
# Yes: API_KEY=${API_KEY}

# 4. Scan before commit
gitleaks protect --staged

# 5. Review changes before commit
git diff --staged

# 6. Use SSH keys
git remote set-url origin git@github.com:user/repo.git

# 7. Enable 2FA
# GitHub/GitLab account settings

# 8. Regular security audits
gitleaks detect
git log --show-signature
```

### Exercise 19: Security Checklist

```bash
# Create security checklist
cat > SECURITY_CHECKLIST.md << 'EOF'
# Security Checklist

## Before Commit
- [ ] No secrets in code
- [ ] No sensitive files
- [ ] Gitleaks scan passed
- [ ] Code reviewed
- [ ] Tests passed

## Repository Setup
- [ ] Branch protection enabled
- [ ] Signed commits required
- [ ] CI/CD security scans
- [ ] Access control configured
- [ ] Audit logging enabled

## Regular Maintenance
- [ ] Review access permissions
- [ ] Rotate credentials
- [ ] Update dependencies
- [ ] Security audit
- [ ] Backup GPG keys

## Incident Response
- [ ] Secret rotation procedure
- [ ] History rewrite procedure
- [ ] Communication plan
- [ ] Backup and recovery plan
EOF

git add SECURITY_CHECKLIST.md
git commit -S -m "docs: add security checklist"
```

### Exercise 20: Incident Response

```bash
# If secret is committed:

# 1. Rotate the secret immediately
# Change password, regenerate API key, etc.

# 2. Remove from history
git filter-repo --path credentials.json --invert-paths

# 3. Force push (if safe)
git push origin --force --all

# 4. Notify team
# Send alert about compromised secret

# 5. Audit access
# Check if secret was used maliciously

# 6. Document incident
cat > INCIDENT_REPORT.md << EOF
# Security Incident Report

Date: $(date)
Type: Secret exposure
Secret: API key
Action: Rotated and removed from history
Impact: Low (caught quickly)
Prevention: Added pre-commit hook
EOF
```

## Advanced Security

### Exercise 21: Signed Push Certificates

```bash
# Enable signed pushes
git config --global push.gpgsign true

# Or per push
git push --signed

# Verify signed push
git log --show-signature

# Server-side verification
# Configure in git config on server
git config receive.certnonceseed $(cat /dev/urandom | tr -dc 'a-zA-Z0-9' | fold -w 32 | head -n 1)
```

### Exercise 22: Submodule Security

```bash
# Verify submodule sources
cat .gitmodules

# Pin submodules to specific commits
cd submodule
git checkout v1.0.0
cd ..
git add submodule
git commit -m "Pin submodule to v1.0.0"

# Verify submodule integrity
git submodule foreach 'git verify-commit HEAD'

# Scan submodules
git submodule foreach 'gitleaks detect'
```

### Exercise 23: Dependency Security

```bash
# Scan dependencies (Node.js)
npm audit
npm audit fix

# Scan dependencies (Python)
pip install safety
safety check

# Scan dependencies (Ruby)
bundle audit

# GitHub Dependabot
# Automatically creates PRs for security updates

# Renovate Bot
# Automated dependency updates

# Snyk
# Continuous security monitoring
```

## Validation Checklist

Before proceeding to the next module, ensure you can:

- ✓ Understand Git security risks
- ✓ Generate and manage GPG keys
- ✓ Sign commits and tags
- ✓ Verify signatures
- ✓ Manage credentials securely
- ✓ Use SSH keys
- ✓ Detect secrets in repository
- ✓ Remove secrets from history
- ✓ Implement pre-commit security checks
- ✓ Configure branch protection
- ✓ Set up security scanning
- ✓ Follow security best practices
- ✓ Respond to security incidents

## Quick Reference

```bash
# GPG signing
gpg --full-generate-key
git config --global user.signingkey KEY_ID
git config --global commit.gpgsign true
git commit -S -m "Signed commit"
git verify-commit HEAD

# Credentials
git config --global credential.helper cache
ssh-keygen -t ed25519
ssh-add ~/.ssh/id_ed25519

# Secret detection
gitleaks detect
gitleaks protect --staged

# Remove secrets
git filter-repo --path secret.txt --invert-paths

# Security scanning
npm audit
pip install safety && safety check
```

## Next Steps

Once you've completed all exercises in this module, proceed to:
- **25-ci-cd-integration**: Learn CI/CD integration with Git

## Resources

- GPG Documentation: https://gnupg.org/documentation/
- Gitleaks: https://github.com/gitleaks/gitleaks
- BFG Repo-Cleaner: https://rtyley.github.io/bfg-repo-cleaner/
- Git Security: https://git-scm.com/book/en/v2/Git-Tools-Signing-Your-Work

---

**Completion Time**: 3-4 hours  
**Difficulty Level**: Advanced  
**Prerequisites**: Modules 01-23 completed
