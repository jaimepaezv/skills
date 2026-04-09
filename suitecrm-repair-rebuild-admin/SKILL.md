---
name: suitecrm-repair-rebuild-admin
description: Use Quick Repair and Rebuild, admin tools, and maintenance procedures in SuiteCRM 8. Use when fixing database schema issues, rebuilding extensions, managing schedulers, or accessing the administration panel.
---

# SuiteCRM Repair, Rebuild, and Admin

## Purpose
Guide the use of SuiteCRM's Quick Repair and Rebuild tools, admin panel functions, and system maintenance procedures. Covers database synchronization, extension compilation, scheduler management, diagnostics, and security repairs.

## Use this skill when
- Running Quick Repair and Rebuild after code changes
- Fixing database schema mismatches
- Rebuilding relationships, schedulers, or dashlets
- Configuring system settings (locale, currencies, themes)
- Managing schedulers (cron or Symfony command)
- Running the Diagnostic Tool for troubleshooting
- Repairing roles, XSS vulnerabilities, or inbound email accounts

## Do not use this skill when
- Debugging specific code errors (use `suitecrm-debugging-and-logs`)
- Planning an upgrade (use `suitecrm-upgrade-planning`)
- Configuring developer environment (use `suitecrm-dev-environment`)

## Version applicability
SuiteCRM 8.8+, 8.9+

**Note**: Scheduler execution changed in 8.9 — legacy cron replaced by `php bin/console schedulers:run`

## Inputs expected
- The type of repair needed (database, extensions, schedulers, etc.)
- Admin access to the SuiteCRM instance

## Procedure

### Step 1: Quick Repair and Rebuild

The primary command for fixing:
- Database schema
- Extensions (vardefs, hooks, language, etc.)
- Vardefs compilation
- Dashlets

**When to run:**
- After every module installation
- After every code change (when Developer Mode is off)
- After vardef changes
- After extension changes
- After upgrading SuiteCRM

**Steps:**
1. Navigate to Admin → Quick Repair and Rebuild
2. Wait for the scan to complete
3. Review the generated SQL at the bottom of the page
4. Click "Execute" to run the SQL (if changes are listed)
5. Verify no errors remain

### Step 2: Database and File Rebuilds

| Rebuild | Purpose |
|---|---|
| **Expand Column Width** | MSSQL only; expands column widths |
| **Rebuild .htaccess** | Restricts direct file access |
| **Rebuild Config File** | Updates `config.php` |
| **Rebuild Relationships** | Drops cache and rebuilds relationship metadata |
| **Rebuild Schedulers** | Rebuilds scheduler definitions |
| **Rebuild SuiteCRM Dashlets** | Rebuilds dashlet registry |

### Step 3: JavaScript Rebuilds

| Rebuild | Purpose |
|---|---|
| **Rebuild JS Languages** | Syncs JS language files |
| **Rebuild JS Groupings** | Regroups JS files |
| **Compress JS** | Minifies JS files |
| **Repair/Rebuild Compressed** | Repairs compressed JS without overwriting originals |

### Step 4: Data and Security Repairs

| Repair | Purpose |
|---|---|
| **Repair Non-Lowercase Fields** | Fixes field name casing issues |
| **Repair Roles** | Updates access control roles after module changes |
| **Repair Inbound Email Accounts** | Fixes inbound email configuration |
| **Repair Activities** | Fixes activity end dates |
| **Remove XSS vulnerabilities** | Sanitizes database entries |
| **Enable/Disable Seed Users** | Manages seed user accounts |
| **Remove missed upload files** | Cleans orphaned upload files |

### Step 5: Scheduler Management

**8.8.x** — Configure OS-level cron to run `cron.php` every minute:
```bash
* * * * * cd /path/to/suitecrm && php -f cron.php > /dev/null 2>&1
```

**8.9+** — Legacy cron entrypoint replaced by Symfony command:
```bash
php bin/console schedulers:run
```

Configure the OS scheduler (Linux crontab or Windows Task Scheduler) to call this command at the desired interval.

**Manage individual jobs** in Admin → Scheduler.

### Step 6: System Configuration

| Setting | Purpose |
|---|---|
| **User Interface** | Listview pagination, system name, login logo, inline editing |
| **Proxy & Google Auth** | Proxy server config, Google Calendar Sync JSON credentials |
| **Advanced & Logger** | Developer Mode (disables file caching), log file parameters |
| **Locale** | Date/time formats, default currency, export defaults |
| **Currencies** | ISO 4217 currencies with conversion rates |
| **Themes** | Default/available themes, SuiteP color schemes |

### Step 7: Diagnostic Tool

Compiles a downloadable ZIP containing:
- `config.php` (sanitized)
- Custom directory listing
- `phpinfo()`
- MySQL schema/table dumps
- General system information

Use for troubleshooting or support requests.

## Files, paths, and artifacts

### Key paths
| Path | Purpose |
|---|---|
| Admin → Quick Repair and Rebuild | Primary repair tool |
| Admin → Scheduler | Job management |
| `logs/legacy/` | Log files (8.8.0+) |
| `bin/console schedulers:run` | Scheduler command (8.9+) |
| `cron.php` | Legacy scheduler entrypoint (8.8.x only) |

### Key commands
| Command | Purpose |
|---|---|
| Quick Repair & Rebuild | Sync DB, compile extensions |
| `php bin/console schedulers:run` | Run schedulers (8.9+) |
| `php -f cron.php` | Legacy scheduler (8.8.x) |
| `php bin/console cache:clear` | Clear Symfony cache |

## Validation
- Quick Repair shows no unmet DB changes (or SQL has been executed)
- Extensions compile without errors
- Schedulers are running at the configured interval
- Diagnostic tool generates a valid ZIP
- Security repairs complete without data loss

## Common pitfalls
- **Not executing generated SQL**: Quick Repair shows SQL but doesn't auto-execute; you must click "Execute"
- **Using cron in 8.9**: Must use `php bin/console schedulers:run` instead
- **Not running repair after changes**: Always run Quick Repair after code/module changes
- **Ignoring XSS repair**: Run periodically to sanitize the database
- **Not repairing roles after module changes**: Access controls may be stale

## Escalation / handoff
- → `suitecrm-debugging-and-logs` for troubleshooting repair failures
- → `suitecrm-upgrade-planning` for post-upgrade repairs
- → `suitecrm-dev-environment` for Developer Mode configuration

## Examples
- "I added a custom field but it doesn't appear" → Run Quick Repair and Rebuild
- "My extension changes aren't showing" → Run Quick Repair to compile extensions
- "Schedulers aren't running in 8.9" → Set up `php bin/console schedulers:run` in OS cron
- "Generate diagnostics for support" → Run Diagnostic Tool in Admin panel
