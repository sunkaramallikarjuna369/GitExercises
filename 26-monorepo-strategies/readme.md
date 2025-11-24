# Monorepo Strategies - Managing Multiple Projects in One Repository

## Overview
This module covers monorepo (monolithic repository) strategies for managing multiple projects, services, and packages in a single Git repository, including tooling and best practices.

## Learning Objectives
- Understand monorepo vs polyrepo
- Set up monorepo structure
- Use monorepo tools (Nx, Turborepo, Lerna)
- Implement efficient CI/CD for monorepos
- Manage dependencies in monorepos
- Scale monorepo workflows

## Prerequisites
- Completed Modules 01-25
- Understanding of project structure
- Familiarity with package managers
- Experience with CI/CD pipelines

## Understanding Monorepos

### Exercise 1: Monorepo vs Polyrepo

```bash
# Polyrepo (multiple repositories):
# - service-a/
# - service-b/
# - shared-lib/

# Pros:
# - Independent versioning
# - Separate access control
# - Smaller repositories

# Cons:
# - Dependency management complex
# - Code sharing difficult
# - Coordinated changes hard

# Monorepo (single repository):
# - monorepo/
#   - packages/service-a/
#   - packages/service-b/
#   - packages/shared-lib/

# Pros:
# - Atomic commits across projects
# - Easy code sharing
# - Simplified dependency management
# - Single source of truth

# Cons:
# - Large repository size
# - Requires tooling
# - CI/CD complexity
```

### Exercise 2: Basic Monorepo Structure

```bash
# Initialize monorepo
mkdir monorepo-demo
cd monorepo-demo
git init

# Create structure
mkdir -p packages/service-a
mkdir -p packages/service-b
mkdir -p packages/shared-lib
mkdir -p tools
mkdir -p docs

# Root package.json
cat > package.json << 'EOF'
{
  "name": "monorepo-demo",
  "private": true,
  "workspaces": [
    "packages/*"
  ],
  "scripts": {
    "build": "npm run build --workspaces",
    "test": "npm run test --workspaces",
    "lint": "npm run lint --workspaces"
  }
}
EOF

# Create packages
cat > packages/service-a/package.json << 'EOF'
{
  "name": "@monorepo/service-a",
  "version": "1.0.0",
  "dependencies": {
    "@monorepo/shared-lib": "*"
  }
}
EOF

cat > packages/service-b/package.json << 'EOF'
{
  "name": "@monorepo/service-b",
  "version": "1.0.0",
  "dependencies": {
    "@monorepo/shared-lib": "*"
  }
}
EOF

cat > packages/shared-lib/package.json << 'EOF'
{
  "name": "@monorepo/shared-lib",
  "version": "1.0.0"
}
EOF

# Install dependencies
npm install

# Commit structure
git add .
git commit -m "chore: initialize monorepo structure"
```

## Monorepo Tools

### Exercise 3: NPM Workspaces

```bash
# Root package.json with workspaces
cat > package.json << 'EOF'
{
  "name": "monorepo",
  "private": true,
  "workspaces": [
    "packages/*",
    "apps/*"
  ],
  "scripts": {
    "build": "npm run build -ws",
    "test": "npm test -ws",
    "lint": "npm run lint -ws"
  }
}
EOF

# Install all dependencies
npm install

# Run command in specific workspace
npm run build --workspace=packages/service-a

# Run command in all workspaces
npm run test --workspaces

# Add dependency to workspace
npm install lodash --workspace=packages/service-a

# Link local packages
# Automatically handled by workspaces
```

### Exercise 4: Yarn Workspaces

```bash
# Root package.json
cat > package.json << 'EOF'
{
  "name": "monorepo",
  "private": true,
  "workspaces": [
    "packages/*"
  ]
}
EOF

# Install dependencies
yarn install

# Run command in workspace
yarn workspace @monorepo/service-a build

# Run command in all workspaces
yarn workspaces run build

# Add dependency
yarn workspace @monorepo/service-a add lodash

# Run script from root
yarn build
```

### Exercise 5: Lerna Setup

```bash
# Install Lerna
npm install -g lerna

# Initialize Lerna monorepo
lerna init

# Creates lerna.json
cat > lerna.json << 'EOF'
{
  "version": "independent",
  "npmClient": "npm",
  "packages": [
    "packages/*"
  ],
  "command": {
    "publish": {
      "conventionalCommits": true,
      "message": "chore(release): publish"
    }
  }
}
EOF

# Bootstrap (install dependencies)
lerna bootstrap

# Run command in all packages
lerna run build

# Run command in specific package
lerna run build --scope=@monorepo/service-a

# Publish packages
lerna publish

# Version packages
lerna version
```

