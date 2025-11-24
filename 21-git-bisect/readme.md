# Git Bisect - Binary Search for Bugs

## Overview
This module covers git bisect, a powerful tool for finding which commit introduced a bug using binary search, making debugging efficient even in large codebases.

## Learning Objectives
- Understand binary search in Git
- Use git bisect to find bugs
- Automate bisect with scripts
- Handle complex bisect scenarios
- Integrate bisect into debugging workflow
- Optimize bisect performance

## Prerequisites
- Completed Modules 01-20
- Understanding of Git history
- Basic debugging skills
- Familiarity with testing

## Understanding Git Bisect

### What is Git Bisect?

Git bisect uses binary search to find the commit that introduced a bug, checking O(log n) commits instead of O(n).

### Exercise 1: Basic Bisect Concept

```bash
# Initialize repository
mkdir bisect-demo
cd bisect-demo
git init

# Create commit history
for i in {1..10}; do
  echo "Version $i" > app.js
  git add app.js
  git commit -m "Version $i"
done

# Bug introduced in version 7
# Without bisect: Check all 10 commits
# With bisect: Check only ~4 commits (log2(10))

# View history
git log --oneline
```

### Exercise 2: Manual Bisect

```bash
# Start bisect
git bisect start

# Mark current commit as bad (has bug)
git bisect bad

# Mark old commit as good (no bug)
git bisect good HEAD~9

# Git checks out middle commit
# Test the commit
# If bug present:
git bisect bad

# If bug not present:
git bisect good

# Repeat until Git finds the first bad commit
# Git will tell you: "X is the first bad commit"

# View bisect log
git bisect log

# End bisect
git bisect reset
```

### Exercise 3: Complete Bisect Example

```bash
# Create repository with bug
mkdir bug-finder
cd bug-finder
git init

# Create working versions
for i in {1..5}; do
  cat > calculator.js << EOF
function add(a, b) {
  return a + b;
}
module.exports = { add };
EOF
  git add calculator.js
  git commit -m "Version $i: Working"
done

# Introduce bug
cat > calculator.js << EOF
function add(a, b) {
  return a - b;  // BUG: Should be +
}
module.exports = { add };
EOF
git add calculator.js
git commit -m "Version 6: Bug introduced"

# More commits after bug
for i in {7..10}; do
  echo "// Version $i" >> calculator.js
  git add calculator.js
  git commit -m "Version $i: After bug"
done

# Start bisect
git bisect start
git bisect bad HEAD  # Current version has bug
git bisect good HEAD~9  # Version 1 was good

# Test each commit
# git bisect good/bad based on test results
# Git will identify commit 6 as first bad commit

git bisect reset
```

## Automated Bisect

### Exercise 4: Bisect with Test Script

```bash
# Create test script
cat > test.sh << 'EOF'
#!/bin/bash

# Run test
node -e "
const calc = require('./calculator.js');
const result = calc.add(2, 3);
if (result === 5) {
  process.exit(0);  // Good
} else {
  process.exit(1);  // Bad
}
"
EOF

chmod +x test.sh

# Run automated bisect
git bisect start
git bisect bad HEAD
git bisect good HEAD~9

# Let Git run test automatically
git bisect run ./test.sh

# Git will:
# 1. Check out commit
# 2. Run test.sh
# 3. Mark as good (exit 0) or bad (exit 1)
# 4. Repeat until found

# View result
git bisect log

# Reset
git bisect reset
```

### Exercise 5: Bisect with Complex Tests

```bash
# Create comprehensive test script
cat > test-suite.sh << 'EOF'
#!/bin/bash

# Exit codes:
# 0 = good
# 1-124, 126-127 = bad
# 125 = skip (can't test this commit)

# Check if test files exist
if [ ! -f "calculator.js" ]; then
  exit 125  # Skip this commit
fi

# Run linter
if ! node -c calculator.js 2>/dev/null; then
  exit 125  # Skip if syntax error
fi

# Run unit tests
if ! npm test 2>/dev/null; then
  exit 1  # Bad commit
fi

# Run integration tests
if ! npm run integration 2>/dev/null; then
  exit 1  # Bad commit
fi

exit 0  # Good commit
EOF

chmod +x test-suite.sh

# Run bisect
git bisect start HEAD HEAD~20
git bisect run ./test-suite.sh
```

