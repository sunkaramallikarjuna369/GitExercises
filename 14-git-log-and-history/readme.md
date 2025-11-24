# Git Log and History - Navigating and Analyzing Repository History

## Overview
This module covers Git log and history navigation, teaching you to effectively search, filter, and analyze repository history for debugging, auditing, and understanding code evolution.

## Learning Objectives
- Master git log options and formatting
- Search commit history effectively
- Filter commits by various criteria
- Visualize repository history
- Analyze code evolution
- Use history for debugging

## Prerequisites
- Completed Modules 01-13
- Understanding of commits and branches
- Familiarity with Git basics

## Basic Log Commands

### Exercise 1: Basic Log Viewing

```bash
# Initialize repository with history
mkdir log-demo
cd log-demo
git init

# Create commit history
for i in {1..10}; do
  echo "Commit $i" > file$i.txt
  git add file$i.txt
  git commit -m "Commit $i: Add file$i"
done

# Basic log
git log

# Compact one-line format
git log --oneline

# Show last N commits
git log -5
git log -n 5

# Show commits with stats
git log --stat

# Show commits with full diff
git log -p
git log --patch
```

### Exercise 2: Log Formatting

```bash
# One line per commit
git log --oneline

# Short format
git log --pretty=short

# Medium format (default)
git log --pretty=medium

# Full format
git log --pretty=full

# Fuller format
git log --pretty=fuller

# Custom format
git log --pretty=format:"%h - %an, %ar : %s"

# Format placeholders:
# %H  - commit hash
# %h  - abbreviated commit hash
# %T  - tree hash
# %t  - abbreviated tree hash
# %P  - parent hashes
# %p  - abbreviated parent hashes
# %an - author name
# %ae - author email
# %ad - author date
# %ar - author date, relative
# %cn - committer name
# %ce - committer email
# %cd - committer date
# %cr - committer date, relative
# %s  - subject
# %b  - body
```

### Exercise 3: Colorful Log Output

```bash
# Custom colored format
git log --pretty=format:"%C(yellow)%h%C(reset) - %C(blue)%an%C(reset), %C(green)%ar%C(reset) : %s"

# With decorations (branches, tags)
git log --oneline --decorate

# Create alias for beautiful log
git config --global alias.lg "log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit --date=relative"

# Use alias
git lg

# Another useful alias
git config --global alias.lol "log --graph --decorate --pretty=oneline --abbrev-commit"
git lol
```

## Filtering Commits

### Exercise 4: Filtering by Date

```bash
# Commits since specific date
git log --since="2024-01-01"
git log --after="2024-01-01"

# Commits until specific date
git log --until="2024-12-31"
git log --before="2024-12-31"

# Commits in date range
git log --since="2024-01-01" --until="2024-12-31"

# Relative dates
git log --since="2 weeks ago"
git log --since="1 month ago"
git log --since="2024-01-01" --until="1 week ago"

# Commits from last N days
git log --since="7 days ago"
```

### Exercise 5: Filtering by Author

```bash
# Commits by specific author
git log --author="John Doe"

# Case-insensitive author search
git log --author="john"

# Multiple authors (regex)
git log --author="John\|Jane"

# Commits by committer
git log --committer="John Doe"

# Exclude author
git log --author="^(?!John Doe).*$"

# Show all authors
git log --format='%an' | sort -u
```

### Exercise 6: Filtering by Commit Message

```bash
# Search commit messages
git log --grep="fix"

# Case-insensitive search
git log --grep="fix" -i

# Multiple patterns (OR)
git log --grep="fix" --grep="bug"

# Multiple patterns (AND)
git log --grep="fix" --grep="bug" --all-match

# Invert match
git log --grep="fix" --invert-grep

# Regular expressions
git log --grep="^feat:"
git log --grep="fix.*memory"
```

### Exercise 7: Filtering by File or Path

```bash
# Commits affecting specific file
git log -- file.txt

# Commits affecting files in directory
git log -- src/

# Multiple files
git log -- file1.txt file2.txt

# Follow file through renames
git log --follow -- file.txt

# Show only file names
git log --name-only -- file.txt

# Show file status (added, modified, deleted)
git log --name-status -- file.txt

# Show files with stats
git log --stat -- file.txt
```

### Exercise 8: Filtering by Content Changes

```bash
# Commits that added or removed specific string
git log -S "function_name"

# Case-insensitive
git log -S "function_name" -i

# With regex
git log -G "function.*name"

# Show actual changes
git log -S "function_name" -p

# Commits that changed number of occurrences
git log -S "TODO" --pickaxe-all
```

