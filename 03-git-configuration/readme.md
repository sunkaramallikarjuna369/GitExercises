# Git Configuration - Advanced Setup and Customization

## Overview
This module covers advanced Git configuration techniques essential for enterprise environments. Proper configuration ensures consistency, security, and productivity across teams.

## Learning Objectives
- Master Git configuration levels (system, global, local)
- Configure Git for enterprise environments
- Set up advanced aliases and shortcuts
- Configure diff and merge tools
- Understand Git configuration best practices
- Set up Git for team collaboration

## Prerequisites
- Completed Module 01: Git Installation
- Completed Module 02: Git Basics
- Understanding of basic Git commands

## Configuration Levels

Git has three configuration levels:

1. **System** (`--system`): Applies to all users on the system
   - Location: `/etc/gitconfig` (Linux/Mac) or `C:\Program Files\Git\etc\gitconfig` (Windows)
   - Requires admin privileges

2. **Global** (`--global`): Applies to current user
   - Location: `~/.gitconfig` or `~/.config/git/config`
   - Most commonly used

3. **Local** (`--local`): Applies to specific repository
   - Location: `.git/config` in repository
   - Overrides global and system settings

**Priority**: Local > Global > System

### Exercise 1: Understanding Configuration Levels

```bash
# View all configurations with their sources
git config --list --show-origin

# View system configuration
git config --system --list

# View global configuration
git config --global --list

# View local configuration (must be in a repository)
git config --local --list

# View specific configuration value
git config user.name
git config --get user.email

# View all values for a key (if set at multiple levels)
git config --get-all user.name
```

## Essential Configuration

### Exercise 2: User Identity Configuration

```bash
# Set global identity (required)
git config --global user.name "John Doe"
git config --global user.email "john.doe@company.com"

# Set local identity for specific project
cd /path/to/project
git config --local user.name "John Doe (Work)"
git config --local user.email "john.doe@work-company.com"

# Verify configuration
git config user.name
git config user.email

# View where the setting comes from
git config --show-origin user.name
```

### Exercise 3: Editor Configuration

```bash
# Set default editor to VS Code
git config --global core.editor "code --wait"

# Set default editor to Vim
git config --global core.editor "vim"

# Set default editor to Nano
git config --global core.editor "nano"

# Set default editor to Notepad++ (Windows)
git config --global core.editor "'C:/Program Files/Notepad++/notepad++.exe' -multiInst -notabbar -nosession -noPlugin"

# Set default editor to Sublime Text
git config --global core.editor "subl -n -w"

# Test editor configuration
git config --global --edit
```

### Exercise 4: Default Branch Configuration

```bash
# Set default branch name for new repositories
git config --global init.defaultBranch main

# Alternative names
git config --global init.defaultBranch master
git config --global init.defaultBranch develop

# Verify
git config init.defaultBranch
```

### Exercise 5: Line Ending Configuration

```bash
# For Windows (recommended)
git config --global core.autocrlf true

# For Mac/Linux
git config --global core.autocrlf input

# Disable automatic conversion (not recommended)
git config --global core.autocrlf false

# Set end-of-line character
git config --global core.eol lf    # Unix-style
git config --global core.eol crlf  # Windows-style

# Verify
git config core.autocrlf
git config core.eol
```

## Advanced Configuration

### Exercise 6: Color Configuration

```bash
# Enable colored output (default in modern Git)
git config --global color.ui auto

# Disable colors
git config --global color.ui false

# Always use colors
git config --global color.ui always

# Customize specific colors
git config --global color.status.added "green bold"
git config --global color.status.changed "yellow"
git config --global color.status.untracked "red"
git config --global color.branch.current "yellow reverse"
git config --global color.branch.local "yellow"
git config --global color.branch.remote "green"
git config --global color.diff.meta "yellow bold"
git config --global color.diff.frag "magenta bold"
git config --global color.diff.old "red bold"
git config --global color.diff.new "green bold"
```