### Exercise 6: Bisect with Build Step

```bash
# Create build and test script
cat > bisect-build-test.sh << 'EOF'
#!/bin/bash

set -e

# Clean previous build
rm -rf dist/

# Try to build
if ! npm run build 2>/dev/null; then
  exit 125  # Can't build, skip
fi

# Run tests
if ! npm test; then
  exit 1  # Tests fail, bad commit
fi

exit 0  # Tests pass, good commit
EOF

chmod +x bisect-build-test.sh

# Run bisect with build
git bisect start
git bisect bad HEAD
git bisect good v1.0.0
git bisect run ./bisect-build-test.sh
```

## Advanced Bisect Techniques

### Exercise 7: Bisect with Terms

```bash
# Use custom terms instead of good/bad
git bisect start --term-old=working --term-new=broken

# Mark commits
git bisect broken HEAD
git bisect working HEAD~10

# Use throughout bisect
git bisect working
git bisect broken

# Or use other terms
git bisect start --term-old=fast --term-new=slow
git bisect slow HEAD
git bisect fast HEAD~10
```

### Exercise 8: Bisect Visualization

```bash
# Start bisect
git bisect start HEAD HEAD~20

# View bisect progress
git bisect visualize

# Or with custom log format
git bisect visualize --oneline --graph

# View remaining commits to test
git bisect log | grep "# "

# See how many steps remain
# Approximately log2(remaining commits)
```

### Exercise 9: Bisect Skip

```bash
# Start bisect
git bisect start
git bisect bad HEAD
git bisect good HEAD~10

# Current commit can't be tested (build broken)
git bisect skip

# Skip range of commits
git bisect skip v1.0..v1.5

# Git will choose next testable commit
# May need more steps if many skips
```

### Exercise 10: Bisect with Path

```bash
# Bisect only commits affecting specific path
git bisect start -- src/module.js

# Only commits that modified src/module.js are considered
git bisect bad HEAD
git bisect good HEAD~20

# Useful for large repos with many unrelated changes
```

## Practical Bisect Scenarios

### Exercise 11: Finding Performance Regression

```bash
# Create performance test
cat > perf-test.sh << 'EOF'
#!/bin/bash

# Run performance test
start=$(date +%s%N)
node app.js
end=$(date +%s%N)

# Calculate duration in milliseconds
duration=$(( (end - start) / 1000000 ))

# Threshold: 100ms
if [ $duration -gt 100 ]; then
  echo "Too slow: ${duration}ms"
  exit 1  # Bad (slow)
else
  echo "Fast enough: ${duration}ms"
  exit 0  # Good (fast)
fi
EOF

chmod +x perf-test.sh

# Find when performance degraded
git bisect start
git bisect bad HEAD  # Current is slow
git bisect good v1.0.0  # v1.0.0 was fast
git bisect run ./perf-test.sh
```

### Exercise 12: Finding Memory Leak

```bash
# Create memory test
cat > memory-test.sh << 'EOF'
#!/bin/bash

# Run app and measure memory
node --expose-gc app.js &
PID=$!

sleep 5

# Get memory usage (in KB)
memory=$(ps -o rss= -p $PID)

kill $PID

# Threshold: 100MB
if [ $memory -gt 102400 ]; then
  echo "Memory leak: ${memory}KB"
  exit 1  # Bad
else
  echo "Memory OK: ${memory}KB"
  exit 0  # Good
fi
EOF

chmod +x memory-test.sh

# Find when leak was introduced
git bisect start HEAD v1.0.0
git bisect run ./memory-test.sh
```

