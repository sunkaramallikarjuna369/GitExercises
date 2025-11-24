# CI/CD Integration - Continuous Integration and Deployment with Git

## Overview
This module covers integrating Git with CI/CD pipelines, including GitHub Actions, GitLab CI, Jenkins, and other automation tools for continuous integration and deployment.

## Learning Objectives
- Understand CI/CD concepts
- Configure GitHub Actions workflows
- Set up GitLab CI pipelines
- Integrate with Jenkins
- Implement automated testing
- Deploy applications automatically

## Prerequisites
- Completed Modules 01-24
- Understanding of Git workflows
- Basic DevOps knowledge
- Familiarity with YAML syntax

## Understanding CI/CD

### Exercise 1: CI/CD Concepts

```bash
# Continuous Integration (CI):
# - Automated build on every commit
# - Run tests automatically
# - Lint and code quality checks
# - Fast feedback on code changes

# Continuous Deployment (CD):
# - Automated deployment to staging
# - Automated deployment to production
# - Rollback capabilities
# - Environment management

# CI/CD Pipeline stages:
# 1. Trigger (push, PR, tag)
# 2. Build
# 3. Test
# 4. Security scan
# 5. Deploy to staging
# 6. Integration tests
# 7. Deploy to production
```

### Exercise 2: Git Hooks for CI/CD

```bash
# Pre-push hook for local CI
cat > .git/hooks/pre-push << 'EOF'
#!/bin/bash

echo "Running pre-push checks..."

# Run tests
if ! npm test; then
    echo "Tests failed! Push aborted."
    exit 1
fi

# Run linter
if ! npm run lint; then
    echo "Linting failed! Push aborted."
    exit 1
fi

echo "Pre-push checks passed!"
exit 0
EOF

chmod +x .git/hooks/pre-push

# Test hook
git push origin feature-branch
```

## GitHub Actions

### Exercise 3: Basic GitHub Actions Workflow

```bash
# Create workflow directory
mkdir -p .github/workflows

# Create CI workflow
cat > .github/workflows/ci.yml << 'EOF'
name: CI

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main, develop ]

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
    
    - name: Install dependencies
      run: npm ci
    
    - name: Run linter
      run: npm run lint
    
    - name: Run tests
      run: npm test
    
    - name: Build
      run: npm run build
EOF

git add .github/workflows/ci.yml
git commit -m "ci: add GitHub Actions workflow"
git push origin main
```

### Exercise 4: Multi-Job Workflow

```bash
cat > .github/workflows/multi-job.yml << 'EOF'
name: Multi-Job CI

on: [push, pull_request]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    - uses: actions/setup-node@v3
      with:
        node-version: '18'
    - run: npm ci
    - run: npm run lint
  
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [16, 18, 20]
    steps:
    - uses: actions/checkout@v3
    - uses: actions/setup-node@v3
      with:
        node-version: ${{ matrix.node-version }}
    - run: npm ci
    - run: npm test
  
  build:
    needs: [lint, test]
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    - uses: actions/setup-node@v3
      with:
        node-version: '18'
    - run: npm ci
    - run: npm run build
    - uses: actions/upload-artifact@v3
      with:
        name: build-artifacts
        path: dist/
EOF
```

### Exercise 5: Deployment Workflow

```bash
cat > .github/workflows/deploy.yml << 'EOF'
name: Deploy

on:
  push:
    branches: [ main ]
    tags:
      - 'v*'

jobs:
  deploy-staging:
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment:
      name: staging
      url: https://staging.example.com
    steps:
    - uses: actions/checkout@v3
    - name: Deploy to staging
      run: |
        echo "Deploying to staging..."
        # Deploy commands here
  
  deploy-production:
    if: startsWith(github.ref, 'refs/tags/v')
    runs-on: ubuntu-latest
    environment:
      name: production
      url: https://example.com
    steps:
    - uses: actions/checkout@v3
    - name: Deploy to production
      run: |
        echo "Deploying to production..."
        # Deploy commands here
EOF
```

### Exercise 6: GitHub Actions with Secrets

