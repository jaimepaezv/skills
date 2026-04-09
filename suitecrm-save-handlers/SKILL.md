---
name: suitecrm-save-handlers
description: Implement Save Handlers for before/after save logic in SuiteCRM 8. Use when running code during record save operations as a modern, structured replacement for legacy before_save/after_save logic hooks.
---

# SuiteCRM Save Handlers

## Purpose
Implement Save Handlers — SuiteCRM 8's modern, structured mechanism for executing code before and after record save operations. Provides greater flexibility than legacy hooks, with structured type targeting (field, field type, record), explicit mode control (before-save, after-save, save), and predictable execution ordering via `getOrder()`.

## Use this skill when
- Running logic before a record is saved (validation, data transformation)
- Running logic after a record is saved (notifications, related record creation)
- Targeting a specific field, a field type, or an entire record
- Replacing legacy `before_save`/`after_save` logic hooks in SuiteCRM 8
- Need predictable execution ordering among multiple handlers

## Do not use this skill when
- Implementing non-CRUD operations (use `suitecrm-process-api`)
- Translating data formats between internal and API representations (use `suitecrm-record-mappers`)
- Working with pre-8.8 SuiteCRM (Save Handlers introduced in 8.8.0)

## Version applicability
SuiteCRM 8.8+ (introduced in 8.8.0)

## Inputs expected
- Target module
- Scope: specific field, field type, or entire record
- Execution mode: before-save, after-save, or save
- The business logic to execute

## Procedure

### Step 1: Choose the mapper type

| Type | Scope | Use when |
|---|---|---|
| **Field** | Specific module + specific field | Modifying one particular field (e.g., `phone_mobile` on Accounts) |
| **Field Type** | All fields of a given data type in a module | Applying transformations to all fields of a type (e.g., all `datetime` fields) |
| **Record** | Entire record scope | Modifying multiple fields simultaneously across the module |

### Step 2: Choose the execution mode

| Mode | When it runs |
|---|---|
| `before-save` | Before the record is persisted to the database |
| `after-save` | After the record is persisted |
| `save` | Full save cycle (may encompass both) |

### Step 3: Create the handler class

```php
<?php
// extensions/<ext-name>/backend/SaveHandler/AccountPhoneHandler.php
namespace App\Extensions\MyExt\SaveHandler;

use App\Mapper\Service\SaveHandlerInterface;
use App\Mapper\Entity\Record;

class AccountPhoneHandler implements SaveHandlerInterface
{
    public function getOrder(): int
    {
        return 10;  // Lower numbers execute first
    }

    public function supports(string $type, string $module, ?string $field = null): bool
    {
        // Return true if this handler should run for the given type/module/field
        return $module === 'Accounts' && $field === 'phone_mobile';
    }

    public function map(Record $record, array $context = []): Record
    {
        // Transform the record
        $phone = $record->get('phone_mobile');
        if ($phone) {
            // Normalize phone number format
            $record->set('phone_mobile', $this->normalizePhone($phone));
        }
        return $record;
    }

    private function normalizePhone(string $phone): string
    {
        // Implementation
        return preg_replace('/[^0-9+]/', '', $phone);
    }
}
```

### Step 4: Understand auto-registration

Like Process API handlers, Save Handlers are auto-registered via Symfony's DI container. Place the handler in a Symfony-recognized directory and it will be picked up automatically.

### Step 5: Prevent recursive saves

If your handler saves other records that trigger their own handlers, use a static flag:

```php
class AccountPhoneHandler implements SaveHandlerInterface
{
    private static $processing = false;

    public function map(Record $record, array $context = []): Record
    {
        if (self::$processing) return $record;
        self::$processing = true;

        // ... logic ...

        self::$processing = false;
        return $record;
    }
}
```

### Step 6: Compare with legacy hooks

| Aspect | Legacy Logic Hooks | Save Handlers |
|---|---|---|
| Registration | Array-based (`$hook_array`) | Class-based, auto-registered |
| Ordering | Manual `sort_order` number | `getOrder()` method |
| Scope | Module-level only | Field, Field Type, or Record |
| Mode | `before_save`/`after_save` events | `before-save`, `after-save`, `save` |
| Type safety | Low (PHP arrays) | High (interfaces, type hints) |
| Upgrade safety | Extension framework | Extension directory |

**Recommendation**: Use Save Handlers for new development in SuiteCRM 8.8+. Migrate existing hooks when practical.

## Files, paths, and artifacts

### Key paths
| Path | Purpose |
|---|---|
| `extensions/<ext>/backend/SaveHandler/` | Save handler classes |
| `config/core_services.yaml` | Auto-registration configuration |

### Interface requirements
- Implement mapper logic for record save operations
- Define `getOrder()` for execution priority
- Support `before-save`, `after-save`, or `save` modes

## Validation
- Handler implements the required interface
- `getOrder()` returns a sensible priority number
- `supports()` correctly identifies target module/field
- Handler is auto-registered by Symfony
- Quick Repair & Rebuild completes
- Record save triggers the handler correctly

## Common pitfalls
- **Using Save Handlers for non-save operations**: Use Process API for non-CRUD operations
- **Recursive saves**: Handler saves related record → triggers another handler → infinite loop
- **Wrong execution mode**: `before-save` runs before DB write; `after-save` runs after
- **Order conflicts**: Multiple handlers on same field — ensure `getOrder()` values don't conflict

## Escalation / handoff
- → `suitecrm-logic-hooks` for legacy hook-based save logic
- → `suitecrm-process-api` for non-CRUD backend operations
- → `suitecrm-record-mappers` for data format translation during retrieve/list/save
- → `suitecrm-vardefs-and-relationships` for field definitions that handlers operate on

## Examples
- "Normalize phone numbers when saving Accounts" → Field-type Save Handler on `phone_mobile`
- "Calculate total from line items on save" → Record-level Save Handler
- "Set a timestamp field before save" → Field-level Save Handler in `before-save` mode
- "Create related record after save" → Record-level Save Handler in `after-save` mode
