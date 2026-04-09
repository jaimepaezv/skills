---
name: suitecrm-backend-custom-framework
description: Use the SuiteCRM custom/ directory and Extension Framework for upgrade-safe backend customizations. Use when extending vardefs, logic hooks, language strings, menus, entry points, or any backend component via the extension framework.
---

# SuiteCRM Backend Custom Framework

## Purpose
Guide the use of SuiteCRM's Extension Framework (`custom/` directory) for creating upgrade-safe backend customizations. This is the primary mechanism for modifying SuiteCRM behavior without editing core files.

## Use this skill when
- Adding custom vardefs, logic hooks, language strings, or menus
- Creating custom entry points or admin panel sections
- Making any backend customization that must survive upgrades
- Understanding how SuiteCRM compiles extension files
- Registering new custom extension types

## Do not use this skill when
- Building frontend extensions (use `suitecrm-frontend-extension-88x-setup`)
- Creating Process API handlers (use `suitecrm-process-api`)
- Creating Save Handlers (use `suitecrm-save-handlers`)
- Working with Module Installer packages (use `suitecrm-module-installer-packaging`)

## Version applicability
Legacy backend mechanism — still fully functional in SuiteCRM 8.8+ and 8.9+

## Inputs expected
- The type of customization needed (vardef, hook, language, etc.)
- The target module (or application-level)
- The specific change to make

## Procedure

### Step 1: Understand the extension framework

The Extension Framework scans `custom/Extension/` directories, consolidates files into compiled `.ext.php` files, and loads them at runtime. Multiple add-ons can modify the same component; SuiteCRM merges changes automatically.

### Step 2: Use the correct path pattern

```
custom/Extension/<TargetModuleOrApplication>/Ext/<ExtensionType>/<YourFile>.php
```

| Extension Type | Path |
|---|---|
| Vardefs | `custom/Extension/modules/<Module>/Ext/Vardefs/<file>.php` |
| Logic Hooks (module) | `custom/Extension/modules/<Module>/Ext/LogicHooks/<file>.php` |
| Logic Hooks (app) | `custom/Extension/application/Ext/LogicHooks/<file>.php` |
| Language | `custom/Extension/modules/<Module>/Ext/Language/<file>.php` |
| Layoutdefs | `custom/Extension/modules/<Module>/Ext/Layoutdefs/<file>.php` |
| EntryPointRegistry | `custom/Extension/application/Ext/EntryPointRegistry/<file>.php` |
| Administration | `custom/Extension/application/Ext/Administration/<file>.php` |
| Menus | `custom/Extension/modules/<Module>/Ext/Menus/<file>.php` |
| ScheduledTasks | `custom/Extension/application/Ext/ScheduledTasks/<file>.php` |
| JSGroupings | `custom/Extension/application/Ext/JSGroupings/<file>.php` |
| Custom extension types | `custom/Extension/application/Ext/Extensions/<file>.php` |
| Composer integration | `custom/Extension/application/Ext/Composer/<Project>/*.json` |

### Step 3: Create the extension file

Example — adding a custom vardef:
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
);
```

### Step 4: Use override files when needed

Prefix with `_override_` to force precedence:
```
custom/Extension/modules/Accounts/Ext/Vardefs/_override_custom_field.php
```
Override files compile in the second pass, guaranteeing they take precedence.

### Step 5: Run Quick Repair and Rebuild

Extensions compile only during **Quick Repair & Rebuild** (Admin panel). This prevents runtime performance degradation.

### Step 6: Register application-level logic hooks

For application-level hooks:
```php
<?php
// custom/Extension/application/Ext/LogicHooks/custom_hooks.php
$hook_array['after_login'][] = array(
    1,
    'Log user login',
    'custom/Extensions/LoginLogger/LoginLogger.php',
    'LoginLogger',
    'logLogin'
);
```

### Step 7: Create custom extension types (advanced)

To define a new extension type:
```php
<?php
// custom/Extension/application/Ext/Extensions/SportsList.php
$extensions['SportsList'] = array(
    'section' => 'Sports',
    'extdir' => 'SportsLists',
    'file' => 'sports_lists.ext.php',
    'module' => 'application',
);
```
After rebuild, files in `custom/Extension/application/Ext/SportsLists/` auto-compile.

## Files, paths, and artifacts

### Key directories
| Path | Purpose |
|---|---|
| `custom/Extension/modules/<Module>/Ext/` | Module-level extensions |
| `custom/Extension/application/Ext/` | Application-level extensions |
| `custom/Extension/application/Ext/Extensions/` | Custom extension type definitions |
| `custom/Extension/application/Ext/Composer/` | Composer-based extensions |

### Rebuild process
1. **Pass 1**: Compiles all standard extension files
2. **Pass 2**: Compiles all `_override_` files (loaded last, highest precedence)
3. Run via Admin → Quick Repair and Rebuild

## Validation
- Extension file is in the correct `custom/Extension/` path
- Quick Repair and Rebuild completes without errors
- Generated `.ext.php` file appears in the compiled output
- Customization is visible/functional in the application
- Core files remain unmodified

## Common pitfalls
- **Wrong path**: Must match the exact pattern `custom/Extension/<module>/Ext/<type>/`
- **Forgetting Quick Repair**: Extensions don't activate until rebuilt
- **Editing core files**: Always use the extension framework; core edits are lost on upgrade
- **Not using `_override_` when precedence matters**: Standard files may be overridden by other extensions
- **Assuming indexes can be added**: Database indexes cannot currently be added to custom fields via this method

## Escalation / handoff
- → `suitecrm-vardefs-and-relationships` for field and relationship definitions
- → `suitecrm-logic-hooks` for logic hook registration
- → `suitecrm-module-installer-packaging` for packaging extensions as installable modules
- → `suitecrm-repair-rebuild-admin` for rebuild issues

## Examples
- "Add a custom dropdown field to Contacts" → `custom/Extension/modules/Contacts/Ext/Vardefs/`
- "Add a custom admin panel section" → `custom/Extension/application/Ext/Administration/`
- "Override the default Accounts name format" → `_override_` vardef file
- "Register a custom entry point" → `custom/Extension/application/Ext/EntryPointRegistry/`
