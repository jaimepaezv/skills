---
name: suitecrm-upgrade-planning
description: Plan and execute SuiteCRM 8 upgrades safely. Use when upgrading between 8.x versions, identifying breaking changes, preparing for upgrade, or handling post-upgrade issues.
---

# SuiteCRM Upgrade Planning

## Purpose
Guide the planning and execution of SuiteCRM 8 upgrades (8.8.x → 8.9.x, or patch-level upgrades) with emphasis on identifying breaking changes, preparing backups, and validating the upgraded instance.

## Use this skill when
- Upgrading from 8.8.x to 8.9.x
- Applying a patch-level upgrade (e.g., 8.9.1 → 8.9.3)
- Assessing upgrade impact on customizations
- Planning rollback strategy

## Do not use this skill when
- Migrating from SuiteCRM 7 to 8 (different process)
- Deploying customizations (use `suitecrm-deployment-and-release`)
- Setting up a dev environment (use `suitecrm-dev-environment`)

## Version applicability
SuiteCRM 8.8+, 8.9+

## Inputs expected
- Current SuiteCRM version
- Target SuiteCRM version
- List of customizations (frontend extensions, backend extensions, logic hooks)
- Database and file backup status

## Procedure

### Step 1: Pre-upgrade preparation

1. **Check compatibility**: Verify target version requirements against `suitecrm-version-compatibility`
2. **Back up everything**:
   - Full file system backup
   - Full database backup
   - Note OAuth2 key files location if using API v8
3. **Inventory customizations**:
   - Frontend extensions in `extensions/`
   - Backend customizations in `custom/`
   - Any core file modifications (should be none; if present, flag for review)
4. **Test on a staging instance first** — never upgrade production directly

### Step 2: Review breaking changes

**For 8.8.0 upgrades:**
- `angular.json` will be auto-generated; remove from VCS
- Update frontend import paths: `'common'` → `'core'`
- Migrate frontend extensions (see `suitecrm-frontend-migration-88x`)
- Log path changes: `public/legacy` → `logs/legacy`
- 2FA reset required if upgrading from 8.8-beta
- `{php}` tags in Smarty templates will crash (8.8.1+)

**For 8.9.x upgrades:**
- Scheduler: legacy cron replaced by `php bin/console schedulers:run`
- Email Marketing: `inactive` → `draft`, `type` → `Legacy`
- No automatic migration for `uploads/` to media storage
- IE 11 support dropped
- MariaDB 10.5 and MySQL 5.7 support dropped

### Step 3: Execute the upgrade

1. Download the upgrade package
2. Run the Upgrade Wizard from Admin panel
3. Review warnings about non-core files slated for deletion
4. Allow core language files to be re-added automatically
5. Monitor the upgrade log for errors

### Step 4: Post-upgrade validation

1. **Run Quick Repair and Rebuild**
2. **Verify database**: Check the generated SQL on the repair page; execute if needed
3. **Rebuild schedulers**: `php bin/console schedulers:run` (8.9+) or legacy cron setup (8.8)
4. **Rebuild frontend extensions**:
   ```bash
   yarn merge-angular-json
   yarn build
   yarn build-dev:extension <each-extension>
   ```
5. **Verify OAuth2**: Test API v8 access if used
6. **Test critical workflows**: Create/edit/delete records, run reports, check dashlets
7. **Check logs**: Review `logs/legacy/` for errors

### Step 5: Handle customization compatibility

- **Frontend extensions**: May need rebuild with new core; update import paths if needed
- **Backend customizations**: Should work if using `custom/` and extension framework
- **Logic hooks**: Verify still functional; consider migrating to Save Handlers
- **Custom schedulers**: Update to use `php bin/console schedulers:run` (8.9+)

## Files, paths, and artifacts

### Key files
| Path | Purpose |
|---|---|
| `logs/legacy/` | Upgrade and application logs (8.8.0+) |
| `config.php` | System configuration |
| `extensions/*/config/extension.php` | Frontend extension configs |
| `custom/` | All customizations (should survive upgrade) |

### Key commands
| Command | Purpose |
|---|---|
| Quick Repair & Rebuild | Post-upgrade DB sync and extension compilation |
| `php bin/console schedulers:run` | Run schedulers (8.9+) |
| `yarn merge-angular-json` | Regenerate angular.json |
| `yarn build` | Rebuild frontend core |
| Upgrade Wizard | Execute the upgrade (Admin panel) |

## Validation
- Upgrade Wizard completes without errors
- Quick Repair & Rebuild shows no unmet DB changes
- All frontend extensions build successfully
- API v8 endpoints respond correctly (if used)
- Critical user workflows function as expected
- No errors in logs

## Common pitfalls
- **Not backing up before upgrade**: Always backup files and database
- **Upgrading production directly**: Always test on staging first
- **Ignoring Upgrade Wizard warnings**: Review non-core file deletion warnings
- **Not rebuilding extensions**: Frontend extensions must be rebuilt after core upgrade
- **Using legacy cron in 8.9**: Must switch to `php bin/console schedulers:run`
- **Assuming core edits survived**: Core edits are overwritten; use `custom/` always

## Escalation / handoff
- → `suitecrm-version-compatibility` for version-specific breaking changes
- → `suitecrm-frontend-migration-88x` for frontend extension migration
- → `suitecrm-repair-rebuild-admin` for post-upgrade repair issues
- → `suitecrm-debugging-and-logs` for troubleshooting post-upgrade errors

## Examples
- "Upgrade from 8.8.0 to 8.9.3" → Follow all steps; pay attention to scheduler and media storage changes
- "What breaks when upgrading to 8.8.0?" → angular.json, common library path, log path, 2FA encoding
- "Do my customizations survive the upgrade?" → If in `custom/` or `extensions/`, yes. Core edits do not.
