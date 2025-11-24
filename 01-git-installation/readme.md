# Git Installation on Windows

## Overview
This module covers the complete installation and initial setup of Git on Windows systems. Understanding proper installation is crucial for enterprise environments where consistency and security are paramount.

## Learning Objectives
- Install Git on Windows using multiple methods
- Understand Git installation options and their implications
- Verify successful installation
- Configure Git Bash and Git GUI tools
- Set up PATH environment variables correctly

## Prerequisites
- Windows 10 or later (Windows 11 recommended)
- Administrator access to install software
- Basic understanding of Windows command line

## Installation Methods

### Method 1: Official Git for Windows Installer (Recommended)

**Step-by-step Guide:**

1. **Download Git for Windows**
   - Visit: https://git-scm.com/download/win
   - Download the latest stable version (64-bit recommended)
   - Verify the download size (approximately 50-60 MB)

2. **Run the Installer**
   - Right-click the downloaded .exe file
   - Select "Run as administrator"
   - Click "Yes" on the User Account Control prompt

3. **Installation Options (Important Choices)**

   **a. Select Destination Location**
   - Default: `C:\Program Files\Git`
   - Keep default unless you have specific requirements

   **b. Select Components**
   - ✓ Windows Explorer integration (recommended)
   - ✓ Git Bash Here
   - ✓ Git GUI Here
   - ✓ Git LFS (Large File Storage)
   - ✓ Associate .git* configuration files with default text editor
   - ✓ Associate .sh files to be run with Bash

   **c. Select Start Menu Folder**
   - Default: Git (keep as is)

   **d. Choosing the default editor**
   - Options: Vim, Nano, Notepad++, Visual Studio Code, etc.
   - **Recommended for beginners**: Visual Studio Code or Notepad++
   - **Enterprise standard**: Often Visual Studio Code

   **e. Adjusting PATH environment**
   - **Recommended**: "Git from the command line and also from 3rd-party software"
   - This adds Git to your PATH for all command prompts

   **f. Choosing HTTPS transport backend**
   - **Recommended**: "Use the OpenSSL library"
   - Enterprise may require: "Use the native Windows Secure Channel library"

   **g. Configuring line ending conversions**
   - **Windows only**: "Checkout Windows-style, commit Unix-style line endings"
   - **Cross-platform teams**: "Checkout as-is, commit Unix-style line endings"

   **h. Configuring terminal emulator**
   - **Recommended**: "Use MinTTY (the default terminal of MSYS2)"
   - Better Unicode support and resizable window

   **i. Default behavior of `git pull`**
   - **Recommended**: "Default (fast-forward or merge)"
   - **Enterprise**: Often "Rebase" for cleaner history

   **j. Credential helper**
   - **Recommended**: "Git Credential Manager"
   - Securely stores credentials for GitHub, Azure DevOps, etc.

   **k. Extra options**
   - ✓ Enable file system caching (performance improvement)
   - ✓ Enable symbolic links (if needed for your projects)

   **l. Experimental options**
   - Generally leave unchecked for stable environments

4. **Complete Installation**
   - Click "Install"
   - Wait for installation to complete (2-5 minutes)
   - Click "Finish"

### Method 2: Using Package Managers

**Using Chocolatey:**
```powershell
# Install Chocolatey first (if not installed)
# Run PowerShell as Administrator
Set-ExecutionPolicy Bypass -Scope Process -Force
[System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072
iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))

# Install Git
choco install git -y

# Refresh environment variables
refreshenv
```

**Using Winget (Windows Package Manager):**
```powershell
# Run in PowerShell or Command Prompt
winget install --id Git.Git -e --source winget
```

**Using Scoop:**
```powershell
# Install Scoop first (if not installed)
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
irm get.scoop.sh | iex

# Install Git
scoop install git
```

### Method 3: Portable Git (No Installation Required)

1. Download PortableGit from https://git-scm.com/download/win
2. Extract to desired location (e.g., `C:\PortableGit`)
3. Add to PATH manually or run from extracted location
4. Useful for environments without admin rights