```bash
cat > .github/workflows/secrets.yml << 'EOF'
name: Deploy with Secrets

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    
    - name: Configure AWS credentials
      uses: aws-actions/configure-aws-credentials@v2
      with:
        aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
        aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        aws-region: us-east-1
    
    - name: Deploy to S3
      run: |
        aws s3 sync dist/ s3://my-bucket/
    
    - name: Notify Slack
      uses: 8398a7/action-slack@v3
      with:
        status: ${{ job.status }}
        webhook_url: ${{ secrets.SLACK_WEBHOOK }}
      if: always()
EOF

# Add secrets in GitHub:
# Settings → Secrets and variables → Actions → New repository secret
```

## GitLab CI/CD

### Exercise 7: Basic GitLab CI Pipeline

```bash
cat > .gitlab-ci.yml << 'EOF'
stages:
  - build
  - test
  - deploy

variables:
  NODE_VERSION: "18"

before_script:
  - npm ci

build:
  stage: build
  script:
    - npm run build
  artifacts:
    paths:
      - dist/
    expire_in: 1 hour

test:
  stage: test
  script:
    - npm run lint
    - npm test
  coverage: '/Coverage: \d+\.\d+%/'

deploy:
  stage: deploy
  script:
    - echo "Deploying application..."
    - npm run deploy
  only:
    - main
EOF

git add .gitlab-ci.yml
git commit -m "ci: add GitLab CI pipeline"
git push origin main
```

### Exercise 8: GitLab CI with Environments

```bash
cat > .gitlab-ci.yml << 'EOF'
stages:
  - build
  - test
  - deploy

build:
  stage: build
  script:
    - npm ci
    - npm run build
  artifacts:
    paths:
      - dist/

test:
  stage: test
  script:
    - npm ci
    - npm test

deploy_staging:
  stage: deploy
  script:
    - echo "Deploying to staging..."
    - ./deploy.sh staging
  environment:
    name: staging
    url: https://staging.example.com
  only:
    - develop

deploy_production:
  stage: deploy
  script:
    - echo "Deploying to production..."
    - ./deploy.sh production
  environment:
    name: production
    url: https://example.com
  only:
    - main
  when: manual
EOF
```

### Exercise 9: GitLab CI with Docker

```bash
cat > .gitlab-ci.yml << 'EOF'
image: docker:latest

services:
  - docker:dind

variables:
  DOCKER_DRIVER: overlay2
  IMAGE_TAG: $CI_REGISTRY_IMAGE:$CI_COMMIT_REF_SLUG

stages:
  - build
  - test
  - push

build:
  stage: build
  script:
    - docker build -t $IMAGE_TAG .
    - docker save $IMAGE_TAG > image.tar
  artifacts:
    paths:
      - image.tar

test:
  stage: test
  script:
    - docker load < image.tar
    - docker run $IMAGE_TAG npm test

push:
  stage: push
  script:
    - docker load < image.tar
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY
    - docker push $IMAGE_TAG
  only:
    - main
EOF
```

## Jenkins Integration

### Exercise 10: Jenkinsfile Pipeline

```bash
cat > Jenkinsfile << 'EOF'
pipeline {
    agent any
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        
        stage('Install') {
            steps {
                sh 'npm ci'
            }
        }
        
        stage('Lint') {
            steps {
                sh 'npm run lint'
            }
        }
        
        stage('Test') {
            steps {
                sh 'npm test'
            }
        }
        
        stage('Build') {
            steps {
                sh 'npm run build'
            }
        }
        
        stage('Deploy') {
            when {
                branch 'main'
            }
            steps {
                sh './deploy.sh'
            }
        }
    }
    
    post {
        success {
            echo 'Pipeline succeeded!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}
EOF

git add Jenkinsfile
git commit -m "ci: add Jenkins pipeline"
```

### Exercise 11: Jenkins with Git Triggers

```bash
cat > Jenkinsfile << 'EOF'
pipeline {
    agent any
    
    triggers {
        // Poll SCM every 5 minutes
        pollSCM('H/5 * * * *')
        
        // Or use webhook (better)
        // Configure in Jenkins: GitHub hook trigger for GITScm polling
    }
    
    environment {
        NODE_ENV = 'production'
        AWS_REGION = 'us-east-1'
    }
    
    stages {
        stage('Build') {
            steps {
                sh 'npm ci'
                sh 'npm run build'
            }
        }
        
        stage('Test') {
            parallel {
                stage('Unit Tests') {
                    steps {
                        sh 'npm run test:unit'
                    }
                }
                stage('Integration Tests') {
                    steps {
                        sh 'npm run test:integration'
                    }
                }
            }
        }
        
        stage('Deploy') {
            steps {
                script {
                    if (env.BRANCH_NAME == 'main') {
                        sh './deploy-production.sh'
                    } else if (env.BRANCH_NAME == 'develop') {
                        sh './deploy-staging.sh'
                    }
                }
            }
        }
    }
}
EOF
```