## Visualizing History

### Exercise 9: Graph Visualization

```bash
# Simple graph
git log --graph

# Graph with one-line format
git log --graph --oneline

# Graph with all branches
git log --graph --oneline --all

# Detailed graph
git log --graph --oneline --all --decorate

# ASCII art graph
git log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr)%Creset' --abbrev-commit --date=relative --all

# Simplify graph
git log --graph --oneline --all --simplify-by-decoration
```

### Exercise 10: Branch-Specific History

```bash
# Commits on current branch
git log

# Commits on specific branch
git log main
git log feature-branch

# Commits in branch A but not in branch B
git log branch-a..branch-b

# Commits in either branch but not both
git log branch-a...branch-b

# Commits reachable from branch A
git log branch-a

# Commits not in main
git log main..HEAD
```

### Exercise 11: Merge Commits

```bash
# Show only merge commits
git log --merges

# Exclude merge commits
git log --no-merges

# Show first parent only (main branch history)
git log --first-parent

# Show merge commits with details
git log --merges -p

# Find merge commit for a branch
git log --merges --grep="Merge branch 'feature'"
```

## Advanced Log Techniques

### Exercise 12: Commit Ranges

```bash
# Commits from A to B (exclusive A)
git log A..B

# Commits reachable from B but not A
git log A..B

# Commits in either A or B but not both
git log A...B

# Commits since tag
git log v1.0.0..HEAD

# Commits between tags
git log v1.0.0..v2.0.0

# All commits not in main
git log main..
```

### Exercise 13: Limiting Output

```bash
# Last N commits
git log -10
git log -n 10

# Skip first N commits
git log --skip=5

# Limit by date and count
git log --since="1 week ago" -10

# Stop at first match
git log --grep="fix" --max-count=1

# Commits until specific commit
git log HEAD~5..HEAD
```

### Exercise 14: Sorting and Ordering

```bash
# Reverse order (oldest first)
git log --reverse

# Topological order
git log --topo-order

# Date order
git log --date-order

# Author date order
git log --author-date-order

# Sort by committer date
git log --pretty=format:"%h %cd %s" --date=short
```

### Exercise 15: File History and Blame

```bash
# Full history of file
git log -- file.txt

# History with diffs
git log -p -- file.txt

# Follow through renames
git log --follow -- file.txt

# Show who changed each line
git blame file.txt

# Blame with line numbers
git blame -L 10,20 file.txt

# Blame showing email
git blame -e file.txt

# Blame ignoring whitespace
git blame -w file.txt

# Show original commit for each line
git blame -C file.txt
```

## Searching History

### Exercise 16: Finding When Something Changed

```bash
# When was string added/removed?
git log -S "function_name" --oneline

# When did function change?
git log -G "function.*name" --oneline

# Show the actual changes
git log -S "function_name" -p

# Find when file was deleted
git log --diff-filter=D -- file.txt

# Find when file was added
git log --diff-filter=A -- file.txt

# Find when file was modified
git log --diff-filter=M -- file.txt
```

### Exercise 17: Finding Commits by Diff

```bash
# Commits that added files
git log --diff-filter=A --name-only

# Commits that deleted files
git log --diff-filter=D --name-only

# Commits that renamed files
git log --diff-filter=R --name-status

# Commits with large changes
git log --stat | grep -B 5 "files changed"

# Commits affecting specific line
git log -L 10,20:file.txt
```

### Exercise 18: Finding Bug Introduction

```bash
# Use git bisect with log
git log --oneline

# Find commit that introduced bug
git bisect start
git bisect bad HEAD
git bisect good v1.0.0

# Git will checkout commits to test
# Mark each as good or bad
# git bisect good
# git bisect bad

# When found:
git bisect reset

# Or use log to narrow down
git log --since="1 month ago" --grep="feature-x"
```

## Analyzing History

### Exercise 19: Statistics and Analysis

```bash
# Commit count
git rev-list --count HEAD

# Commits per author
git shortlog -sn

# Commits per author with email
git shortlog -sne

# Detailed author stats
git log --pretty=format:"%an" | sort | uniq -c | sort -rn

# Files changed most often
git log --pretty=format: --name-only | sort | uniq -c | sort -rn | head -10

# Lines added/removed per author
git log --author="John" --pretty=tformat: --numstat | awk '{add+=$1; del+=$2} END {print "Added:",add,"Deleted:",del}'

# Commit activity by day of week
git log --pretty=format:"%ad" --date=format:"%A" | sort | uniq -c
```

