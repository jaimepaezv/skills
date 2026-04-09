---
name: suitecrm-testing-and-validation
description: Test SuiteCRM 8 customizations and validate changes before deployment. Use when verifying customizations, running pre-deployment checks, creating test checklists, or validating system health.
---

# SuiteCRM Testing and Validation

## Purpose
Guide the testing and validation of SuiteCRM 8 customizations before deployment. Covers pre-deployment checklists, functional testing, system health validation, and verification procedures to ensure customizations work correctly and do not introduce regressions.

## Use this skill when
- Validating customizations before deployment to production
- Creating a test checklist for a release
- Verifying system health after code changes
- Testing custom fields, hooks, extensions, or API integrations
- Running pre-release validation

## Do not use this skill when
- Debugging a specific issue (use `suitecrm-debugging-and-logs`)
- Performance testing (use `suitecrm-performance-and-ops`)
- Security auditing (use `suitecrm-security-and-auth`)

## Version applicability
SuiteCRM 8.8+, 8.9+

## Inputs expected
- List of changes/customizations to validate
- Target SuiteCRM version
- Access to the test/staging instance

## Procedure

### Step 1: Pre-deployment checklist

**Code quality:**
- [ ] No core files modified (only `custom/` and `extensions/`)
- [ ] All custom entry points have `sugarEntry` validation
- [ ] All POST handlers redirect after processing
- [ ] No hardcoded credentials or secrets
- [ ] Code follows Bean/BeanFactory patterns (not raw SQL)
- [ ] Recursive save loop prevention in place (if applicable)

**Extension framework:**
- [ ] Vardef extensions in correct `custom/Extension/` paths
- [ ] Logic hook extensions in correct paths
- [ ] Quick Repair and Rebuild runs clean
- [ ] Generated SQL reviewed and executed

**Frontend extensions:**
- [ ] Extension name replaced in all config files
- [ ] `remoteEntry` path uses `../extensions/`
- [ ] Import paths use `'core'` (not `'common'`)
- [ ] Extension builds without errors
- [ ] Extension loads in browser (console message)
- [ ] `angular.json` is not tracked in VCS

**API integration:**
- [ ] OAuth2 keys have correct permissions (600/660)
- [ ] `oauth2_encryption_key` set in `config.php`
- [ ] API endpoints respond correctly with auth token
- [ ] Pagination, filtering, sorting work as expected

### Step 2: Functional testing

**Core CRUD operations:**
- [ ] Create a record in each customized module
- [ ] Edit and save a record
- [ ] Delete a record
- [ ] Verify relationships work (subpanels, relate fields)

**Custom fields:**
- [ ] Custom fields appear in correct modules
- [ ] Field types render correctly (enum, varchar, date, etc.)
- [ ] Field values save and retrieve correctly
- [ ] Studio shows custom fields (if `studio` => `visible`)

**Logic hooks / Save Handlers:**
- [ ] Hooks fire on expected events
- [ ] No recursive save loops
- [ ] Long-running operations use Job Queue

**Frontend extensions:**
- [ ] Custom components render correctly
- [ ] Field actions (clear, copy, calculate) work
- [ ] Display logic shows/hides fields correctly
- [ ] Required logic enforces validation

### Step 3: System health validation

**Database:**
- [ ] Quick Repair shows no unmet DB changes
- [ ] All tables exist and have correct schema
- [ ] No orphaned records

**Schedulers:**
- [ ] Schedulers are running (cron or `schedulers:run`)
- [ ] Jobs execute at configured intervals
- [ ] No stuck or failed jobs

**Logs:**
- [ ] No fatal errors in `logs/legacy/suitecrm.log`
- [ ] Log level set appropriately
- [ ] Log path is correct (`logs/legacy/` for 8.8.0+)

**API:**
- [ ] API v8 meta endpoints respond
- [ ] OAuth2 token generation works
- [ ] Module endpoints return correct data

### Step 4: Regression testing

- [ ] Standard modules work (Accounts, Contacts, Leads, Opportunities)
- [ ] List views load with correct data
- [ ] Record views display all fields
- [ ] Subpanels show related records
- [ ] Global search works
- [ ] Import/Export functions (if customized)
- [ ] Email functionality (if customized)
- [ ] Reports and dashboards (if customized)

### Step 5: Diagnostic Tool

Run Admin → Diagnostic Tool to compile full system state. Review:
- Custom directory structure (no unexpected files)
- Database schema (no missing tables/columns)
- PHP configuration (correct version and extensions)

## Files, paths, and artifacts

### Key validation commands
| Command | Purpose |
|---|---|
| Quick Repair & Rebuild | Sync DB, compile extensions |
| `yarn build-dev:extension <name>` | Verify frontend build |
| `php bin/console cache:clear` | Verify cache clear |
| `curl -X POST /Api/access_token` | Verify OAuth2 |
| `tail -f logs/legacy/suitecrm.log` | Monitor logs |

### Validation checklist template
```
PRE-DEPLOYMENT VALIDATION
Instance: <URL>
Version: <SuiteCRM version>
Date: <date>
Validator: <name>

[ ] Code quality checks passed
[ ] Extension framework checks passed
[ ] Frontend extension checks passed
[ ] API integration checks passed
[ ] Functional tests passed
[ ] System health checks passed
[ ] Regression tests passed
[ ] Diagnostic tool reviewed
[ ] Rollback plan documented

APPROVED / NOT APPROVED
```

## Validation
- All checklist items pass
- No errors in logs
- Quick Repair runs clean
- All customizations function as expected
- No regressions in standard functionality

## Common pitfalls
- **Skipping Quick Repair**: Many issues are caught by running Quick Repair
- **Not testing on staging**: Always test on a staging instance first
- **Ignoring frontend build errors**: Frontend extensions must build clean
- **Not testing relationships**: Subpanels and relate fields commonly break
- **Not checking logs**: Fatal errors may be hidden in logs

## Escalation / handoff
- → `suitecrm-debugging-and-logs` if validation reveals errors
- → `suitecrm-deployment-and-release` for deployment after validation
- → `suitecrm-repair-rebuild-admin` for repair-based fixes
- → `suitecrm-security-and-auth` for security validation

## Examples
- "Validate my custom Accounts fields before deploy" → Run full checklist
- "Quick pre-release check" → Steps 1-3 of checklist
- "How do I know my extension is safe to deploy?" → All checklist items pass
