# Large Files - Git LFS and Large File Management

## Overview
This module covers handling large files in Git using Git LFS (Large File Storage) and other techniques for managing binary files, media assets, and large datasets.

## Learning Objectives
- Understand Git's limitations with large files
- Install and configure Git LFS
- Track large files with LFS
- Migrate existing large files to LFS
- Optimize repository size
- Use alternatives to LFS

## Prerequisites
- Completed Modules 01-22
- Understanding of Git internals
- Familiarity with repository management
- Basic understanding of file systems

## Understanding Large File Issues

### Exercise 1: Git's Large File Problem

```bash
# Initialize repository
mkdir large-files-demo
cd large-files-demo
git init

# Add small file (no problem)
echo "Small file" > small.txt
git add small.txt
git commit -m "Add small file"

# Repository size
du -sh .git

# Add large file (problematic)
dd if=/dev/zero of=large.bin bs=1M count=100  # 100MB file
git add large.bin
git commit -m "Add large file"

# Repository size increased significantly
du -sh .git

# Problems:
# - Clone downloads all versions of large files
# - Every change creates new copy in history
# - Repository grows quickly
# - Slow operations (clone, fetch, push)
```

### Exercise 2: Why Git Struggles with Large Files

```bash
# Git stores complete file for each version
echo "Version 1" > video.mp4
git add video.mp4
git commit -m "Video v1"

echo "Version 2" > video.mp4
git add video.mp4
git commit -m "Video v2"

echo "Version 3" > video.mp4
git add video.mp4
git commit -m "Video v3"

# Each version stored completely
# 3 versions = 3x storage
# Delta compression doesn't help binary files

# View repository size
git count-objects -vH
```

## Git LFS Basics

### Exercise 3: Installing Git LFS

```bash
# Install Git LFS (Ubuntu/Debian)
sudo apt-get install git-lfs

# Or download from https://git-lfs.github.com/

# Initialize Git LFS
git lfs install

# Verify installation
git lfs version

# Configure globally
git lfs install --system
```

### Exercise 4: Tracking Files with LFS

```bash
# Initialize repository
mkdir lfs-demo
cd lfs-demo
git init
git lfs install

# Track file types
git lfs track "*.psd"
git lfs track "*.mp4"
git lfs track "*.zip"

# Track specific files
git lfs track "large-dataset.csv"

# Track directory
git lfs track "assets/**"

# View tracked patterns
cat .gitattributes

# Commit .gitattributes
git add .gitattributes
git commit -m "Configure Git LFS"
```

### Exercise 5: Adding LFS Files

```bash
# Create large file
dd if=/dev/zero of=video.mp4 bs=1M count=50

# Add and commit (automatically uses LFS)
git add video.mp4
git commit -m "Add video"

# Verify LFS usage
git lfs ls-files

# View file pointer
cat video.mp4
# Shows LFS pointer, not actual content

# View actual file
ls -lh video.mp4  # Shows actual size

# Push to remote (uploads to LFS)
git push origin main
```

### Exercise 6: Cloning LFS Repository

```bash
# Clone repository with LFS
git clone https://github.com/user/lfs-repo.git

# LFS files downloaded automatically
cd lfs-repo
git lfs ls-files

# Clone without LFS files (faster)
GIT_LFS_SKIP_SMUDGE=1 git clone https://github.com/user/lfs-repo.git

# Download LFS files later
git lfs pull

# Or specific files
git lfs pull --include="*.mp4"
```

## Migrating to LFS

### Exercise 7: Migrate Existing Files

```bash
# Repository with large files already committed
git clone https://github.com/user/repo.git
cd repo

# Install LFS
git lfs install

# Track file types
git lfs track "*.psd"
git lfs track "*.mp4"

# Migrate existing files in history
git lfs migrate import --include="*.psd,*.mp4"

# This rewrites history!
# Force push required
git push origin --force --all

# Verify migration
git lfs ls-files
```

### Exercise 8: Migrate Specific Commits

```bash
# Migrate only recent commits
git lfs migrate import --include="*.mp4" --include-ref=HEAD~10..HEAD

# Migrate specific branch
git lfs migrate import --include="*.psd" --include-ref=feature-branch

# Migrate everything except specific files
git lfs migrate import --include="*" --exclude="*.txt,*.md"

# Verify
git lfs ls-files
git log --oneline
```