### Exercise 7: Diff and Merge Tool Configuration

```bash
# Configure VS Code as diff tool
git config --global diff.tool vscode
git config --global difftool.vscode.cmd 'code --wait --diff $LOCAL $REMOTE'
git config --global difftool.prompt false

# Configure VS Code as merge tool
git config --global merge.tool vscode
git config --global mergetool.vscode.cmd 'code --wait $MERGED'
git config --global mergetool.prompt false
git config --global mergetool.keepBackup false

# Configure Beyond Compare
git config --global diff.tool bc
git config --global difftool.bc.path "C:/Program Files/Beyond Compare 4/bcomp.exe"
git config --global merge.tool bc
git config --global mergetool.bc.path "C:/Program Files/Beyond Compare 4/bcomp.exe"

# Configure P4Merge
git config --global merge.tool p4merge
git config --global mergetool.p4merge.path "C:/Program Files/Perforce/p4merge.exe"
git config --global mergetool.p4merge.trustExitCode false

# Configure KDiff3
git config --global merge.tool kdiff3
git config --global mergetool.kdiff3.path "C:/Program Files/KDiff3/kdiff3.exe"

# Test diff tool
git difftool

# Test merge tool
git mergetool
```

### Exercise 8: Credential Management

```bash
# Use Git Credential Manager (Windows)
git config --global credential.helper manager

# Use credential cache (Linux/Mac) - stores for 15 minutes
git config --global credential.helper cache

# Set cache timeout (in seconds)
git config --global credential.helper 'cache --timeout=3600'

# Use credential store (stores permanently in plain text - less secure)
git config --global credential.helper store

# Use Windows Credential Manager
git config --global credential.helper wincred

# Use macOS Keychain
git config --global credential.helper osxkeychain

# Configure credential helper for specific domain
git config --global credential.https://github.com.helper manager

# Clear cached credentials
git credential-cache exit
```

### Exercise 9: Alias Configuration

```bash
# Basic aliases
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.cm 'commit -m'

# Useful shortcuts
git config --global alias.unstage 'reset HEAD --'
git config --global alias.last 'log -1 HEAD'
git config --global alias.amend 'commit --amend --no-edit'
git config --global alias.undo 'reset --soft HEAD~1'

# Log aliases
git config --global alias.lg "log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit"
git config --global alias.lol "log --graph --decorate --pretty=oneline --abbrev-commit"
git config --global alias.lola "log --graph --decorate --pretty=oneline --abbrev-commit --all"
git config --global alias.ls "log --pretty=format:'%C(yellow)%h %C(blue)%ad %C(red)%d %C(reset)%s %C(green)[%cn]' --decorate --date=short"

# Branch aliases
git config --global alias.branches 'branch -a'
git config --global alias.remotes 'remote -v'
git config --global alias.tags 'tag -l'

# Diff aliases
git config --global alias.df 'diff'
git config --global alias.dfs 'diff --staged'
git config --global alias.dfw 'diff --word-diff'

# Stash aliases
git config --global alias.sl 'stash list'
git config --global alias.sa 'stash apply'
git config --global alias.ss 'stash save'

# Complex aliases
git config --global alias.contributors 'shortlog --summary --numbered'
git config --global alias.aliases "config --get-regexp '^alias\.'"
git config --global alias.find 'log --all --full-history --source -- '

# Test aliases
git st
git lg
git aliases
```

### Exercise 10: Push and Pull Configuration

```bash
# Set default push behavior
git config --global push.default simple    # Push current branch to upstream
git config --global push.default current   # Push current branch to same name
git config --global push.default upstream  # Push current branch to upstream
git config --global push.default matching  # Push all matching branches (old default)

# Automatically set up remote tracking
git config --global push.autoSetupRemote true

# Set default pull behavior
git config --global pull.rebase false  # Merge (default)
git config --global pull.rebase true   # Rebase
git config --global pull.ff only       # Fast-forward only

# Prune remote branches on fetch
git config --global fetch.prune true

# Verify
git config push.default
git config pull.rebase
```