### Exercise 6: Nx Monorepo

```bash
# Create Nx workspace
npx create-nx-workspace@latest monorepo-nx

# Generate application
nx generate @nx/node:application service-a

# Generate library
nx generate @nx/node:library shared-lib

# Build project
nx build service-a

# Test project
nx test service-a

# Run affected commands (only changed projects)
nx affected:build
nx affected:test

# View dependency graph
nx graph

# Cache configuration
cat > nx.json << 'EOF'
{
  "tasksRunnerOptions": {
    "default": {
      "runner": "nx/tasks-runners/default",
      "options": {
        "cacheableOperations": ["build", "test", "lint"]
      }
    }
  }
}
EOF
```

### Exercise 7: Turborepo Setup

```bash
# Create Turborepo
npx create-turbo@latest

# turbo.json configuration
cat > turbo.json << 'EOF'
{
  "$schema": "https://turbo.build/schema.json",
  "pipeline": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["dist/**"]
    },
    "test": {
      "dependsOn": ["build"],
      "outputs": []
    },
    "lint": {
      "outputs": []
    },
    "dev": {
      "cache": false
    }
  }
}
EOF

# Run tasks
turbo run build
turbo run test
turbo run lint

# Run in parallel
turbo run build test lint

# Run only affected
turbo run build --filter=...@monorepo/service-a
```

## Monorepo Workflows

### Exercise 8: Dependency Management

```bash
# Shared dependencies in root
cat > package.json << 'EOF'
{
  "name": "monorepo",
  "private": true,
  "workspaces": ["packages/*"],
  "devDependencies": {
    "typescript": "^5.0.0",
    "eslint": "^8.0.0",
    "jest": "^29.0.0"
  }
}
EOF

# Package-specific dependencies
cat > packages/service-a/package.json << 'EOF'
{
  "name": "@monorepo/service-a",
  "dependencies": {
    "express": "^4.18.0",
    "@monorepo/shared-lib": "*"
  }
}
EOF

# Install all
npm install

# Update all packages
npm update --workspaces

# Check for outdated
npm outdated --workspaces
```

### Exercise 9: Code Sharing

```bash
# Create shared library
mkdir -p packages/shared-lib/src

cat > packages/shared-lib/src/index.ts << 'EOF'
export function formatDate(date: Date): string {
  return date.toISOString();
}

export function validateEmail(email: string): boolean {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
}
EOF

cat > packages/shared-lib/package.json << 'EOF'
{
  "name": "@monorepo/shared-lib",
  "version": "1.0.0",
  "main": "dist/index.js",
  "types": "dist/index.d.ts",
  "scripts": {
    "build": "tsc"
  }
}
EOF

# Use in service-a
cat > packages/service-a/src/index.ts << 'EOF'
import { formatDate, validateEmail } from '@monorepo/shared-lib';

console.log(formatDate(new Date()));
console.log(validateEmail('test@example.com'));
EOF

# Build shared library first
npm run build --workspace=@monorepo/shared-lib

# Build service-a
npm run build --workspace=@monorepo/service-a
```

### Exercise 10: Versioning Strategy

```bash
# Independent versioning (Lerna)
cat > lerna.json << 'EOF'
{
  "version": "independent",
  "packages": ["packages/*"]
}
EOF

# Each package has its own version
# packages/service-a: 1.0.0
# packages/service-b: 2.1.0
# packages/shared-lib: 1.5.0

# Fixed versioning
cat > lerna.json << 'EOF'
{
  "version": "1.0.0",
  "packages": ["packages/*"]
}
EOF

# All packages share same version
# All packages: 1.0.0

# Semantic versioning
lerna version patch  # 1.0.0 -> 1.0.1
lerna version minor  # 1.0.1 -> 1.1.0
lerna version major  # 1.1.0 -> 2.0.0
```

## Monorepo CI/CD

### Exercise 11: Affected-Only CI

