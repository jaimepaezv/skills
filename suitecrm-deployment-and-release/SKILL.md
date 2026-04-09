---
name: suitecrm-deployment-and-release
description: Package, deploy, and release SuiteCRM customizations with rollback planning. Use when deploying to production, creating release checklists, planning rollbacks, or managing CI/CD for SuiteCRM.
---

# SuiteCRM Deployment and Release

## Purpose
Guide the packaging, deployment, and release of SuiteCRM 8 customizations to production environments. Covers release planning, deployment procedures, rollback strategies, and CI/CD considerations for SuiteCRM.

## Use this skill when
- Deploying customizations from staging to production
- Creating a release plan for SuiteCRM changes
- Planning rollback procedures for a deployment
- Setting up CI/CD for SuiteCRM
- Creating installable packages for distribution

## Do not use this skill when
- Creating the installable package itself (use `suitecrm-module-installer-packaging`)
- Planning a SuiteCRM version upgrade (use `suitecrm-upgrade-planning`)
- Validating changes before deployment (use `suitecrm-testing-and-validation`)

## Version applicability
SuiteCRM 8.8+, 8.9+

## Inputs expected
- List of changes to deploy
- Target environment (staging, production)
- Rollback requirements
- Deployment method (manual, Module Loader, CI/CD)

## Procedure

### Step 1: Pre-release preparation

1. **Complete validation** on staging instance (see `suitecrm-testing-and-validation`)
2. **Create full backups**:
   - File system backup
   - Database backup
   - Note OAuth2 key locations if using API v8
3. **Document all changes** being deployed
4. **Schedule a maintenance window** if needed
5. **Prepare rollback plan**

### Step 2: Choose deployment method

| Method | Use when |
|---|---|
| **File sync** (rsync, Git) | Deploying custom/ and extensions/ directly |
| **Module Loader** | Distributing installable packages |
| **Hybrid** | Custom files + installable packages |

**File sync deployment:**
```bash
# Sync custom directory
rsync -avz staging:/path/to/suitecrm/custom/ production:/path/to/suitecrm/custom/

# Sync extensions directory
rsync -avz staging:/path/to/suitecrm/extensions/ production:/path/to/suitecrm/extensions/
```

**Module Loader deployment:**
1. Build the ZIP package (see `suitecrm-module-installer-packaging`)
2. Upload to production via Admin → Module Loader
3. Install the package
4. Monitor the installation log

### Step 3: Post-deployment steps

1. **Set correct file ownership and permissions**:
   ```bash
   chown -R www-data:www-data /path/to/suitecrm
   find /path/to/suitecrm -type f -exec chmod 644 {} \;
   find /path/to/suitecrm -type d -exec chmod 755 {} \;
   ```
2. **Run Quick Repair and Rebuild**
3. **Clear Symfony cache**:
   ```bash
   php bin/console cache:clear
   ```
4. **Rebuild frontend extensions** (if changed):
   ```bash
   yarn merge-angular-json
   yarn build
   yarn build-dev:extension <each-extension>
   ```
5. **Verify OAuth2** (if API v8 is used)
6. **Run schedulers** (8.9+):
   ```bash
   php bin/console schedulers:run
   ```

### Step 4: Post-deployment validation

1. Run the validation checklist from `suitecrm-testing-and-validation`
2. Verify all customizations are functional
3. Check logs for errors
4. Monitor system for 24-48 hours

### Step 5: Rollback procedure

If deployment fails:
1. **Stop immediately** — do not continue with remaining changes
2. **Restore from backup**:
   - Restore file system backup
   - Restore database backup
3. **Run Quick Repair and Rebuild**
4. **Clear cache**: `php bin/console cache:clear`
5. **Verify system health**
6. **Document the failure** and root cause
7. **Plan a remediated deployment**

### Step 6: CI/CD considerations

- **Version control**: All `custom/` and `extensions/` changes in Git
- **Build step**: Frontend extensions built on CI server (not production)
- **Artifact**: Deploy compiled frontend assets + custom/ files
- **Database changes**: Handle via Quick Repair SQL scripts or migration scripts
- **Testing**: Run automated tests on staging before production deploy
- **Approval gate**: Require manual approval for production deploy

## Files, paths, and artifacts

### Key deployment files
| Path | Purpose |
|---|---|
| `custom/` | All backend customizations |
| `extensions/` | Frontend extensions |
| `config.php` | System configuration (may differ between environments) |
| `Api/V8/OAuth2/` | OAuth2 keys (environment-specific) |

### Deployment checklist
```
RELEASE CHECKLIST
Release: <version/name>
Date: <date>
Deployer: <name>

PRE-DEPLOY:
[ ] Staging validation complete
[ ] File system backup created
[ ] Database backup created
[ ] Rollback plan documented
[ ] Maintenance window scheduled

DEPLOYMENT:
[ ] Files synced to production
[ ] File ownership set (www-data)
[ ] Permissions set (644/755)
[ ] Quick Repair and Rebuild run
[ ] Cache cleared
[ ] Frontend extensions rebuilt
[ ] Schedulers running

POST-DEPLOY:
[ ] Functional tests passed
[ ] Logs checked (no errors)
[ ] API endpoints responding
[ ] Standard modules working
[ ] Customizations working

ROLLBACK (if needed):
[ ] Deployment stopped
[ ] File backup restored
[ ] DB backup restored
[ ] Quick Repair run
[ ] Cache cleared
[ ] System health verified
```

## Validation
- All deployment steps completed
- Post-deployment validation passes
- No errors in logs
- Rollback plan is tested and documented

## Common pitfalls
- **Deploying without backups**: Always backup before deployment
- **Not running Quick Repair**: Required after any code change
- **Not rebuilding frontend extensions**: Frontend changes need rebuild
- **Skipping rollback plan**: Must have a tested rollback procedure
- **Deploying core files**: Core files should never be customized
- **Not syncing config.php**: Environment-specific settings may differ
- **Ignoring file permissions**: Wrong permissions cause runtime errors

## Escalation / handoff
- → `suitecrm-testing-and-validation` for pre-deployment validation
- → `suitecrm-module-installer-packaging` for creating installable packages
- → `suitecrm-upgrade-planning` for version upgrade deployments
- → `suitecrm-repair-rebuild-admin` for post-deployment repairs

## Examples
- "Deploy my custom Accounts changes to production" → Backup, sync custom/, Quick Repair, validate
- "What's the rollback plan?" → Restore backups, Quick Repair, clear cache
- "Can I use CI/CD for SuiteCRM?" → Yes; build frontend on CI, sync files, run Quick Repair