### Exercise 11: Performance and Safety Configuration

```bash
# Enable parallel index preload for operations
git config --global core.preloadindex true

# Enable file system cache (Windows)
git config --global core.fscache true

# Set pack window memory
git config --global pack.windowMemory "100m"

# Enable commit graph for faster operations
git config --global core.commitGraph true
git config --global gc.writeCommitGraph true

# Prevent accidental commits to protected branches
git config --global branch.main.pushRemote no_push
git config --global branch.master.pushRemote no_push

# Require explicit push for new branches
git config --global push.default simple

# Enable rerere (reuse recorded resolution)
git config --global rerere.enabled true
```

## Enterprise Configuration

### Exercise 12: Proxy Configuration

```bash
# Set HTTP proxy
git config --global http.proxy http://proxy.company.com:8080

# Set HTTPS proxy
git config --global https.proxy https://proxy.company.com:8080

# Set proxy with authentication
git config --global http.proxy http://username:password@proxy.company.com:8080

# Set proxy for specific domain
git config --global http.https://github.com.proxy http://proxy.company.com:8080

# Remove proxy
git config --global --unset http.proxy
git config --global --unset https.proxy

# Bypass proxy for specific domains
git config --global http.https://internal-git.company.com.proxy ""
```

### Exercise 13: SSL/TLS Configuration

```bash
# Set custom CA certificate
git config --global http.sslCAInfo /path/to/corporate-cert.pem

# Disable SSL verification (not recommended for production)
git config --global http.sslVerify false

# Disable SSL verification for specific domain
git config --global http.https://git.company.com.sslVerify false

# Set SSL version
git config --global http.sslVersion tlsv1.2

# Enable SSL backend (Windows)
git config --global http.sslBackend schannel
```

### Exercise 14: Large Repository Configuration

```bash
# Increase HTTP buffer size for large repositories
git config --global http.postBuffer 524288000  # 500 MB

# Set pack size limit
git config --global pack.packSizeLimit 2g

# Enable delta compression
git config --global core.compression 9

# Set delta cache size
git config --global core.deltaBaseCacheLimit 2g

# Enable multi-threaded operations
git config --global pack.threads 0  # Use all available cores
```

### Exercise 15: Security Configuration

```bash
# Enable GPG signing for commits
git config --global commit.gpgsign true

# Set GPG key
git config --global user.signingkey YOUR_GPG_KEY_ID

# Enable GPG signing for tags
git config --global tag.gpgsign true

# Set GPG program
git config --global gpg.program gpg

# Prevent commits without sign-off
git config --global format.signoff true
```

## Repository-Specific Configuration

### Exercise 16: Local Repository Configuration

```bash
# Navigate to repository
cd /path/to/project

# Set repository-specific user
git config --local user.name "Project Specific Name"
git config --local user.email "project@company.com"

# Set repository-specific remote
git config --local remote.origin.url https://github.com/company/project.git

# Set repository-specific branch
git config --local branch.main.remote origin
git config --local branch.main.merge refs/heads/main

# View local configuration
git config --local --list

# Edit local configuration file
git config --local --edit
```

### Exercise 17: Conditional Configuration

Create `~/.gitconfig` with conditional includes:

```ini
[user]
    name = John Doe
    email = john@personal.com

[includeIf "gitdir:~/work/"]
    path = ~/.gitconfig-work

[includeIf "gitdir:~/personal/"]
    path = ~/.gitconfig-personal
```

Create `~/.gitconfig-work`:
```ini
[user]
    email = john.doe@company.com
    signingkey = WORK_GPG_KEY

[commit]
    gpgsign = true
```

Create `~/.gitconfig-personal`:
```ini
[user]
    email = john@personal.com
    signingkey = PERSONAL_GPG_KEY

[commit]
    gpgsign = false
```

