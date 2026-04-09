---
name: suitecrm-metadata-and-field-config
description: Configure SuiteCRM field definition metadata including field options, async validators, filters, footnotes, initDefaultProcess, and activeOn. Use when customizing field behavior, validation, or display at the metadata level.
---

# SuiteCRM Metadata and Field Configuration

## Purpose
Configure SuiteCRM field definition metadata — the configuration layer that controls field behavior, validation, default values, display conditions, and user-facing hints. Covers field options (async validators, filters, footnotes, initDefaultProcess) and field types (File, Attachment, Multi-Relate) introduced in 8.9.

## Use this skill when
- Adding async validators to a field
- Configuring field filters for list views
- Adding dynamic footnotes to fields
- Setting up initDefaultProcess for backend-driven default values
- Configuring conditional field visibility with activeOn
- Working with File or Attachment field types (8.9+)
- Configuring Multi-Relate field types (8.9+)
- Understanding what belongs in metadata vs handlers vs hooks

## Do not use this skill when
- Defining the field structure itself (use `suitecrm-vardefs-and-relationships`)
- Implementing frontend display logic via Angular (use `suitecrm-frontend-actions-and-logic`)
- Translating data formats (use `suitecrm-record-mappers`)

## Version applicability
Mixed:
- Core field metadata: SuiteCRM 8.8+
- `initDefaultProcess`, `asyncValidators`, footnotes, `activeOn`: SuiteCRM 8.9+
- File/Attachment field types: SuiteCRM 8.9+
- Multi-Relate field type: SuiteCRM 8.9+ (not exposed in Studio)

## Inputs expected
- Target module and field name
- The metadata properties to configure
- Whether the configuration requires 8.9+ features

## Procedure

### Step 1: Understand field definition metadata

Field definitions are part of vardefs but include additional metadata keys that control frontend and backend behavior:

```php
$dictionary['Account']['fields']['my_field'] = array(
    'name' => 'my_field',
    'vname' => 'LBL_MY_FIELD',
    'type' => 'varchar',
    // Core vardef keys
    'len' => 255,
    'studio' => 'visible',
    // Metadata options (see below)
);
```

### Step 2: Configure field options

**Async Validators** (8.9+):
```php
$dictionary['Account']['fields']['email_address'] = array(
    // ... standard keys ...
    'asyncValidators' => array(
        array(
            'type' => 'unique',
            'process' => 'email-unique-check',  // Process API type
        ),
    ),
);
```

**Filters** — Configure field filtering in list views:
```php
$dictionary['Account']['fields']['account_type'] = array(
    // ... standard keys ...
    'filter' => array(
        'type' => 'enum',
        'options' => 'account_type_dom',
    ),
);
```

**Dynamic Footnotes** (8.9+):
```php
$dictionary['Account']['fields']['description'] = array(
    // ... standard keys ...
    'footnotes' => array(
        array(
            'text' => 'LBL_DESCRIPTION_FOOTNOTE',
            'condition' => array('field' => 'account_type', 'operator' => 'eq', 'value' => 'Customer'),
        ),
    ),
);
```

**Conditional Visibility — activeOn** (8.9+):
```php
$dictionary['Account']['fields']['internal_notes'] = array(
    // ... standard keys ...
    'activeOn' => array(
        'field' => 'account_type',
        'operator' => 'in',
        'value' => array('Customer', 'Partner'),
    ),
);
```

### Step 3: Configure initDefaultProcess (8.9+)

Backend-driven default initialization:
```php
$dictionary['Account']['fields']['status'] = array(
    // ... standard keys ...
    'initDefaultProcess' => array(
        'type' => 'status-default',  // Process API type
    ),
);
```

### Step 4: Configure File and Attachment fields (8.9+)

**File field** (single upload):
```php
$dictionary['Accounts']['fields']['contract_file'] = array(
    'name' => 'contract_file',
    'vname' => 'LBL_CONTRACT_FILE',
    'type' => 'file',
    'studio' => 'visible',
);
```

**Attachment field** (multi-upload):
```php
$dictionary['Accounts']['fields']['attachments'] = array(
    'name' => 'attachments',
    'vname' => 'LBL_ATTACHMENTS',
    'type' => 'attachment',
    'studio' => 'visible',
);
```

**Note**: File and Attachment fields require the Media Storage System (8.9+) with configured storage backends (Local, AWS S3, Azure Blob).

### Step 5: Configure Multi-Relate fields (8.9+)

```php
$dictionary['Accounts']['fields']['related_contacts'] = array(
    'name' => 'related_contacts',
    'vname' => 'LBL_RELATED_CONTACTS',
    'type' => 'multi-relate',
    'modules' => array('Contacts', 'Leads'),  // Allow relating to multiple modules
    'studio' => 'visible',
);
```

**Note**: Multi-Relate field type is **not yet exposed in Studio**. Must be defined via vardefs.

### Step 6: Understand Media Storage configuration (8.9+)

File/Attachment fields require storage backend configuration:
- Storage types: `private_documents`, `public_documents`, `private_images`, `public_images`, `archived_documents`
- Backends: Local, AWS S3, Azure Blob
- Legacy `Documents` and `Notes` modules remain on old storage until a future migration release

### Step 7: What belongs where

| Concern | Mechanism |
|---|---|
| Field structure (name, type, len) | Vardefs |
| Field validation | Async validators (metadata) or Save Handlers |
| Field default values | initDefaultProcess (metadata) or Save Handlers |
| Field display conditions | activeOn (metadata) or frontend display logic |
| Field value computation | Backend calculation (frontend) or Save Handlers |
| Field format translation | Record Mappers |

## Files, paths, and artifacts

### Key paths
| Path | Purpose |
|---|---|
| `custom/Extension/modules/<Module>/Ext/Vardefs/` | Field metadata extensions |
| `modules/<Module>/vardefs.php` | Core vardef definitions |

### New 8.9 metadata keys
| Key | Purpose |
|---|---|
| `asyncValidators` | Async validation via Process API |
| `initDefaultProcess` | Backend-driven default initialization |
| `footnotes` | Dynamic contextual help text |
| `activeOn` | Conditional field visibility |

## Validation
- Field metadata is in the correct vardef extension path
- Quick Repair & Rebuild completes
- Async validators trigger and respond correctly
- initDefaultProcess sets default values on new records
- Footnotes display under the correct conditions
- File/Attachment uploads work with configured storage backend
- Multi-Relate field allows selecting multiple records

## Common pitfalls
- **Using 8.9 features on 8.8**: `initDefaultProcess`, `asyncValidators`, footnotes, File/Attachment types are 8.9-only
- **Multi-Relate in Studio**: Not exposed in Studio; must define via vardefs
- **Missing storage backend config**: File/Attachment fields need media storage configured
- **Confusing metadata with handlers**: Metadata configures behavior; handlers implement logic
- **Legacy storage for new fields**: Documents/Notes still use old storage; new fields use media storage

## Escalation / handoff
- → `suitecrm-vardefs-and-relationships` for field structure and relationships
- → `suitecrm-process-api` for Process API types used in asyncValidators/initDefaultProcess
- → `suitecrm-frontend-actions-and-logic` for frontend field behavior
- → `suitecrm-version-compatibility` for 8.9 feature availability

## Examples
- "Validate email uniqueness via backend check" → asyncValidators with Process API type
- "Set a default status based on backend logic" → initDefaultProcess
- "Add conditional help text to a field" → footnotes with condition
- "Show a field only for Customer accounts" → activeOn
- "Add a file upload field to Accounts" → File field type (8.9+)