## Verification Steps

### Exercise 1: Verify Git Installation

**Open Command Prompt or PowerShell:**
```bash
# Check Git version
git --version

# Expected output: git version 2.x.x.windows.x
```

**Open Git Bash:**
```bash
# Check Git version
git --version

# Check Git installation path
which git

# Expected output: /mingw64/bin/git
```

### Exercise 2: Verify Git Components

```bash
# Check Git Bash
# Open Git Bash from Start Menu or right-click context menu

# Check Git GUI
git gui

# Check gitk (Git repository browser)
gitk --all
```

### Exercise 3: Verify PATH Configuration

**In Command Prompt:**
```cmd
# Check if Git is in PATH
where git

# Expected output: C:\Program Files\Git\cmd\git.exe

# Check environment variables
echo %PATH%
```

**In PowerShell:**
```powershell
# Check if Git is in PATH
Get-Command git

# Check environment variables
$env:PATH -split ';' | Select-String -Pattern 'Git'
```

## Post-Installation Configuration

### Exercise 4: Basic Git Configuration

```bash
# Set your identity (required for commits)
git config --global user.name "Your Name"
git config --global user.email "your.email@company.com"

# Verify configuration
git config --global --list

# Set default branch name
git config --global init.defaultBranch main

# Set default editor (example: VS Code)
git config --global core.editor "code --wait"

# Enable colored output
git config --global color.ui auto
```

### Exercise 5: Configure Line Endings (Important for Windows)

```bash
# For Windows-only projects
git config --global core.autocrlf true

# For cross-platform projects (recommended)
git config --global core.autocrlf input

# To see current setting
git config --global core.autocrlf
```

### Exercise 6: Configure Credential Storage

```bash
# Use Git Credential Manager (recommended for Windows)
git config --global credential.helper manager

# Alternative: Windows Credential Manager
git config --global credential.helper wincred

# Verify credential helper
git config --global credential.helper
```

## Troubleshooting Common Installation Issues

### Issue 1: Git Not Found in Command Prompt

**Solution:**
```cmd
# Manually add Git to PATH
# 1. Open System Properties > Environment Variables
# 2. Edit PATH variable
# 3. Add: C:\Program Files\Git\cmd
# 4. Restart Command Prompt
```

### Issue 2: Permission Denied Errors

**Solution:**
```bash
# Run Command Prompt or PowerShell as Administrator
# Or adjust folder permissions for Git installation directory
```

### Issue 3: SSL Certificate Errors

**Solution:**
```bash
# Temporarily disable SSL verification (not recommended for production)
git config --global http.sslVerify false

# Better: Update CA certificates
git config --global http.sslCAInfo "C:/Program Files/Git/mingw64/ssl/certs/ca-bundle.crt"
```

### Issue 4: Line Ending Issues

**Solution:**
```bash
# Configure line endings properly
git config --global core.autocrlf true

# For existing repositories
git config core.autocrlf true
git rm --cached -r .
git reset --hard
```

## Enterprise-Specific Considerations

### Corporate Proxy Configuration

```bash
# Set HTTP proxy
git config --global http.proxy http://proxy.company.com:8080

# Set HTTPS proxy
git config --global https.proxy https://proxy.company.com:8080

# Set proxy with authentication
git config --global http.proxy http://username:password@proxy.company.com:8080

# Remove proxy
git config --global --unset http.proxy
git config --global --unset https.proxy
```

### Corporate Certificate Installation

```bash
# Add corporate certificate
git config --global http.sslCAInfo /path/to/corporate-cert.pem

# Or disable SSL verification for specific domain
git config --global http.https://git.company.com.sslVerify false
```

## Practice Exercises

### Exercise 7: Complete Installation Checklist

Create a checklist and verify each item:

