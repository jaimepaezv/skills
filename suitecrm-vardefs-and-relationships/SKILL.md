---
name: suitecrm-vardefs-and-relationships
description: Define and extend SuiteCRM vardefs, fields, and relationships. Use when adding custom fields, modifying field definitions, creating relationships between modules, or extending module structure via the extension framework.
---

# SuiteCRM Vardefs and Relationships

## Purpose
Define and extend SuiteCRM vardefs (variable definitions) — the mechanism that describes a module's bean structure, fields, relationships, and metadata. Covers creating new fields, modifying existing ones, and defining relationships between modules.

## Use this skill when
- Adding a custom field to a module
- Modifying field properties (type, options, studio visibility)
- Creating relationships (one-to-many, many-to-many) between modules
- Understanding vardef structure for a module
- Extending vardefs via the extension framework
- Exposing vardefs to the frontend

## Do not use this skill when
- Configuring field-level frontend behavior (use `suitecrm-frontend-actions-and-logic`)
- Creating field-level display/required logic (use `suitecrm-frontend-actions-and-logic`)
- Working with Module Installer field definitions (use `suitecrm-module-installer-packaging`)

## Version applicability
Legacy backend mechanism — still primary and fully functional in SuiteCRM 8.8+ and 8.9+

New in 8.9: File and Attachment field types, Multi-Relate field type (not in Studio)

## Inputs expected
- Target module name (e.g., Accounts, Contacts)
- Field definition requirements (name, type, label, options)
- Relationship details (if applicable)

## Procedure

### Step 1: Understand vardef structure

Vardefs are stored in `$dictionary['<ModuleName>']` and initially defined in `modules/<Module>/vardefs.php`. Core top-level keys:

| Key | Purpose |
|---|---|
| `table` | Database table name |
| `audited` | Enable module-level auditing |
| `unified_search` | Global search visibility |
| `duplicate_merge` | Enable duplicate record merging |
| `optimistic_locking` | Prevent concurrent edit conflicts |
| `fields` | Field definitions array |
| `indices` | Database indexes |
| `relationships` | Relationship definitions |

Vardef templates are applied via:
```php
VardefManager::createVardef('<Module>', '<Object>', ['default', 'assignable', 'company']);
```

### Step 2: Add a custom field via extension framework

```php
<?php
// custom/Extension/modules/Accounts/Ext/Vardefs/custom_rating.php
$dictionary['Account']['fields']['customer_rating'] = array(
    'name' => 'customer_rating',
    'vname' => 'LBL_CUSTOMER_RATING',
    'type' => 'enum',
    'options' => 'customer_rating_dom',
    'len' => 255,
    'studio' => 'visible',
    'audited' => true,
    'massupdate' => true,
);
```

### Step 3: Define field properties

Common field definition keys:

| Key | Purpose |
|---|---|
| `name` | Field identifier |
| `vname` | Language label key |
| `type` | Data type (varchar, date, enum, link, relate, etc.) |
| `isnull` | Allows null values |
| `len` | Max string length |
| `options` | Dropdown list label (enum/multienum) |
| `dbtype` | Explicit DB storage type |
| `default` / `display_default` | Default values |
| `source` | Set to `'non-db'` for virtual/logic hook fields |
| `studio` | Visibility in Studio |
| `audited` | Field-level audit tracking |
| `massupdate` | Allows mass updates |

Common types: `id`, `name`, `bool`, `varchar`, `char`, `text`, `decimal`, `date`, `datetime`, `enum`, `multienum`, `phone`, `link`, `relate`

### Step 4: Define a relationship

**One-to-many:**
```php
$dictionary['Account']['relationships']['account_cases'] = array(
    'lhs_module' => 'Accounts',
    'lhs_table' => 'accounts',
    'lhs_key' => 'id',
    'rhs_module' => 'Cases',
    'rhs_table' => 'cases',
    'rhs_key' => 'account_id',
    'relationship_type' => 'one-to-many',
);
```

**Many-to-many:**
```php
$dictionary['Account']['relationships']['accounts_projects'] = array(
    'lhs_module' => 'Accounts',
    'lhs_table' => 'accounts',
    'lhs_key' => 'id',
    'rhs_module' => 'Project',
    'rhs_table' => 'project',
    'rhs_key' => 'id',
    'relationship_type' => 'many-to-many',
    'join_table' => 'accounts_projects_c',
    'join_key_lhs' => 'accounts_projectsaccounts_ida',
    'join_key_rhs' => 'accounts_projectsproject_idb',
);
```

### Step 5: Expose vardefs to frontend (7.11+ / SuiteCRM 8)

```php
class AccountsViewEdit extends ViewEdit {
    public function __construct() {
        parent::__construct();
        $this->useForSubpanel = true;
        $this->useModuleQuickCreateTemplate();

        $data = $this->getVardefsData('Accounts');
        $this->addDomJS($data, 'vardefs');
    }
}
```

### Step 6: Modify an existing field

```php
<?php
// custom/Extension/modules/Accounts/Ext/Vardefs/change_type.php
$dictionary["Account"]["fields"]["some_field"]['type'] = 'int';
```

### Step 7: Run Quick Repair and Rebuild

After any vardef change, run Quick Repair & Rebuild. Review and execute the generated SQL at the bottom of the page.

## Files, paths, and artifacts

### Key paths
| Path | Purpose |
|---|---|
| `modules/<Module>/vardefs.php` | Core vardef definition (do not edit) |
| `custom/Extension/modules/<Module>/Ext/Vardefs/` | Extension files (use this) |
| `custom/modules/<Module>/Ext/Vardefs/` | Compiled output |

### Important notes
- **Database indexes cannot be added to custom fields** via the extension framework
- Use `VardefManager::createVardef()` for applying templates
- Set `source` to `'non-db'` for virtual fields

## Validation
- Vardef extension file is in the correct path
- Quick Repair & Rebuild shows the expected DB changes
- Generated SQL is reviewed and executed
- Field appears in Studio (if `studio` => `visible`)
- Relationship works in both directions (for one-to-many/many-to-many)

## Common pitfalls
- **Not running Quick Repair**: Vardef changes require rebuild + SQL execution
- **Wrong dictionary key**: Use `$dictionary['Account']` (singular) for Accounts module
- **Adding indexes to custom fields**: Not currently supported via extension framework
- **Not defining relationship keys correctly**: `lhs_key`, `rhs_key` must match actual field names
- **Forgetting language strings**: Field `vname` requires corresponding `LBL_` entry in language files

## Escalation / handoff
- → `suitecrm-backend-custom-framework` for extension framework basics
- → `suitecrm-metadata-and-field-config` for field-level metadata options (async validators, init defaults)
- → `suitecrm-frontend-actions-and-logic` for frontend field behavior
- → `suitecrm-module-installer-packaging` for packaging vardefs in installable modules

## Examples
- "Add a priority dropdown to Cases" → Vardef enum field in `custom/Extension/modules/Cases/Ext/Vardefs/`
- "Link Accounts to a custom Projects module" → Many-to-many relationship in vardefs
- "Make a virtual field computed by a logic hook" → Set `source` => `'non-db'`
- "Change a field's type from varchar to int" → Override the type in extension vardef