```bash
# GitHub Actions with affected detection
cat > .github/workflows/ci.yml << 'EOF'
name: CI

on: [push, pull_request]

jobs:
  affected:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
      with:
        fetch-depth: 0
    
    - name: Setup Node
      uses: actions/setup-node@v3
      with:
        node-version: '18'
    
    - name: Install dependencies
      run: npm ci
    
    - name: Build affected
      run: npx nx affected:build --base=origin/main
    
    - name: Test affected
      run: npx nx affected:test --base=origin/main
    
    - name: Lint affected
      run: npx nx affected:lint --base=origin/main
EOF
```

### Exercise 12: Turborepo CI

```bash
cat > .github/workflows/turbo-ci.yml << 'EOF'
name: Turborepo CI

on: [push, pull_request]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Node
      uses: actions/setup-node@v3
      with:
        node-version: '18'
    
    - name: Cache turbo
      uses: actions/cache@v3
      with:
        path: .turbo
        key: ${{ runner.os }}-turbo-${{ github.sha }}
        restore-keys: |
          ${{ runner.os }}-turbo-
    
    - name: Install dependencies
      run: npm ci
    
    - name: Build
      run: turbo run build
    
    - name: Test
      run: turbo run test
    
    - name: Lint
      run: turbo run lint
EOF
```

### Exercise 13: Selective Deployment

```bash
cat > .github/workflows/deploy.yml << 'EOF'
name: Deploy

on:
  push:
    branches: [main]

jobs:
  detect-changes:
    runs-on: ubuntu-latest
    outputs:
      service-a: ${{ steps.filter.outputs.service-a }}
      service-b: ${{ steps.filter.outputs.service-b }}
    steps:
    - uses: actions/checkout@v3
    - uses: dorny/paths-filter@v2
      id: filter
      with:
        filters: |
          service-a:
            - 'packages/service-a/**'
            - 'packages/shared-lib/**'
          service-b:
            - 'packages/service-b/**'
            - 'packages/shared-lib/**'
  
  deploy-service-a:
    needs: detect-changes
    if: needs.detect-changes.outputs.service-a == 'true'
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    - run: npm ci
    - run: npm run build --workspace=@monorepo/service-a
    - run: ./deploy-service-a.sh
  
  deploy-service-b:
    needs: detect-changes
    if: needs.detect-changes.outputs.service-b == 'true'
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    - run: npm ci
    - run: npm run build --workspace=@monorepo/service-b
    - run: ./deploy-service-b.sh
EOF
```

## Advanced Monorepo Patterns

### Exercise 14: Build Orchestration

```bash
# Define build order in turbo.json
cat > turbo.json << 'EOF'
{
  "pipeline": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["dist/**"]
    },
    "test": {
      "dependsOn": ["build"],
      "outputs": ["coverage/**"]
    },
    "deploy": {
      "dependsOn": ["build", "test"],
      "outputs": []
    }
  }
}
EOF

# Turborepo automatically builds in correct order
turbo run deploy
# 1. Builds shared-lib
# 2. Builds service-a and service-b (parallel)
# 3. Tests all (parallel)
# 4. Deploys all (parallel)
```

### Exercise 15: Caching Strategy

```bash
# Nx caching
cat > nx.json << 'EOF'
{
  "tasksRunnerOptions": {
    "default": {
      "runner": "nx/tasks-runners/default",
      "options": {
        "cacheableOperations": ["build", "test", "lint"],
        "cacheDirectory": ".nx/cache"
      }
    }
  }
}
EOF

# Remote caching (Nx Cloud)
npx nx connect-to-nx-cloud

# Turborepo remote caching
turbo login
turbo link

# Cache is shared across CI and developers
# Speeds up builds significantly
```

### Exercise 16: Code Generation

```bash
# Nx generators
nx generate @nx/node:application new-service

# Custom generator
cat > tools/generators/service/index.ts << 'EOF'
export default async function (tree, schema) {
  const name = schema.name;
  
  // Generate package.json
  tree.write(
    `packages/${name}/package.json`,
    JSON.stringify({
      name: `@monorepo/${name}`,
      version: '1.0.0'
    }, null, 2)
  );
  
  // Generate source files
  tree.write(
    `packages/${name}/src/index.ts`,
    `export function ${name}() {\n  console.log('${name}');\n}\n`
  );
}
EOF

# Use generator
nx workspace-generator service --name=new-service
```

### Exercise 17: Dependency Graph

