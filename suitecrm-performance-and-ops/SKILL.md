---
name: suitecrm-performance-and-ops
description: Optimize SuiteCRM 8 performance, handle job queue offloading, and manage operational concerns. Use when addressing slow performance, long-running operations, caching issues, scheduler management, or operational best practices.
---

# SuiteCRM Performance and Operations

## Purpose
Guide performance optimization, job queue management, and operational best practices for SuiteCRM 8.x. Covers offloading long-running operations, minimizing database queries, caching considerations, scheduler management, and operational monitoring.

## Use this skill when
- A customization is causing slow page loads or save times
- Offloading long-running logic from synchronous request cycles
- Configuring or troubleshooting schedulers
- Optimizing custom code for performance
- Setting up operational monitoring
- Reviewing custom code for performance anti-patterns

## Do not use this skill when
- Debugging a specific error (use `suitecrm-debugging-and-logs`)
- Fixing database schema issues (use `suitecrm-repair-rebuild-admin`)
- Planning a version upgrade (use `suitecrm-upgrade-planning`)

## Version applicability
SuiteCRM 8.8+, 8.9+

**Performance improvements in 8.8.0**: Zone.js disabled, non-critical backend calls delayed

## Inputs expected
- Description of the performance issue
- Affected module(s) or operation
- Current SuiteCRM version
- Any recent changes that may have triggered the issue

## Procedure

### Step 1: Offload long-running operations to Job Queue

**Critical**: Logic hooks and Save Handlers run synchronously, blocking the UI. For long-running operations, use the Job Queue:

```php
<?php
// Instead of this (blocks UI):
public function afterSave($bean, $event, $arguments) {
    $this->sendBulkEmailes($bean);  // Slow operation
}

// Do this:
public function afterSave($bean, $event, $arguments) {
    $job = new SchedulersJob();
    $job->name = 'Send bulk emails for ' . $bean->id;
    $job->target = "class@EmailSender::send@{$bean->id}";
    $job->requeue = true;
    $job->save();
}
```

### Step 2: Use Bean/BeanFactory over raw SQL

**Prefer native methods:**
```php
// Good — uses Bean API, triggers hooks, adapts to field changes
$account = BeanFactory::getBean('Accounts', $accountId);
$account->name = 'New Name';
$account->save();

// Avoid — hardcoded SQL, bypasses hooks, brittle
$db->query("UPDATE accounts SET name = 'New Name' WHERE id = '$accountId'");
```

**When raw SQL is unavoidable:**
- Use parameterized queries
- Check DB type dynamically: `$sugar_config['dbconfig']['db_type']`
- Minimize hardcoded dependencies

### Step 3: Minimize relationship traversals

**Slow — traverses relationships in a loop:**
```php
foreach ($accounts as $account) {
    $account->load_relationship('contacts');
    $contacts = $account->contacts->getBeans();  // N+1 query problem
}
```

**Better — use a single query:**
```php
$query = "SELECT c.* FROM contacts c
          INNER JOIN accounts_contacts ac ON c.id = ac.contact_id
          WHERE ac.account_id IN ($accountIds)
          AND ac.deleted = 0";
```

But minimize raw SQL when possible.

### Step 4: Use appropriate log levels

- **Production**: `error` or `warn`
- **Development**: `debug` or `info`
- **Never** leave `debug` level in production — floods logs and impacts performance

### Step 5: Caching considerations

- **Developer Mode** disables file caching — enable only for development
- Quick Repair and Rebuild compiles extensions — run after changes
- Symfony cache: `php bin/console cache:clear` (especially for backend extensions)
- Frontend: Zone.js disabled in 8.8.0 for faster rendering

### Step 6: Scheduler management

**8.8.x**: Configure OS cron to run `cron.php` every minute:
```bash
* * * * * cd /path/to/suitecrm && php -f cron.php > /dev/null 2>&1
```

**8.9+**: Use Symfony command:
```bash
* * * * * cd /path/to/suitecrm && php bin/console schedulers:run > /dev/null 2>&1
```

**Configure individual jobs** in Admin → Scheduler:
- Standard intervals (every N minutes/hours)
- Advanced crontab notation

### Step 7: Operational monitoring

**Monitor these indicators:**
| Indicator | Where to check |
|---|---|
| Error rate | `logs/legacy/suitecrm.log` |
| Slow queries | Database slow query log |
| Job queue health | Admin → Scheduler |
| Disk space | OS-level monitoring |
| Memory usage | OS-level monitoring |
| API response times | API monitoring tools |
| Frontend load times | Browser DevTools Network tab |

### Step 8: New 8.9 schedulers

| Scheduler | Purpose |
|---|---|
| Queue Email Marketing | Queue emails for campaign sends |
| Send Campaign Emails | Send queued campaign emails |
| Clean Up Temporary Files | Remove temporary uploaded files |
| Prune Database | Database maintenance (migrated to Symfony) |

## Files, paths, and artifacts

### Key paths
| Path | Purpose |
|---|---|
| `logs/legacy/suitecrm.log` | Application log |
| Admin → Scheduler | Job configuration |
| `bin/console schedulers:run` | Scheduler command (8.9+) |
| `cron.php` | Legacy scheduler (8.8.x) |

### Performance anti-patterns
| Anti-pattern | Impact | Fix |
|---|---|---|
| Long-running logic hooks | Blocks UI | Use Job Queue |
| Raw SQL everywhere | Bypasses hooks, brittle | Use Bean API |
| N+1 relationship traversals | Slow DB | Single query or eager loading |
| Debug logging in production | Slow I/O, large logs | Use error/warn level |
| Developer Mode in production | No caching | Disable Developer Mode |
| Not running Quick Repair | Stale compiled files | Run after changes |

## Validation
- Long-running operations are offloaded to Job Queue
- Custom code uses Bean API (not raw SQL) where possible
- Log level is appropriate for the environment
- Schedulers are running at configured intervals
- No performance anti-patterns in custom code
- Page load times are acceptable

## Common pitfalls
- **Synchronous logic hooks**: Hooks block the save request; offload to Job Queue
- **Recursive saves causing infinite loops**: Use static flags to prevent
- **N+1 query problems**: Loading relationships in a loop is slow
- **Debug mode in production**: Disables caching; huge performance impact
- **Not monitoring job queue**: Failed jobs accumulate and cause issues
- **Assuming 8.8+ is automatically faster**: Zone.js was disabled in 8.8.0, but custom code can still be slow

## Escalation / handoff
- → `suitecrm-debugging-and-logs` for investigating performance issues
- → `suitecrm-logic-hooks` for hook-based optimization
- → `suitecrm-process-api` for Process API performance considerations
- → `suitecrm-repair-rebuild-admin` for scheduler management

## Examples
- "My after_save hook is making saves slow" → Offload to Job Queue
- "Custom API endpoint is slow" → Check for N+1 queries, use BeanFactory efficiently
- "Set up schedulers for 8.9" → Use `php bin/console schedulers:run` in OS cron
- "What log level should I use in production?" → `error` or `warn`