### Exercise 20: Repository Insights

```bash
# First commit
git log --reverse --oneline | head -1

# Last commit
git log -1 --oneline

# Total commits
git rev-list --all --count

# Branches with most commits
git for-each-ref --sort=-committerdate refs/heads/ --format='%(committerdate:short) %(refname:short)'

# Contributors
git log --format='%aN' | sort -u

# Commit frequency
git log --pretty=format:"%ad" --date=short | uniq -c

# Busiest files
git log --pretty=format: --name-only | sort | uniq -c | sort -rn | head -20

# Average commits per day
git log --pretty=format:"%ad" --date=short | uniq -c | awk '{sum+=$1} END {print sum/NR}'
```

## Practical Use Cases

### Exercise 21: Code Review Preparation

```bash
# Changes since last release
git log v1.0.0..HEAD --oneline

# Changes by specific author
git log --author="John" --since="1 week ago" --oneline

# Changes to specific module
git log --since="1 week ago" -- src/auth/

# Detailed changes for review
git log --since="1 week ago" -p -- src/

# Summary of changes
git log --since="1 week ago" --stat
```

### Exercise 22: Release Notes Generation

```bash
# Generate changelog
git log v1.0.0..v2.0.0 --pretty=format:"- %s" --no-merges

# Categorized changelog
git log v1.0.0..v2.0.0 --pretty=format:"- %s" --no-merges | grep "^- feat:"
git log v1.0.0..v2.0.0 --pretty=format:"- %s" --no-merges | grep "^- fix:"

# With commit hashes
git log v1.0.0..v2.0.0 --pretty=format:"- %s (%h)" --no-merges

# Contributors for release
git log v1.0.0..v2.0.0 --pretty=format:"%an" | sort -u
```

### Exercise 23: Debugging with History

```bash
# Find when bug was introduced
git log --since="1 month ago" --grep="feature-x" --oneline

# Check what changed in file
git log -p -- buggy-file.js

# Find commit that changed specific line
git log -L 42,42:file.js

# See file at specific commit
git show commit-hash:path/to/file.js

# Compare file across commits
git diff commit1:file.js commit2:file.js
```

## Log Best Practices

### Best Practices

1. **Use aliases for common formats**: Save time
2. **Filter early**: Use --since, --author, etc.
3. **Use --oneline for overview**: Quick scanning
4. **Use -p for details**: When investigating
5. **Follow files through renames**: Use --follow
6. **Search commit messages**: Use --grep
7. **Search code changes**: Use -S or -G
8. **Visualize with --graph**: Understand branches
9. **Exclude merges when needed**: Use --no-merges
10. **Limit output**: Use -n to avoid overwhelming output

## Validation Checklist

Before proceeding to the next module, ensure you can:

- ✓ View basic commit history
- ✓ Format log output
- ✓ Filter commits by date
- ✓ Filter commits by author
- ✓ Search commit messages
- ✓ Find commits affecting specific files
- ✓ Search for code changes
- ✓ Visualize history with graphs
- ✓ Analyze commit ranges
- ✓ Use git blame
- ✓ Generate statistics
- ✓ Create useful log aliases

## Quick Reference

```bash
# Basic log
git log                         # Full log
git log --oneline              # Compact format
git log -n 10                  # Last 10 commits
git log -p                     # With diffs
git log --stat                 # With stats

# Filtering
git log --since="1 week ago"   # By date
git log --author="John"        # By author
git log --grep="fix"           # By message
git log -- file.txt            # By file
git log -S "text"              # By content

# Visualization
git log --graph                # Show graph
git log --graph --all          # All branches
git log --oneline --graph      # Compact graph

# Ranges
git log A..B                   # Commits in B not in A
git log A...B                  # Symmetric difference

# Analysis
git shortlog -sn               # Commits per author
git log --follow -- file       # Follow renames
git blame file.txt             # Line-by-line history

# Formatting
git log --pretty=format:"%h %s"
git log --pretty=oneline
```

## Next Steps

Once you've completed all exercises in this module, proceed to:
- **15-undoing-changes**: Learn to undo and revert changes

## Resources

- Git Log Documentation: https://git-scm.com/docs/git-log
- Git Pretty Formats: https://git-scm.com/docs/pretty-formats
- Git Blame Documentation: https://git-scm.com/docs/git-blame

---

**Completion Time**: 2-3 hours  
**Difficulty Level**: Intermediate  
**Prerequisites**: Modules 01-13 completed
