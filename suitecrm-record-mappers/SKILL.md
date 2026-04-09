---
name: suitecrm-record-mappers
description: Configure Record Mappers for data format translation between internal SuiteCRM and external/API formats. Use when modifying API payloads, transforming field formats, or injecting custom data into frontend API responses.
---

# SuiteCRM Record Mappers

## Purpose
Configure Record Mappers — SuiteCRM 8's mechanism for translating records between internal and external/API formats. Provides structured control over data transformation at specific lifecycle points (retrieve, list, save) and levels (API, Entity), with field-level, field-type-level, or record-level scope.

## Use this skill when
- Modifying API payloads before/after transmission
- Injecting custom fields or computed data into frontend API responses
- Transforming internal field formats for database persistence
- Resolving interdependent field logic during CRUD operations
- Overriding default type mappers for specific data types
- Adding data to list views or record views via backend calculation

## Do not use this skill when
- Running business logic on save (use `suitecrm-save-handlers`)
- Implementing non-CRUD operations (use `suitecrm-process-api`)
- Defining field structure or relationships (use `suitecrm-vardefs-and-relationships`)

## Version applicability
SuiteCRM 8.8+ (introduced in 8.8.0)

## Inputs expected
- Target module and field(s)
- Mapper level: API or Entity
- Mapper type: Field, Field Type, or Record
- Enabled modes: retrieve, list, save
- The transformation logic

## Procedure

### Step 1: Understand mapper levels

| Level | Scope | Use when |
|---|---|---|
| **API** | At the API boundary | Modify payloads immediately before/after API transmission |
| **Entity** | Internal operations | Transform data regardless of API origin; runs during core CRUD |

### Step 2: Understand mapper types

| Type | Scope | Use when |
|---|---|---|
| **Field** | Specific module + specific field | Target one field (e.g., format a date on Accounts) |
| **Field Type** | All fields of a given type in a module | Transform all fields of a data type (e.g., all datetime fields) |
| **Record** | Entire record | Modify multiple fields simultaneously |

### Step 3: Understand mapper modes

| Mode | When it runs | Example |
|---|---|---|
| `retrieve` | Single record fetch | Record View loading |
| `list` | Multiple record fetch | List Views, Subpanels |
| `save` | Record update/creation | Saving a record |

### Step 4: Create a Record Mapper

```php
<?php
// extensions/<ext-name>/backend/RecordMapper/AccountDateMapper.php
namespace App\Extensions\MyExt\RecordMapper;

use App\Mapper\Service\RecordMapperInterface;
use App\Mapper\Entity\Record;

class AccountDateMapper implements RecordMapperInterface
{
    public function getOrder(): int
    {
        return 10;  // Execution priority
    }

    public function supports(string $level, string $type, string $module, ?string $field = null): bool
    {
        // Check if this mapper should run
        return $level === 'Entity' && $type === 'Field' && $module === 'Accounts' && $field === 'date_entered';
    }

    public function toInternal(Record $record, array $context = []): Record
    {
        // Convert from external format to internal format (on save)
        $date = $record->get('date_entered');
        if ($date) {
            $record->set('date_entered', $this->convertDate($date));
        }
        return $record;
    }

    public function toExternal(Record $record, array $context = []): Record
    {
        // Convert from internal format to external format (on retrieve/list)
        $date = $record->get('date_entered');
        if ($date) {
            $record->set('date_entered', $this->formatDate($date));
        }
        return $record;
    }

    private function convertDate(string $date): string
    {
        // Implementation
        return date('Y-m-d H:i:s', strtotime($date));
    }

    private function formatDate(string $date): string
    {
        // Implementation
        return date('d/m/Y', strtotime($date));
    }
}
```

### Step 5: Override default type mappers

To replace an existing default mapper for a type:
```php
public function replaceDefaultTypeMapper(): bool
{
    return true;  // Executes this mapper instead of the existing default
}
```

### Step 6: Understand `toInternal` behavior

- `toInternal` is called during `save` mode
- `toInternal` is **never called during `retrieve`** mode
- `toExternal` is called during `retrieve` and `list` modes

### Step 7: Compare with other mechanisms

| Aspect | Record Mappers | Save Handlers | Process API |
|---|---|---|---|
| Purpose | Data format translation | Save-time business logic | Non-CRUD operations |
| Trigger | retrieve, list, save | before-save, after-save, save | GraphQL mutation |
| Scope | Field, Field Type, Record | Field, Field Type, Record | Custom process type |
| Direction | Bidirectional (toInternal/toExternal) | One-directional (map) | One-directional (run) |

## Files, paths, and artifacts

### Key paths
| Path | Purpose |
|---|---|
| `extensions/<ext>/backend/RecordMapper/` | Record mapper classes |
| `config/core_services.yaml` | Auto-registration configuration |

### Interface methods
| Method | Purpose |
|---|---|
| `getOrder()` | Execution priority |
| `supports()` | Determines if mapper runs for given level/type/module/field |
| `toInternal()` | External → Internal conversion (save) |
| `toExternal()` | Internal → External conversion (retrieve/list) |
| `replaceDefaultTypeMapper()` | Optional: override default mapper for type |

## Validation
- Mapper implements the required interface
- `supports()` correctly identifies target scope
- `toExternal()` transforms data correctly for retrieve/list
- `toInternal()` transforms data correctly for save
- Quick Repair & Rebuild completes
- API responses reflect the mapping changes

## Common pitfalls
- **Assuming toInternal runs on retrieve**: It does not; only on save
- **Wrong level**: API-level mappers only affect API boundary; Entity-level affects all operations
- **Order conflicts**: Multiple mappers on same field — check `getOrder()` values
- **Not implementing supports() correctly**: Mapper won't run if `supports()` returns false

## Escalation / handoff
- → `suitecrm-save-handlers` for save-time business logic
- → `suitecrm-process-api` for non-CRUD operations
- → `suitecrm-api-v8-oauth2` for API-level integration concerns
- → `suitecrm-metadata-and-field-config` for field-level metadata that mappers may consume

## Examples
- "Format dates as dd/mm/yyyy in the frontend" → Entity-level Record Mapper with `toExternal()`
- "Inject a computed field into list view responses" → Entity-level Record Mapper in `list` mode
- "Replace the default datetime type mapper" → Field Type mapper with `replaceDefaultTypeMapper() => true`
- "Add custom data to API responses" → API-level Record Mapper in `retrieve` mode