## Advanced CI/CD Patterns

### Exercise 12: Matrix Testing

```bash
# GitHub Actions matrix
cat > .github/workflows/matrix.yml << 'EOF'
name: Matrix Testing

on: [push, pull_request]

jobs:
  test:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
        node-version: [16, 18, 20]
        include:
          - os: ubuntu-latest
            node-version: 20
            experimental: true
    
    steps:
    - uses: actions/checkout@v3
    - uses: actions/setup-node@v3
      with:
        node-version: ${{ matrix.node-version }}
    - run: npm ci
    - run: npm test
EOF
```

### Exercise 13: Conditional Workflows

```bash
cat > .github/workflows/conditional.yml << 'EOF'
name: Conditional Workflow

on:
  push:
    branches: [ main, develop ]
    paths:
      - 'src/**'
      - 'package.json'

jobs:
  build:
    if: github.event_name == 'push'
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    - run: npm ci
    - run: npm run build
  
  deploy:
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    needs: build
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    - run: echo "Deploying..."
EOF
```

### Exercise 14: Caching Dependencies

```bash
cat > .github/workflows/cache.yml << 'EOF'
name: CI with Caching

on: [push, pull_request]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    
    - name: Cache node modules
      uses: actions/cache@v3
      with:
        path: ~/.npm
        key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
        restore-keys: |
          ${{ runner.os }}-node-
    
    - uses: actions/setup-node@v3
      with:
        node-version: '18'
    
    - run: npm ci
    - run: npm test
    - run: npm run build
EOF
```

### Exercise 15: Monorepo CI/CD

```bash
cat > .github/workflows/monorepo.yml << 'EOF'
name: Monorepo CI

on:
  push:
    branches: [ main ]

jobs:
  changes:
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
          service-b:
            - 'packages/service-b/**'
  
  build-service-a:
    needs: changes
    if: needs.changes.outputs.service-a == 'true'
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    - run: npm ci
    - run: npm run build --workspace=service-a
  
  build-service-b:
    needs: changes
    if: needs.changes.outputs.service-b == 'true'
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    - run: npm ci
    - run: npm run build --workspace=service-b
EOF
```

## Deployment Strategies

### Exercise 16: Blue-Green Deployment

```bash
cat > .github/workflows/blue-green.yml << 'EOF'
name: Blue-Green Deployment

on:
  push:
    tags:
      - 'v*'

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    
    - name: Deploy to Green
      run: |
        # Deploy to green environment
        ./deploy.sh green
    
    - name: Run Smoke Tests
      run: |
        # Test green environment
        ./smoke-tests.sh green
    
    - name: Switch Traffic
      run: |
        # Switch load balancer to green
        ./switch-traffic.sh green
    
    - name: Monitor
      run: |
        # Monitor for 5 minutes
        sleep 300
        ./check-health.sh
    
    - name: Rollback if needed
      if: failure()
      run: |
        ./switch-traffic.sh blue
EOF
```

### Exercise 17: Canary Deployment

```bash
cat > .github/workflows/canary.yml << 'EOF'
name: Canary Deployment

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    
    - name: Deploy Canary (10%)
      run: |
        ./deploy-canary.sh 10
    
    - name: Monitor Canary
      run: |
        sleep 300
        ./check-metrics.sh canary
    
    - name: Increase to 50%
      run: |
        ./deploy-canary.sh 50
        sleep 300
        ./check-metrics.sh canary
    
    - name: Full Deployment
      run: |
        ./deploy-canary.sh 100
    
    - name: Rollback if needed
      if: failure()
      run: |
        ./rollback.sh
EOF
```

### Exercise 18: Feature Flag Deployment

