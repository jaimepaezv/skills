---
name: suitecrm-logic-hooks
description: Register and use legacy Logic Hooks in SuiteCRM 8. Use when working with before_save, after_save, before_delete, after_login, or other module/application/user/job hooks registered via logic_hooks.php.
---

# SuiteCRM Logic Hooks

## Purpose
Register and use SuiteCRM's legacy Logic Hooks — the event-driven mechanism that runs PHP code in response to module, application, user, or job queue events. Still functional in SuiteCRM 8.x, though modern alternatives (Save Handlers, Process API) are preferred for new development.

## Use this skill when
- Running code before or after saving a record (legacy pattern)
- Running code on delete, restore, or relationship changes
- Running code on login/logout events
- Working with existing codebases that use logic hooks
- Implementing application-level or user-level hooks
- Working with job queue failure hooks

## Do not use this skill when
- Implementing save-time logic in SuiteCRM 8.8+ (prefer `suitecrm-save-handlers`)
- Implementing non-CRUD operations (prefer `suitecrm-process-api`)
- Building new extensions where modern mechanisms are available

## Version applicability
Legacy backend mechanism — still functional in SuiteCRM 8.8+ and 8.9+, but being superseded by Save Handlers and Process API

## Inputs expected
- Target event (before_save, after_save, after_login, etc.)
- Target module (for module hooks) or application-level
- The PHP logic to execute

## Procedure

### Step 1: Understand hook types

| Type | Scope | Events |
|---|---|---|
| **Module Hooks** | Per-module | `before_save`, `after_save`, `before_delete`, `after_delete`, `before_restore`, `after_restore`, `before_relationship_add`, `after_relationship_add`, `before_relationship_delete`, `after_relationship_delete`, `after_retrieve`, `process_record`, `handle_exception` |
| **Application Hooks** | Global | `after_user_load`, `after_entry_point`, `after_ui_footer`, `after_ui_frame`, `server_round_trip` |
| **User Hooks** | Authentication | `after_login`, `after_logout`, `before_logout`, `login_failed` |
| **Job Queue Hooks** | Scheduler jobs | `job_failure`, `job_failure_retry` |

### Step 2: Register a module-level hook

Create extension file:
```php
<?php
// custom/Extension/modules/Accounts/Ext/LogicHooks/account_hooks.php
$hook_array['before_save'][] = array(
    1,                              // sort order (numeric)
    'Calculate Account Score',       // label
    'custom/Extensions/AccountScorer/AccountScorer.php',  // file path
    'AccountScorer',                 // class name
    'calculateScore'                 // method name
);
```

Implementation:
```php
<?php
// custom/Extensions/AccountScorer/AccountScorer.php
if(!defined('sugarEntry') || !sugarEntry) die('Not A Valid Entry Point');

class AccountScorer {
    public function calculateScore($bean, $event, $arguments) {
        // $bean is the record being saved
        if ($bean->account_type === 'Customer') {
            $bean->customer_rating_c = 'High';
        }
    }
}
```

### Step 3: Register an application-level hook

```php
<?php
// custom/Extension/application/Ext/LogicHooks/app_hooks.php
$hook_array['after_login'][] = array(
    1,
    'Log user login',
    'custom/Extensions/LoginLogger/LoginLogger.php',
    'LoginLogger',
    'logLogin'
);
```

Application hook method signature (no `$bean`):
```php
public function logLogin($event, $arguments) { ... }
```

### Step 4: Run Quick Repair and Rebuild

Hooks compile only during Quick Repair & Rebuild.

### Step 5: Prevent recursive save loops

**Critical**: If a hook saves a bean that triggers another hook, infinite recursion occurs. Use a static flag:

```php
class AccountScorer {
    private static $saving = false;

    public function calculateScore($bean, $event, $arguments) {
        if (self::$saving) return;
        self::$saving = true;

        // ... logic that saves $bean ...

        self::$saving = false;
    }
}
```

### Step 6: Offload long-running logic to Job Queue

Logic hooks run synchronously, blocking the UI. For long-running operations, use the Job Queue:

```php
public function calculateScore($bean, $event, $arguments) {
    $job = new SchedulersJob();
    $job->name = 'Calculate Account Score';
    $job->target = "class@AccountScorer::calculateScoreJob@{$bean->id}";
    $job->requeue = true;
    $job->save();
}
```

## Files, paths, and artifacts

### Key paths
| Path | Purpose |
|---|---|
| `custom/Extension/modules/<Module>/Ext/LogicHooks/` | Module-level hook registration |
| `custom/Extension/application/Ext/LogicHooks/` | Application/user/job hook registration |
| `custom/modules/<Module>/logic_hooks.php` | Compiled hook definition |
| `custom/modules/logic_hooks.php` | Application-level compiled hooks |

### Hook registration structure
```php
$hook_array['<hook_label>'][] = [
    <sort_order>,          // numeric, controls execution order
    '<hook_label>',         // descriptive label
    '<file_path>',          // relative path to PHP file
    '<ClassName>',          // class to instantiate
    '<methodName>'          // method to call
];
```

## Validation
- Hook registration file is in the correct extension path
- Quick Repair & Rebuild completes without errors
- Hook fires on the expected event
- Recursive save loops are prevented
- Long-running operations use Job Queue

## Common pitfalls
- **Recursive save loops**: `after_save` hook saves bean → triggers another `after_save` → infinite loop. Use static flags.
- **Synchronous blocking**: Hooks block the UI. Offload long operations to Job Queue.
- **Wrong method signature**: Module hooks get `$bean`, application hooks do not.
- **Not running Quick Repair**: Hooks don't activate until rebuilt.
- **Using `{php}` tags in Smarty 4**: Crashes in 8.8.1+; use modern handlers.

## Escalation / handoff
- → `suitecrm-save-handlers` for modern save-time logic (8.8+ preferred)
- → `suitecrm-process-api` for non-CRUD backend operations
- → `suitecrm-backend-custom-framework` for extension framework basics
- → `suitecrm-performance-and-ops` for Job Queue offloading patterns

## Examples
- "Send an email after a Case is created" → `after_save` hook on Cases (or Save Handler in 8.8+)
- "Log every user login" → `after_login` application hook
- "Validate data before saving a Contact" → `before_save` hook on Contacts (or Save Handler)
- "Run cleanup on scheduled job failure" → `job_failure` hook