### Exercise 9: Migrate and Cleanup

```bash
# Migrate to LFS
git lfs migrate import --include="*.zip"

# Remove old large files from history
git lfs migrate import --include="*.zip" --everything

# Cleanup local repository
git reflog expire --expire=now --all
git gc --prune=now --aggressive

# Verify size reduction
du -sh .git

# Push changes
git push origin --force --all
git push origin --force --tags
```

## LFS Management

### Exercise 10: LFS Status and Info

```bash
# View LFS files
git lfs ls-files

# Detailed LFS status
git lfs status

# LFS environment info
git lfs env

# LFS file info
git lfs ls-files --size

# LFS storage usage
git lfs ls-files | wc -l
```

### Exercise 11: LFS Fetch and Pull

```bash
# Fetch LFS objects
git lfs fetch

# Fetch from specific remote
git lfs fetch origin

# Fetch specific refs
git lfs fetch origin main

# Pull with LFS
git lfs pull

# Pull specific files
git lfs pull --include="*.mp4"
git lfs pull --exclude="*.psd"
```

### Exercise 12: LFS Prune

```bash
# Remove old LFS objects
git lfs prune

# Dry run (see what would be removed)
git lfs prune --dry-run

# Verify recent (keep last 10 days)
git lfs prune --verify-remote --recent

# Aggressive prune
git lfs prune --verify-remote

# View space saved
du -sh .git/lfs
```

## Advanced LFS Techniques

### Exercise 13: LFS with Multiple Remotes

```bash
# Add multiple remotes
git remote add origin https://github.com/user/repo.git
git remote add backup https://gitlab.com/user/repo.git

# Configure LFS for specific remote
git config lfs.url https://lfs.github.com/user/repo.git

# Push LFS to specific remote
git lfs push origin main
git lfs push backup main

# Fetch from specific remote
git lfs fetch origin
git lfs fetch backup
```

### Exercise 14: LFS Locking

```bash
# Lock file (prevent others from modifying)
git lfs lock design.psd

# View locks
git lfs locks

# Unlock file
git lfs unlock design.psd

# Force unlock (if you own it)
git lfs unlock --force design.psd

# Unlock by ID
git lfs unlock --id=123

# Useful for binary files that can't be merged
```

### Exercise 15: LFS Filters

```bash
# View LFS filters
git config --get-regexp lfs

# Custom LFS endpoint
git config lfs.url https://custom-lfs-server.com/repo

# Batch API
git config lfs.batch true

# Transfer method
git config lfs.transfer basic

# Concurrent transfers
git config lfs.concurrenttransfers 8

# Custom SSH
git config lfs.ssh.retries 3
```

## LFS Best Practices

### Exercise 16: Organizing LFS Files

```bash
# Structure for LFS files
mkdir -p assets/images
mkdir -p assets/videos
mkdir -p assets/models
mkdir -p data/datasets

# Track by directory
git lfs track "assets/**"
git lfs track "data/**"

# Exclude specific files
git lfs track "*.psd"
git lfs untrack "assets/icons/*.psd"

# Commit structure
git add .gitattributes
git commit -m "Organize LFS structure"
```

### Exercise 17: LFS with CI/CD

```bash
# CI/CD configuration (.gitlab-ci.yml)
cat > .gitlab-ci.yml << 'EOF'
before_script:
  - git lfs install
  - git lfs pull

build:
  script:
    - npm run build
  artifacts:
    paths:
      - dist/

test:
  script:
    - npm test
EOF

# GitHub Actions (.github/workflows/ci.yml)
cat > .github/workflows/ci.yml << 'EOF'
name: CI

on: [push, pull_request]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
        with:
          lfs: true
      
      - name: Checkout LFS objects
        run: git lfs pull
      
      - name: Build
        run: npm run build
EOF
```

### Exercise 18: LFS Bandwidth Management

```bash
# Skip LFS on clone (save bandwidth)
GIT_LFS_SKIP_SMUDGE=1 git clone repo.git

# Download only needed files
cd repo
git lfs pull --include="src/**"

# Exclude large files
git lfs pull --exclude="*.mp4"

# Configure sparse checkout with LFS
git sparse-checkout init --cone
git sparse-checkout set src/
git lfs pull
```

## Alternatives to LFS

### Exercise 19: Git Annex

