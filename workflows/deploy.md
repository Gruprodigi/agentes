---
description: Deploy application to production
---

# Deployment Workflow

Standard deployment workflow with DevOps agent assistance.

## Pre-deployment

1. **Check branch** - Ensure on main/master
   ```bash
   git branch --show-current
   ```

2. **Pull latest** - Get latest changes
   ```bash
   git pull origin main
   ```

3. **Run tests** - Validate before deploy
   ```bash
   npm test
   ```

## Deployment

// turbo
4. **Build production** - Create optimized build
   ```bash
   npm run build
   ```

5. **Invoke DevOps Agent** - Get deployment guidance
   - Use `@aios-devops` for deployment strategy
   - Review infrastructure requirements
   - Validate deployment configuration

6. **Deploy** - Execute deployment
   - Follow agent recommendations
   - Monitor deployment logs
   - Verify health checks

## Post-deployment

7. **Smoke tests** - Verify critical paths
8. **Monitor** - Watch metrics and logs
9. **Rollback plan** - Document rollback procedure if needed