```bash
cat > .github/workflows/feature-flags.yml << 'EOF'
name: Deploy with Feature Flags

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    
    - name: Build
      run: npm run build
    
    - name: Deploy
      run: ./deploy.sh
    
    - name: Enable Feature for 10%
      run: |
        curl -X POST https://feature-flags.example.com/api/features \
          -H "Authorization: Bearer ${{ secrets.FEATURE_FLAG_TOKEN }}" \
          -d '{"feature": "new-dashboard", "percentage": 10}'
    
    - name: Monitor
      run: |
        sleep 600
        ./check-metrics.sh new-dashboard
    
    - name: Gradually Increase
      run: |
        for percent in 25 50 75 100; do
          curl -X PATCH https://feature-flags.example.com/api/features/new-dashboard \
            -H "Authorization: Bearer ${{ secrets.FEATURE_FLAG_TOKEN }}" \
            -d "{\"percentage\": $percent}"
          sleep 600
          ./check-metrics.sh new-dashboard
        done
EOF
```

## CI/CD Best Practices

### Exercise 19: Fast Feedback Loop

```bash
cat > .github/workflows/fast-feedback.yml << 'EOF'
name: Fast Feedback

on: [push, pull_request]

jobs:
  quick-checks:
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
    - uses: actions/checkout@v3
    - uses: actions/setup-node@v3
      with:
        node-version: '18'
    - run: npm ci
    - run: npm run lint
    - run: npm run test:unit
  
  full-tests:
    needs: quick-checks
    runs-on: ubuntu-latest
    timeout-minutes: 30
    steps:
    - uses: actions/checkout@v3
    - uses: actions/setup-node@v3
      with:
        node-version: '18'
    - run: npm ci
    - run: npm run test:integration
    - run: npm run test:e2e
EOF
```

### Exercise 20: CI/CD Monitoring

```bash
cat > .github/workflows/monitoring.yml << 'EOF'
name: CI/CD with Monitoring

on: [push]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    
    - name: Deploy
      run: ./deploy.sh
    
    - name: Record Deployment
      run: |
        curl -X POST https://monitoring.example.com/api/deployments \
          -H "Authorization: Bearer ${{ secrets.MONITORING_TOKEN }}" \
          -d '{
            "service": "my-app",
            "version": "${{ github.sha }}",
            "environment": "production",
            "deployed_by": "${{ github.actor }}"
          }'
    
    - name: Check Metrics
      run: |
        # Wait for metrics to stabilize
        sleep 300
        
        # Check error rate
        error_rate=$(curl -s https://monitoring.example.com/api/metrics/error_rate)
        if (( $(echo "$error_rate > 0.01" | bc -l) )); then
          echo "Error rate too high: $error_rate"
          exit 1
        fi
    
    - name: Rollback on Failure
      if: failure()
      run: |
        ./rollback.sh
        curl -X POST https://monitoring.example.com/api/rollbacks \
          -H "Authorization: Bearer ${{ secrets.MONITORING_TOKEN }}" \
          -d '{"service": "my-app", "reason": "High error rate"}'
EOF
```

## Validation Checklist

Before proceeding to the next module, ensure you can:

- ✓ Understand CI/CD concepts
- ✓ Create GitHub Actions workflows
- ✓ Configure GitLab CI pipelines
- ✓ Write Jenkinsfiles
- ✓ Implement automated testing
- ✓ Set up automated deployment
- ✓ Use matrix testing
- ✓ Implement caching
- ✓ Handle secrets securely
- ✓ Deploy to multiple environments
- ✓ Implement deployment strategies
- ✓ Monitor CI/CD pipelines
- ✓ Rollback deployments

## Quick Reference

```bash
# GitHub Actions
.github/workflows/ci.yml
on: [push, pull_request]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    - run: npm ci && npm test

# GitLab CI
.gitlab-ci.yml
stages: [build, test, deploy]
build:
  script: npm ci && npm run build

# Jenkins
Jenkinsfile
pipeline {
  agent any
  stages {
    stage('Build') {
      steps { sh 'npm ci' }
    }
  }
}
```

## Next Steps

Once you've completed all exercises in this module, proceed to:
- **26-monorepo-strategies**: Learn monorepo management strategies

## Resources

- GitHub Actions: https://docs.github.com/en/actions
- GitLab CI/CD: https://docs.gitlab.com/ee/ci/
- Jenkins: https://www.jenkins.io/doc/

---

**Completion Time**: 3-4 hours  
**Difficulty Level**: Advanced  
**Prerequisites**: Modules 01-24 completed