```bash
# Install git-annex
sudo apt-get install git-annex

# Initialize
git init
git annex init "my repo"

# Add large file
git annex add large-file.zip

# Commit
git commit -m "Add large file"

# Get file content
git annex get large-file.zip

# Drop file content (keep metadata)
git annex drop large-file.zip

# Sync with remote
git annex sync
```

### Exercise 20: External Storage

```bash
# Store large files externally
# Keep only references in Git

# Create reference file
cat > video.mp4.ref << EOF
url: https://cdn.example.com/videos/video.mp4
sha256: abc123...
size: 104857600
EOF

git add video.mp4.ref
git commit -m "Add video reference"

# Download script
cat > download-assets.sh << 'EOF'
#!/bin/bash

while IFS= read -r file; do
  if [[ $file == *.ref ]]; then
    url=$(grep "url:" "$file" | cut -d' ' -f2)
    output="${file%.ref}"
    curl -o "$output" "$url"
  fi
done < <(find . -name "*.ref")
EOF

chmod +x download-assets.sh
```

### Exercise 21: Submodules for Large Assets

```bash
# Separate repository for assets
mkdir assets-repo
cd assets-repo
git init

# Add large files
cp ~/large-files/* .
git add .
git commit -m "Add assets"
git remote add origin https://github.com/user/assets.git
git push origin main

# Main repository uses submodule
cd ../main-repo
git submodule add https://github.com/user/assets.git assets

# Clone without assets
git clone --recurse-submodules=no main-repo.git

# Get assets when needed
cd main-repo
git submodule update --init assets
```

## Troubleshooting LFS

### Exercise 22: Common LFS Issues

```bash
# Issue: LFS not tracking files
# Solution: Check .gitattributes
cat .gitattributes
git lfs track

# Issue: Large repository size
# Solution: Migrate and prune
git lfs migrate import --everything --include="*.mp4"
git reflog expire --expire=now --all
git gc --prune=now --aggressive

# Issue: LFS push fails
# Solution: Check LFS quota and credentials
git lfs env
git config credential.helper

# Issue: Clone downloads all LFS files
# Solution: Use skip smudge
GIT_LFS_SKIP_SMUDGE=1 git clone repo.git

# Issue: LFS files corrupted
# Solution: Re-fetch
git lfs fetch --all
git lfs checkout
```

### Exercise 23: LFS Performance Optimization

```bash
# Increase concurrent transfers
git config lfs.concurrenttransfers 16

# Use batch API
git config lfs.batch true

# Increase transfer timeout
git config lfs.activitytimeout 300

# Use custom transfer agent
git config lfs.transfer basic

# Optimize fetch
git config lfs.fetchrecentalways true
git config lfs.fetchrecentrefsdays 7

# Cache credentials
git config credential.helper cache
git config credential.helper 'cache --timeout=3600'
```

## Validation Checklist

Before proceeding to the next module, ensure you can:

- ✓ Understand Git's large file limitations
- ✓ Install and configure Git LFS
- ✓ Track files with LFS
- ✓ Add and commit LFS files
- ✓ Clone LFS repositories
- ✓ Migrate existing files to LFS
- ✓ Manage LFS objects
- ✓ Use LFS locking
- ✓ Configure LFS for CI/CD
- ✓ Troubleshoot LFS issues
- ✓ Optimize LFS performance
- ✓ Know alternatives to LFS

## Quick Reference

```bash
# Installation
git lfs install

# Tracking
git lfs track "*.psd"
git lfs track "large-file.zip"

# Status
git lfs ls-files
git lfs status

# Fetch/Pull
git lfs fetch
git lfs pull

# Push
git push origin main  # Pushes LFS automatically

# Migration
git lfs migrate import --include="*.mp4"

# Cleanup
git lfs prune

# Locking
git lfs lock file.psd
git lfs unlock file.psd

# Skip LFS
GIT_LFS_SKIP_SMUDGE=1 git clone repo.git
```

## Next Steps

Once you've completed all exercises in this module, proceed to:
- **24-security**: Learn Git security best practices

## Resources

- Git LFS: https://git-lfs.github.com/
- Git LFS Documentation: https://github.com/git-lfs/git-lfs/tree/main/docs
- Git Annex: https://git-annex.branchable.com/

---

**Completion Time**: 2-3 hours  
**Difficulty Level**: Intermediate to Advanced  
**Prerequisites**: Modules 01-22 completed
