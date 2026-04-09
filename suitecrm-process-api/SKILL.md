---
name: suitecrm-process-api
description: Create Process API handlers for non-CRUD backend operations in SuiteCRM 8. Use when implementing mass updates, deletes, exports, PDF generation, or any GraphQL backend request that is not a standard get/update operation.
---

# SuiteCRM Process API

## Purpose
Implement Process API handlers — SuiteCRM 8's modern mechanism for executing non-CRUD backend operations via GraphQL. Use for mass updates, deletes, exports, PDF generation, password recovery, backend field calculations, and any operation that affects multiple records or requires custom data payloads.

## Use this skill when
- Creating a backend handler for a GraphQL `mutation` from the frontend
- Implementing mass update, mass delete, or export operations
- Creating operations that affect multiple records simultaneously
- Building actions that require custom/specific data payloads
- Implementing operations with complex validation or ACL requirements
- Replacing legacy non-CRUD logic hooks

## Do not use this skill when
- Implementing save-time logic for a single record (use `suitecrm-save-handlers`)
- Creating data format translations (use `suitecrm-record-mappers`)
- Building frontend UI extensions (use `suitecrm-frontend-extension-88x-setup`)
- Registering legacy event hooks (use `suitecrm-logic-hooks`)

## Version applicability
SuiteCRM 8.x (baseline 8.8+, stable in 8.9.x)

## Inputs expected
- The process type identifier (unique string matching frontend GraphQL `type`)
- The target module(s)
- The operation logic (validation, execution, ACL checks)
- Whether async execution is needed (currently not supported)

## Procedure

### Step 1: Understand when to use Process API

Use Process API when the operation:
- Affects multiple records (mass update, mass delete)
- Requires custom/specific data payloads
- Involves complex backend workflows (delete, export, print PDF, recover password)
- Requires standardized authentication, ACL validation, and data validation

Do **not** use Process API for:
- Simple field transformations on save (use Save Handlers)
- Data format mapping (use Record Mappers)

### Step 2: Create the handler class

```php
<?php
// extensions/<ext-name>/backend/Process/MyProcessHandler.php
namespace App\Extensions\MyExt\Process;

use App\Process\Service\ProcessHandlerInterface;
use App\Process\Entity\Process;

class MyProcessHandler implements ProcessHandlerInterface
{
    public function getProcessType(): string
    {
        return 'my-custom-process';  // Must match frontend GraphQL 'type'
    }

    public function validate(Process $process): void
    {
        // Validate input data before configuration
    }

    public function configure(Process $process): void
    {
        // Configure the process with any additional data
    }

    public function run(Process $process): void
    {
        // Execute the process logic
        $options = $process->getOptions();
        $module = $options['module'] ?? null;
        $id = $options['id'] ?? null;
        // ... implementation ...
    }
}
```

### Step 3: Rely on auto-registration

Symfony auto-registers handlers via `config/core_services.yaml`:

```yaml
services:
  _defaults:
    autowire: true
    autoconfigure: true
    public: false

  _instanceof:
    App\Process\Service\ProcessHandlerInterface:
      tags: [ 'app.process.handler' ]

  App\Process\Service\ProcessHandlerRegistry:
    arguments:
      - !tagged { tag: 'app.process.handler' }
```

No manual service registration needed. Any class implementing `ProcessHandlerInterface` in a Symfony-recognized directory is auto-registered.

### Step 4: Understand the execution flow

The core `ProcessDataPersister` executes:
1. Gets handler from registry by `type`
2. Checks authentication
3. Calls `validate()` on the handler
4. Checks ACL access
5. Calls `configure()` on the handler
6. If access denied: sets error status and returns
7. Calls `run()` on the handler
8. Returns the process

### Step 5: Create the frontend GraphQL request

```json
{
  "input": {
    "type": "my-custom-process",
    "options": {
      "action": "my-custom-process",
      "module": "accounts",
      "id": "e4941b73-1c01-9016-3cdf-64181e7c4db4",
      "params": {
        "displayConfirmation": true,
        "confirmationLabel": "LBL_MY_CONFIRMATION"
      }
    }
  }
}
```

### Step 6: Core record-delete example (reference)

```json
{
  "input": {
    "type": "record-delete",
    "options": {
      "action": "record-delete",
      "module": "contacts",
      "id": "e4941b73-1c01-9016-3cdf-64181e7c4db4",
      "params": {
        "displayConfirmation": true,
        "confirmationLabel": "NTC_DELETE_CONFIRMATION"
      }
    }
  }
}
```

## Files, paths, and artifacts

### Key paths
| Path | Purpose |
|---|---|
| `extensions/<ext>/backend/Process/` | Process handler classes |
| `config/core_services.yaml` | Auto-registration configuration |
| Frontend GraphQL mutation | Triggers the process via `type` field |

### Interface requirements
- Must implement `App\Process\Service\ProcessHandlerInterface`
- Must define unique `getProcessType()` return value
- Must be in a Symfony autoloader-recognized directory

### Execution modes
- Synchronous only (async not yet supported)
- ACL and authentication checked automatically by `ProcessDataPersister`

## Validation
- Handler implements `ProcessHandlerInterface`
- `getProcessType()` returns a unique string matching the frontend GraphQL `type`
- Handler is in a Symfony-recognized directory
- Symfony cache cleared if needed
- Frontend GraphQL request triggers the handler correctly
- ACL checks are handled by the core persister

## Common pitfalls
- **Non-unique process type**: `getProcessType()` must be globally unique
- **Type mismatch**: Frontend GraphQL `type` must exactly match `getProcessType()` return value
- **Manual service registration**: Not needed; auto-registration handles it
- **Assuming async is available**: Async execution is not yet supported
- **Duplicating Save Handler logic**: Process API is for non-CRUD operations; use Save Handlers for save-time logic

## Escalation / handoff
- → `suitecrm-save-handlers` for save-time business logic
- → `suitecrm-logic-hooks` for legacy event-driven logic
- → `suitecrm-record-mappers` for data format translation
- → `suitecrm-frontend-actions-and-logic` for frontend process-driven menu links

## Examples
- "Mass update all Accounts in a selected list" → Process API handler
- "Export selected Contacts to CSV" → Process API handler
- "Delete a record with confirmation" → Process API (core provides `record-delete`)
- "Generate a PDF quote" → Process API handler
- "Calculate a field value on save" → Save Handler, not Process API
