# Github-flow

## Overview
GitHub Flow is a lightweight, branch-based workflow designed for continuous deployment. Unlike Git Flow, it eliminates release branches and maintains a single active development branch (`main`) that is always production-ready and directly deployed.

**Best suited for**: Continuous deployment environments, smaller teams
## Core Principles

- **Main branch is always deployable** - Every merge to `main` goes directly to production
- **Feature branches for everything** - All work happens in feature branches
- **Pull Requests drive collaboration** - Code review and discussion before merging
- **Deploy immediately after merge** - Fast feedback and shorter production cycles
- **Test before merge** - Robust CI/CD is critical since merges go to production

## Branching Strategy

### Main Branch (`main`)
- **Purpose**: Production-ready code, directly deployed
- **Protection**: Highly protected, requires PR reviews and passing CI/CD
- **Deployment**: Auto-deployed to production on every merge
- **Rules**: 
  - No direct commits allowed
  - All changes via Pull Requests only
  - Must pass all automated tests
  - Requires code review approval

### Feature Branches (`feature/*`)
- **Purpose**: All new work (features, bugs, hotfixes, docs)
- **Naming Convention**: `feature/descriptive-name` or `feature/TICKET-123-description`
- **Lifespan**: Short-lived (ideally 1-3 days)
- **Created from**: `main`
- **Merged into**: `main`
- **Rule**: Delete immediately after merge