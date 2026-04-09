---
name: suitecrm-debugging-and-logs
description: Debug SuiteCRM 8 issues using logs, diagnostic tools, and troubleshooting flow. Use when investigating errors, analyzing log files, troubleshooting failures, or running system diagnostics.
---

# SuiteCRM Debugging and Logs

## Purpose
Guide debugging of SuiteCRM 8 issues using log files, the Diagnostic Tool, Admin panel repair options, and systematic troubleshooting flow. Covers log configuration, log locations, common failure patterns, and diagnostic procedures.

## Use this skill when
- Investigating a SuiteCRM error or unexpected behavior
- Analyzing log files for failure patterns
- Running the Diagnostic Tool for system information
- Troubleshooting database or extension issues
- Identifying the root cause of a blank page or crash

## Do not use this skill when
- Planning performance optimization (use `suitecrm-performance-and-ops`)
- Executing an upgrade (use `suitecrm-upgrade-planning`)
- Implementing a fix (use the specific skill for the mechanism)

## Version applicability
SuiteCRM 8.8+, 8.9+

**Note**: Log path changed in 8.8.0 from `<root>/public/legacy` to `<root>/logs/legacy`

## Inputs expected
- Description of the issue or error
- SuiteCRM version
- Recent changes (code, config, upgrade)
- Access to Admin panel

## Procedure

### Step 1: Configure logging

In Admin → System Settings → Advanced & Logger:
- **Log file name**: Configure the log file name
- **Log file extension**: Usually `.log`
- **Log level**: Set appropriately:
  - `fatal` — Only fatal errors
  - `error` — Errors and fatals
  - `warn` — Warnings, errors, fatals
  - `info` — Informational + above
  - `debug` — All details (verbose; use only for debugging)
- **Log directory**: `<root>/logs/legacy/` (8.8.0+)

### Step 2: Locate and read logs

**Log path (8.8.0+)**: `<root>/logs/legacy/`
**Legacy path (pre-8.8)**: `<root>/public/legacy/`

Common log files:
- `suitecrm.log` — Main application log
- `upgradeWizard.log` — Upgrade process log

Read the most recent entries:
```bash
tail -f logs/legacy/suitecrm.log
```

### Step 3: Use the Diagnostic Tool

Navigate to Admin → Diagnostic Tool. The tool compiles a downloadable ZIP containing:
- `config.php` (sanitized)
- Custom directory structure
- `phpinfo()`
- MySQL schema and table dumps
- General system information

Use this for:
- Troubleshooting complex issues
- Sharing with SuiteCRM support
- Auditing the current system state

### Step 4: Systematic troubleshooting flow

1. **Reproduce the issue** — Confirm it happens consistently
2. **Check logs** — Look for errors at `warn` level or above
3. **Run Quick Repair and Rebuild** — Fixes many common issues
4. **Check recent changes** — What changed before the issue started?
5. **Clear cache** — `php bin/console cache:clear`
6. **Check permissions** — File and directory ownership/permissions
7. **Verify database** — Run Quick Repair to check for unmet DB changes
8. **Check extensions** — Disable custom extensions to isolate the issue
9. **Use Diagnostic Tool** — If the issue persists, compile full diagnostics

### Step 5: Common failure patterns

| Symptom | Likely cause | Check |
|---|---|---|
| Blank page / WSOD | PHP fatal error | Log at `fatal` or `error` level |
| Extension not loading | Not rebuilt | Quick Repair and Rebuild |
| Field not appearing | Vardef issue | Check `custom/Extension/` path, rebuild |
| API returns 500 | OAuth2 config issue | Check key permissions, `oauth2_encryption_key` |
| Scheduler not running | Cron misconfiguration | Check crontab or `schedulers:run` command |
| Frontend build fails | Node/Yarn version | Check versions against compatibility matrix |
| Frontend extension not loading | Wrong remoteEntry path | Check `../extensions/` in config/extension.php |
| Smarty template crash | `{php}` tag in Smarty 4 | Remove `{php}` tags, use modern handlers (8.8.1+) |

### Step 6: Debug mode

Enable Developer Mode in Admin → System Settings → Advanced:
- Disables file caching
- Shows more detailed error messages
- Useful for development but impacts performance

## Files, paths, and artifacts

### Key paths
| Path | Purpose |
|---|---|
| `logs/legacy/suitecrm.log` | Main application log (8.8.0+) |
| `public/legacy/` | Legacy log path (pre-8.8) |
| Admin → Diagnostic Tool | System diagnostic compilation |
| Admin → Quick Repair and Rebuild | Common fix for many issues |

### Log levels
| Level | When to use |
|---|---|
| `fatal` | Production; only critical errors |
| `error` | Production; errors and fatals |
| `warn` | Development; warnings and above |
| `info` | Development; general activity |
| `debug` | Debugging specific issues; very verbose |

## Validation
- Logs are being written to the correct path
- Log level is set appropriately for the environment
- The error or issue is reproducible
- The root cause is identified in the logs or diagnostics
- The fix resolves the issue without introducing regressions

## Common pitfalls
- **Looking in the wrong log path**: 8.8.0+ uses `logs/legacy/`, not `public/legacy/`
- **Debug mode in production**: Impacts performance; disable after debugging
- **Not checking recent changes**: Most issues are caused by recent modifications
- **Ignoring Quick Repair**: Many issues are resolved by running Quick Repair
- **Assuming the log tells you everything**: Some issues (frontend, JS) require browser console

## Escalation / handoff
- → `suitecrm-repair-rebuild-admin` for repair-based fixes
- → `suitecrm-testing-and-validation` for validating a fix
- → `suitecrm-performance-and-ops` for performance-related debugging
- → `suitecrm-upgrade-planning` if the issue is upgrade-related

## Examples
- "I get a blank page after my changes" → Check suitecrm.log at error level, run Quick Repair
- "My extension doesn't load after upgrade" → Check remoteEntry path, rebuild extension
- "API returns 500 error" → Check OAuth2 key permissions and config
- "What's in the Diagnostic Tool ZIP?" → config.php, custom dir, phpinfo, DB schema