### Exercise 13: Finding Breaking Change

```bash
# Create API compatibility test
cat > api-test.sh << 'EOF'
#!/bin/bash

# Test API compatibility
node -e "
const api = require('./api.js');

// Test expected API
if (typeof api.getData !== 'function') {
  console.error('API broken: getData missing');
  process.exit(1);
}

if (typeof api.saveData !== 'function') {
  console.error('API broken: saveData missing');
  process.exit(1);
}

// Test API behavior
const data = api.getData();
if (!Array.isArray(data)) {
  console.error('API broken: getData should return array');
  process.exit(1);
}

console.log('API compatible');
process.exit(0);
"
EOF

chmod +x api-test.sh

# Find breaking change
git bisect start HEAD v2.0.0
git bisect run ./api-test.sh
```

### Exercise 14: Finding Test Failure

```bash
# Find when specific test started failing
cat > specific-test.sh << 'EOF'
#!/bin/bash

# Run specific test
npm test -- --grep "user authentication"

exit $?
EOF

chmod +x specific-test.sh

# Bisect
git bisect start
git bisect bad HEAD
git bisect good HEAD~50
git bisect run ./specific-test.sh
```

## Bisect Best Practices

### Exercise 15: Bisect with Clean State

```bash
# Create script that ensures clean state
cat > bisect-clean.sh << 'EOF'
#!/bin/bash

# Clean build artifacts
rm -rf node_modules/ dist/ .cache/

# Install dependencies
npm install

# Run tests
npm test

exit $?
EOF

chmod +x bisect-clean.sh

# Bisect with clean state each time
git bisect start HEAD v1.0.0
git bisect run ./bisect-clean.sh
```

### Exercise 16: Bisect Log Analysis

```bash
# Start bisect
git bisect start
git bisect bad HEAD
git bisect good HEAD~20

# Make some progress
git bisect good
git bisect bad
git bisect good

# Save bisect log
git bisect log > bisect-session.log

# Reset and replay
git bisect reset
git bisect replay bisect-session.log

# Useful for:
# - Resuming interrupted bisect
# - Sharing bisect session
# - Documenting bug hunt
```

### Exercise 17: Bisect with Multiple Criteria

```bash
# Test multiple conditions
cat > multi-test.sh << 'EOF'
#!/bin/bash

# Test 1: Build succeeds
if ! npm run build; then
  exit 125  # Skip
fi

# Test 2: Unit tests pass
if ! npm test; then
  exit 1  # Bad
fi

# Test 3: Performance acceptable
start=$(date +%s%N)
node app.js
end=$(date +%s%N)
duration=$(( (end - start) / 1000000 ))

if [ $duration -gt 100 ]; then
  exit 1  # Bad (slow)
fi

# Test 4: Memory usage acceptable
# ... memory test ...

exit 0  # All tests pass
EOF

chmod +x multi-test.sh

git bisect start HEAD v1.0.0
git bisect run ./multi-test.sh
```

## Troubleshooting Bisect

### Exercise 18: Handling Bisect Issues

```bash
# Issue: Bisect stuck on unbuildable commits
# Solution: Skip them
git bisect skip

# Issue: Need to test manually
# Solution: Pause automated bisect
git bisect run ./test.sh
# Ctrl+C to stop
# Test manually
git bisect good/bad
# Resume
git bisect run ./test.sh

# Issue: Wrong good/bad markers
# Solution: Reset and restart
git bisect reset
git bisect start
git bisect bad HEAD
git bisect good <correct-commit>

# Issue: Bisect log lost
# Solution: View reflog
git reflog | grep bisect
```

### Exercise 19: Bisect with Merge Commits