Test:
```bash
# In work directory
cd ~/work/project
git config user.email  # Should show work email

# In personal directory
cd ~/personal/project
git config user.email  # Should show personal email
```

## Configuration Management

### Exercise 18: Viewing and Editing Configuration

```bash
# View all configuration
git config --list

# View configuration with origins
git config --list --show-origin

# View configuration with scopes
git config --list --show-scope

# Edit global configuration
git config --global --edit

# Edit local configuration
git config --local --edit

# View specific section
git config --get-regexp alias
git config --get-regexp color
git config --get-regexp remote
```

### Exercise 19: Removing Configuration

```bash
# Remove specific configuration
git config --global --unset user.name

# Remove section
git config --global --remove-section alias

# Remove all values for a key
git config --global --unset-all core.editor
```

### Exercise 20: Exporting and Importing Configuration

```bash
# Export global configuration
git config --global --list > ~/git-config-backup.txt

# Export to proper config format
cp ~/.gitconfig ~/gitconfig-backup

# Import configuration (manual)
# Edit ~/.gitconfig and paste settings

# Or use includes
echo "[include]" >> ~/.gitconfig
echo "    path = ~/gitconfig-backup" >> ~/.gitconfig
```

## Best Practices

### Exercise 21: Complete Enterprise Configuration

```bash
# User identity
git config --global user.name "John Doe"
git config --global user.email "john.doe@company.com"

# Editor
git config --global core.editor "code --wait"

# Default branch
git config --global init.defaultBranch main

# Line endings
git config --global core.autocrlf true  # Windows
# git config --global core.autocrlf input  # Mac/Linux

# Colors
git config --global color.ui auto

# Push/Pull behavior
git config --global push.default simple
git config --global push.autoSetupRemote true
git config --global pull.rebase false

# Credential helper
git config --global credential.helper manager

# Performance
git config --global core.preloadindex true
git config --global core.fscache true
git config --global fetch.prune true

# Rerere
git config --global rerere.enabled true

# Aliases
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.lg "log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit"

# Verify
git config --list
```

## Troubleshooting Configuration

### Common Issues and Solutions

```bash
# Issue: Configuration not taking effect
# Solution: Check configuration precedence
git config --list --show-origin

# Issue: Wrong user in commits
# Solution: Check local vs global config
git config user.name
git config --global user.name

# Issue: Editor not opening
# Solution: Test editor command
code --wait  # Should open VS Code

# Issue: Credential helper not working
# Solution: Reset credential helper
git config --global --unset credential.helper
git config --global credential.helper manager

# Issue: Line ending problems
# Solution: Reconfigure autocrlf
git config --global core.autocrlf true
```

## Validation Checklist

Before proceeding to the next module, ensure you can:

- ✓ Understand configuration levels (system, global, local)
- ✓ Set user identity
- ✓ Configure default editor
- ✓ Set up line ending conversion
- ✓ Create and use aliases
- ✓ Configure diff and merge tools
- ✓ Set up credential management
- ✓ Configure push and pull behavior
- ✓ Use conditional configuration
- ✓ Export and import configuration
- ✓ Troubleshoot configuration issues

## Quick Reference

```bash
# View configuration
git config --list
git config --list --show-origin

# Set configuration
git config --global user.name "Name"
git config --global user.email "email@example.com"

# Edit configuration
git config --global --edit

# Remove configuration
git config --global --unset key

# Configuration levels
git config --system   # System-wide
git config --global   # User-specific
git config --local    # Repository-specific
```

## Next Steps

Once you've completed all exercises in this module, proceed to:
- **04-repository-initialization**: Creating and cloning repositories

## Resources

- Git Configuration Documentation: https://git-scm.com/book/en/v2/Customizing-Git-Git-Configuration
- Git Config Reference: https://git-scm.com/docs/git-config

---

**Completion Time**: 2-3 hours  
**Difficulty Level**: Intermediate  
**Prerequisites**: Modules 01-02 completed