- [ ] Git is installed and version is 2.30 or later
- [ ] `git --version` works in Command Prompt
- [ ] `git --version` works in PowerShell
- [ ] `git --version` works in Git Bash
- [ ] Git Bash opens from Start Menu
- [ ] Git Bash opens from right-click context menu
- [ ] Git GUI opens successfully
- [ ] User name is configured globally
- [ ] User email is configured globally
- [ ] Default editor is configured
- [ ] Line ending conversion is configured
- [ ] Credential helper is configured
- [ ] Can access GitHub/GitLab (if applicable)

### Exercise 8: Create Installation Documentation

Document your installation process:

1. Create a file named `installation-notes.txt`
2. Record:
   - Git version installed
   - Installation method used
   - Installation options selected
   - Any issues encountered and solutions
   - Configuration settings applied
   - Date of installation

### Exercise 9: Test Git Functionality

```bash
# Create a test directory
mkdir ~/git-test
cd ~/git-test

# Initialize a Git repository
git init

# Create a test file
echo "Hello Git" > test.txt

# Add and commit
git add test.txt
git commit -m "Initial commit"

# View commit history
git log

# Clean up
cd ..
rm -rf ~/git-test
```

### Exercise 10: Configure Git Aliases (Bonus)

```bash
# Create useful aliases
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.unstage 'reset HEAD --'
git config --global alias.last 'log -1 HEAD'
git config --global alias.visual 'log --oneline --graph --decorate --all'

# Test aliases
git st  # Should show status
```

## Additional Tools to Install (Optional but Recommended)

### Git GUI Clients
- **GitHub Desktop**: https://desktop.github.com/
- **GitKraken**: https://www.gitkraken.com/
- **Sourcetree**: https://www.sourcetreeapp.com/
- **TortoiseGit**: https://tortoisegit.org/

### Diff and Merge Tools
- **Beyond Compare**: https://www.scootersoftware.com/
- **KDiff3**: http://kdiff3.sourceforge.net/
- **P4Merge**: https://www.perforce.com/products/helix-core-apps/merge-diff-tool-p4merge
- **WinMerge**: https://winmerge.org/

### Configure Diff Tool
```bash
# Example: Configure VS Code as diff tool
git config --global diff.tool vscode
git config --global difftool.vscode.cmd 'code --wait --diff $LOCAL $REMOTE'

# Example: Configure Beyond Compare
git config --global diff.tool bc
git config --global difftool.bc.path "C:/Program Files/Beyond Compare 4/bcomp.exe"
```

### Configure Merge Tool
```bash
# Example: Configure VS Code as merge tool
git config --global merge.tool vscode
git config --global mergetool.vscode.cmd 'code --wait $MERGED'

# Example: Configure P4Merge
git config --global merge.tool p4merge
git config --global mergetool.p4merge.path "C:/Program Files/Perforce/p4merge.exe"
```

## Validation Checklist

Before proceeding to the next module, ensure you can:

- ✓ Open Git Bash and run Git commands
- ✓ Open Command Prompt and run Git commands
- ✓ View Git version information
- ✓ Access Git configuration settings
- ✓ Create and initialize a test repository
- ✓ Make a test commit
- ✓ View commit history
- ✓ Understand your Git configuration

## Next Steps

Once you've completed all exercises in this module, proceed to:
- **02-git-basics**: Learn fundamental Git commands and concepts

## Resources

- Official Git Documentation: https://git-scm.com/doc
- Git for Windows Documentation: https://gitforwindows.org/
- Pro Git Book (Free): https://git-scm.com/book/en/v2
- Git Reference Manual: https://git-scm.com/docs

## Notes for Enterprise Users

- Always follow your organization's Git installation guidelines
- Check with IT department for proxy and certificate requirements
- Use approved Git versions for consistency across teams
- Document any custom configurations required by your organization
- Consider using enterprise Git hosting solutions (GitHub Enterprise, GitLab, Bitbucket)

---

**Completion Time**: 30-60 minutes  
**Difficulty Level**: Beginner  
**Prerequisites**: None