```bash
# Bisect can be confused by merge commits
# Option 1: Use --first-parent
git bisect start --first-parent HEAD v1.0.0

# Only follows first parent (main branch)
# Ignores commits from merged branches

# Option 2: Skip merge commits in test
cat > test-no-merge.sh << 'EOF'
#!/bin/bash

# Skip merge commits
if git rev-parse HEAD | xargs git cat-file -p | grep -q "^parent.*parent"; then
  exit 125  # Skip merge commit
fi

# Test commit
npm test
exit $?
EOF

chmod +x test-no-merge.sh
git bisect run ./test-no-merge.sh
```

### Exercise 20: Bisect Performance Optimization

```bash
# Optimize bisect for large repos

# 1. Use shallow clone
git clone --depth 100 repo.git
cd repo
git bisect start HEAD HEAD~50

# 2. Use sparse checkout
git sparse-checkout init --cone
git sparse-checkout set src/module

# 3. Cache dependencies
cat > fast-test.sh << 'EOF'
#!/bin/bash

# Use cached node_modules if possible
if [ ! -d "node_modules" ]; then
  npm install
fi

npm test
EOF

# 4. Parallel testing (if safe)
cat > parallel-test.sh << 'EOF'
#!/bin/bash

npm test -- --parallel

exit $?
EOF
```

## Bisect Alternatives

### Exercise 21: When Not to Use Bisect

```bash
# Don't use bisect when:

# 1. Recent change (just check last few commits)
git log -5 --oneline
git show HEAD~2

# 2. Known commit range (test specific commits)
git log --oneline v1.0..v1.1
git checkout v1.0.5
# Test
git checkout v1.0.6
# Test

# 3. Continuous failure (not a regression)
# Use debugging tools instead

# 4. Non-deterministic bug (flaky tests)
# Fix test reliability first

# Use bisect when:
# - Bug is reproducible
# - Large commit range
# - Unknown when bug was introduced
# - Automated test available
```

### Exercise 22: Bisect vs Other Methods

```bash
# Bisect: O(log n) commits
git bisect start HEAD HEAD~100
# Tests ~7 commits

# Linear search: O(n) commits
for commit in $(git rev-list HEAD~100..HEAD); do
  git checkout $commit
  # Test
done
# Tests 100 commits

# Blame: Find who changed line
git blame file.js

# Log search: Find by message
git log --grep="feature X"

# Pickaxe: Find when string added/removed
git log -S "function_name"
```

## Validation Checklist

Before proceeding to the next module, ensure you can:

- ✓ Understand binary search concept
- ✓ Perform manual bisect
- ✓ Automate bisect with scripts
- ✓ Use bisect run effectively
- ✓ Handle bisect skip
- ✓ Use custom bisect terms
- ✓ Visualize bisect progress
- ✓ Find performance regressions
- ✓ Find breaking changes
- ✓ Handle bisect issues
- ✓ Optimize bisect performance
- ✓ Know when to use bisect

## Quick Reference

```bash
# Start bisect
git bisect start
git bisect bad <commit>     # Has bug
git bisect good <commit>    # No bug

# Mark commits
git bisect good             # Current is good
git bisect bad              # Current is bad
git bisect skip             # Can't test current

# Automated bisect
git bisect run <script>     # Run script automatically

# Custom terms
git bisect start --term-old=working --term-new=broken

# Visualization
git bisect visualize        # View progress
git bisect log              # View log

# Control
git bisect reset            # End bisect
git bisect replay <file>    # Replay session

# Options
git bisect start --first-parent  # Follow first parent only
git bisect start -- <path>       # Only commits affecting path
```

## Next Steps

Once you've completed all exercises in this module, proceed to:
- **22-git-reflog**: Learn reference logs and recovery

## Resources

- Git Bisect Documentation: https://git-scm.com/docs/git-bisect
- Bisect Tutorial: https://git-scm.com/book/en/v2/Git-Tools-Debugging-with-Git
- Binary Search: https://en.wikipedia.org/wiki/Binary_search_algorithm

---

**Completion Time**: 2-3 hours  
**Difficulty Level**: Intermediate to Advanced  
**Prerequisites**: Modules 01-20 completed
