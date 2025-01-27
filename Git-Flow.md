# Git Flow: Comprehensive Guide

## Table of Contents
1. [Overview](#overview)
2. [Branch Structure](#branch-structure)
3. [Naming Conventions](#naming-conventions)
4. [Detailed Workflows](#detailed-workflows)
5. [Pull Requests](#pull-requests)
6. [Advanced Operations](#advanced-operations)
7. [Best Practices](#best-practices)
8. [Tools and Integration](#tools-and-integration)

## Overview

Git Flow is a branching model for Git, created by Vincent Driessen. It provides a robust framework for managing larger projects by defining a strict branching model around project releases. This model is particularly well-suited for projects that have a scheduled release cycle.

## Branch Structure

### Main Branches
- `main` - Contains production-ready code
- `staging` - Pre-production testing environment
- `develop` - Active development integration branch

### Release Branch Strategy Options

#### Simple Flow (Continuous Deployment)
- Direct promotion: `develop` → `staging` → `main`
- Version management through tags on `main`
- Best for:
  - Frequent deployments
  - Automated testing
  - Small to medium projects
  - Continuous delivery pipelines

#### Extended Flow (Coordinated Releases)
- Using release branches: `develop` → `release/x.x.x` → `staging` → `main`
- Best for:
  - Complex release coordination
  - Multiple release versions
  - Scheduled releases
  - Enterprise applications
  - Concurrent version maintenance

### Supporting Branches
1. **Feature Branches**
   - Purpose: New feature development
   - Branch from: `develop`
   - Merge to: `develop`
   - Naming: `feature/<parent-branch>-AB<number>-description`

2. **Bugfix Branches**
   - Purpose: Fix non-critical bugs
   - Branch from: `develop`
   - Merge to: `develop`
   - Naming: `bugfix/<parent-branch>-AB<number>-description`

3. **Hotfix Branches**
   - Purpose: Critical production fixes
   - Branch from: `main`
   - Merge to: `main` and `develop`
   - Naming: `hotfix/<parent-branch>-AB<number>-description`

4. **Release Branches**
   - Purpose: Release preparation
   - Branch from: `develop`
   - Merge to: `main` and `develop`
   - Naming: `release/v1.2.3`

## Detailed Workflows

### Feature Development

1. **Create Feature Branch**:
```bash
git checkout develop
git pull origin develop
git checkout -b feature/develop-AB123-user-auth
```

2. **Work on Feature**:
```bash
# Make changes
git add .
git commit -m "feat(auth): implement user authentication"
```

3. **Push and Create PR**:
```bash
git push origin feature/develop-AB123-user-auth
# Create PR through Git platform UI
```

### Release Process

1. **Create Release Branch**:
```bash
git checkout develop
git pull origin develop
git checkout -b release/v1.2.3
```

2. **Stabilize and Test**:
```bash
# Perform testing and fixes
git add .
git commit -m "chore(release): prepare v1.2.3"
```

3. **Finalize Release**:
```bash
git checkout main
git merge release/v1.2.3
git tag -a v1.2.3 -m "Release v1.2.3"
git push origin main --tags

git checkout develop
git merge release/v1.2.3
git push origin develop
```

### Hotfix Process

1. **Create Hotfix**:
```bash
git checkout main
git checkout -b hotfix/main-AB456-security-fix
```

2. **Fix and Test**:
```bash
# Fix the issue
git add .
git commit -m "fix(security): patch vulnerability"
```

3. **Merge and Propagate**:
```bash
# Merge to main
git checkout main
git merge hotfix/main-AB456-security-fix
git tag -a v1.2.4 -m "Hotfix v1.2.4"
git push origin main --tags

# Propagate to other branches
git checkout develop
git merge main
git push origin develop
```

## Pull Requests

### When to Create a Pull Request
1. **Feature Completion**
   - All development work is complete
   - Tests are written and passing
   - Documentation is updated
   - Code meets established standards

2. **Required Scenarios**
   - Merging feature branches into `develop`
   - Promoting `develop` to `staging`
   - Merging release branches into `main`
   - Hotfix merges to `main` or `develop`

### Pull Request Configuration

#### Branch Protection Settings
```yaml
protection_rules:
  required_reviewers: true
  minimum_reviewers: 2
  dismiss_stale_reviews: true
  require_code_owner_reviews: true
  require_up_to_date_branch: true
  status_checks_required: true
```

#### Reviewer Settings
1. **Required Reviewers**
   - Minimum of 2 reviewers for `main` and `staging`
   - At least 1 reviewer for `develop`
   - Code owners automatically assigned
   - Team leads for architectural changes

2. **Review Delegation**
   - Primary: Team members familiar with the codebase
   - Secondary: Subject matter experts
   - Optional: Cross-team reviewers for shared components

### Merging Strategies

1. **Squash and Merge**
   - **Best for**: Feature branches
   - **Benefits**: Clean history, easier rollback
   - **Configuration**:
     ```yaml
     branch_policy:
       squash_merge: true
       commit_message: "feat(scope): AB#123 description"
     ```

2. **Merge Commit**
   - **Best for**: Release branches, hotfixes
   - **Benefits**: Preserves complete history
   - **Configuration**:
     ```yaml
     branch_policy:
       merge_commit: true
       require_linear_history: false
     ```

3. **Rebase and Merge**
   - **Best for**: Small features, bugfixes
   - **Benefits**: Linear history
   - **Configuration**:
     ```yaml
     branch_policy:
       rebase_merge: true
       require_linear_history: true
     ```

### PR Template
```markdown
## Changes
- Work Item: AB#123
- Type: [Feature/Bugfix/Hotfix]

### Implementation
- [ ] Feature implemented
- [ ] Tests added
- [ ] Documentation updated

### Validation
- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] Manual testing completed
```

### Review Process

1. **Pre-submission Checklist**
   - Branch up to date with target
   - All tests passing
   - Linting rules satisfied
   - Self-review completed

2. **Review Stages**
   ```mermaid
   graph TD
     A[PR Created] --> B[Automated Checks]
     B --> C[Initial Review]
     C --> D[Address Feedback]
     D --> E[Final Approval]
     E --> F[Merge]
   ```

3. **Review Guidelines**
   - Code quality and standards
   - Test coverage
   - Performance implications
   - Security considerations
   - Documentation accuracy

4. **Response Requirements**
   - Address all comments
   - Update code as needed
   - Request re-review after changes
   - Notify reviewers of updates

5. **Merge Approval Process**
   - All required reviews completed
   - CI/CD pipelines passing
   - No merge conflicts
   - Branch protection rules satisfied

### Post-Merge Actions
1. Delete feature branch
2. Update related work items
3. Deploy to appropriate environment
4. Monitor for any issues
5. Update documentation if needed

## Advanced Operations

### Cherry-Picking

#### What is Cherry-Picking?
Cherry-picking allows you to select specific commits from one branch and apply them to another branch.

#### Common Use Cases
1. Selective Changes
2. Bug Fixes
3. Feature Porting
4. Hotfixes

#### Basic Commands
```bash
# View commits
git log --oneline

# Cherry pick specific commit
git cherry-pick <commit-hash>

# Cherry pick multiple commits
git cherry-pick <hash1>..<hash2>

# Handle conflicts
git cherry-pick --continue
git cherry-pick --abort
```

## Best Practices

### Branch Protection Rules
```yaml
branches:
  main:
    protection:
      required_reviews: 2
      required_status_checks: true
      enforce_admins: true
  staging:
    protection:
      required_reviews: 1
      required_status_checks: true
  develop:
    protection:
      required_reviews: 1
```

### Code Quality Guidelines
1. Keep commits atomic
2. Write meaningful commit messages
3. Regular rebasing against parent branch
4. Clean before committing
5. Test before pushing

### Team Workflow
1. Daily pulls from parent branches
2. Regular code reviews
3. Automated CI/CD
4. Documentation updates
5. Version tagging

### Security Practices
1. Signed commits
2. Protected branches
3. Regular security scans
4. Access control
5. Secret management

## Tools and Integration

### Azure DevOps Pipeline Example
```yaml
trigger:
  branches:
    include:
      - develop
      - staging
      - main

pool:
  vmImage: 'windows-latest'

stages:
- stage: Build
  jobs:
  - job: Build
    steps:
    - task: NodeTool@0
    - script: |
        npm ci
        npm run build
        npm run test

- stage: Deploy
  condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
  jobs:
  - deployment: Deploy
    environment: 'production'
```

### Git Hooks
```bash
#!/bin/sh
# pre-commit hook
npm run lint
npm run test