```bash
# Visualize dependencies (Nx)
nx graph

# Visualize dependencies (custom script)
cat > tools/dependency-graph.js << 'EOF'
const fs = require('fs');
const path = require('path');

function getDependencies(packagePath) {
  const pkg = JSON.parse(
    fs.readFileSync(path.join(packagePath, 'package.json'), 'utf8')
  );
  return Object.keys(pkg.dependencies || {})
    .filter(dep => dep.startsWith('@monorepo/'));
}

function buildGraph() {
  const packages = fs.readdirSync('packages');
  const graph = {};
  
  packages.forEach(pkg => {
    const deps = getDependencies(`packages/${pkg}`);
    graph[pkg] = deps.map(d => d.replace('@monorepo/', ''));
  });
  
  return graph;
}

console.log(JSON.stringify(buildGraph(), null, 2));
EOF

node tools/dependency-graph.js
```

## Monorepo Best Practices

### Exercise 18: Project Structure

```bash
# Recommended structure
monorepo/
├── packages/           # Shared libraries
│   ├── shared-lib/
│   ├── ui-components/
│   └── utils/
├── apps/              # Applications
│   ├── web-app/
│   ├── mobile-app/
│   └── admin-panel/
├── services/          # Backend services
│   ├── api-gateway/
│   ├── auth-service/
│   └── data-service/
├── tools/             # Build tools and scripts
│   ├── generators/
│   └── scripts/
├── docs/              # Documentation
├── .github/           # CI/CD workflows
├── package.json       # Root package.json
├── turbo.json         # Turborepo config
└── tsconfig.json      # Shared TypeScript config
```

### Exercise 19: Shared Configuration

```bash
# Root tsconfig.json
cat > tsconfig.json << 'EOF'
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true
  }
}
EOF

# Package-specific tsconfig.json
cat > packages/service-a/tsconfig.json << 'EOF'
{
  "extends": "../../tsconfig.json",
  "compilerOptions": {
    "outDir": "./dist",
    "rootDir": "./src"
  },
  "include": ["src/**/*"]
}
EOF

# Shared ESLint config
cat > .eslintrc.js << 'EOF'
module.exports = {
  root: true,
  extends: ['eslint:recommended'],
  env: {
    node: true,
    es2020: true
  }
};
EOF
```

### Exercise 20: Monorepo Migration

```bash
# Migrate from polyrepo to monorepo

# 1. Create monorepo structure
mkdir monorepo
cd monorepo
git init

# 2. Add first repository
git remote add service-a https://github.com/user/service-a.git
git fetch service-a
git merge --allow-unrelated-histories service-a/main
git mv * packages/service-a/

# 3. Add second repository
git remote add service-b https://github.com/user/service-b.git
git fetch service-b
git merge --allow-unrelated-histories service-b/main
git mv * packages/service-b/

# 4. Set up monorepo tooling
npm init -y
# Configure workspaces, turbo, etc.

# 5. Update imports and dependencies
# Change: import { x } from 'shared-lib'
# To: import { x } from '@monorepo/shared-lib'

# 6. Commit and push
git add .
git commit -m "chore: migrate to monorepo"
git push origin main
```

## Validation Checklist

Before proceeding to the next module, ensure you can:

- ✓ Understand monorepo vs polyrepo
- ✓ Set up monorepo structure
- ✓ Use NPM/Yarn workspaces
- ✓ Configure Lerna
- ✓ Use Nx for monorepos
- ✓ Use Turborepo
- ✓ Manage dependencies in monorepo
- ✓ Share code between packages
- ✓ Implement affected-only CI
- ✓ Deploy selectively
- ✓ Use build caching
- ✓ Visualize dependency graph
- ✓ Follow monorepo best practices

## Quick Reference

```bash
# NPM Workspaces
npm install
npm run build --workspaces
npm run build --workspace=package-name

# Lerna
lerna bootstrap
lerna run build
lerna publish

# Nx
nx build project-name
nx affected:build
nx graph

# Turborepo
turbo run build
turbo run build test lint
turbo run build --filter=package-name
```

## Next Steps

Once you've completed all exercises in this module, proceed to:
- **27-code-review**: Learn code review best practices

## Resources

- Nx: https://nx.dev/
- Turborepo: https://turbo.build/
- Lerna: https://lerna.js.org/
- NPM Workspaces: https://docs.npmjs.com/cli/v7/using-npm/workspaces

---

**Completion Time**: 3-4 hours  
**Difficulty Level**: Advanced  
**Prerequisites**: Modules 01-25 completed
