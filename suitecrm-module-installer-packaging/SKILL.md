---
name: suitecrm-module-installer-packaging
description: Create installable SuiteCRM packages using manifest.php and Module Loader. Use when packaging customizations as distributable ZIP modules for installation, uninstallation, or upgrade via the SuiteCRM admin interface.
---

# SuiteCRM Module Installer and Packaging

## Purpose
Create installable SuiteCRM packages using `manifest.php` and the Module Loader. This is the standard mechanism for distributing customizations as ZIP modules that can be installed, uninstalled, and upgraded through SuiteCRM's admin interface.

## Use this skill when
- Packaging customizations for deployment to other SuiteCRM instances
- Creating installable modules with vardefs, relationships, logic hooks, or files
- Defining package metadata, compatibility, and dependencies
- Creating upgrade packages for existing installed modules
- Packaging language packs, themes, or patches

## Do not use this skill when
- Making ad-hoc customizations on a single instance (use `suitecrm-backend-custom-framework`)
- Building frontend extensions (use `suitecrm-frontend-extension-88x-setup`)
- Calling SuiteCRM API externally (use `suitecrm-api-v8-oauth2`)

## Version applicability
Legacy backend mechanism — still primary and fully functional in SuiteCRM 8.8+ and 8.9+

## Inputs expected
- Package metadata (name, description, version, author)
- List of files to include/copy
- List of components to install (vardefs, hooks, relationships, etc.)
- Target SuiteCRM versions for compatibility
- Uninstall behavior (remove tables or not)

## Procedure

### Step 1: Understand manifest.php structure

`manifest.php` contains three core arrays:

**`$manifest`** — Package metadata:
```php
$manifest = array(
    'name' => 'My Custom Module',
    'description' => 'Adds custom functionality to Accounts',
    'version' => '1.0.0',
    'author' => 'Your Name',
    'readme' => 'Custom functionality for Accounts module',
    'icon' => '',
    'published_date' => '2025-01-01',
    'acceptable_sugar_flavors' => array('CE', 'PRO', 'CORP', 'ENT', 'ULT'),
    'acceptable_sugar_versions' => array(
        'exact_matches' => array(),
        'regex_matches' => array('8\\.(8|9)\\..*'),
    ),
    'dependencies' => array(),
    'type' => 'module',            // module, langpack, patch, theme
    'key' => '',                    // Prefix for modules/tables to avoid collisions
    'remove_tables' => 'prompt',   // true, false, or 'prompt'
    'is_uninstallable' => 'yes',
);
```

**`$installdefs`** — Installation rules:
```php
$installdefs = array(
    'id' => 'my_custom_module',
    // Component arrays — see Step 3
);
```

**`$upgrade_manifest`** — Alternate installdefs for upgrades (optional):
```php
$upgrade_manifest = array(
    // Same structure as $installdefs, used when upgrading existing installation
);
```

### Step 2: Package type

| Type | Purpose |
|---|---|
| `module` | Installs new modules/functionality |
| `langpack` | Adds language dropdown options |
| `patch` | Upgrades SuiteCRM |
| `theme` | Adds theme options |

### Step 3: Define installdefs components

**File copying:**
```php
'copy' => array(
    array('from' => '<basepath>/custom/Extension/modules/Accounts/Ext/Vardefs/custom.php',
          'to' => 'custom/Extension/modules/Accounts/Ext/Vardefs/custom.php'),
),
```

**Vardefs:**
```php
'vardefs' => array(
    array('module' => 'Accounts', 'from' => '<basepath>/vardef_ext.php'),
),
```

**Relationships:**
```php
'relationships' => array(
    array('module' => 'Accounts', 'from' => '<basepath>/relationships.php'),
),
```

**Logic Hooks:**
```php
'logic_hooks' => array(
    array('module' => 'Accounts', 'from' => '<basepath>/hooks.php'),
),
```

**Language:**
```php
'language' => array(
    array('from' => '<basepath>/en_us.lang.php', 'to_module' => 'Accounts', 'language' => 'en_us'),
),
```

**Layoutdefs:**
```php
'layoutdefs' => array(
    array('module' => 'Accounts', 'from' => '<basepath>/layout.php'),
),
```

**Custom Fields:**
```php
'custom_fields' => array(
    array('name' => 'customer_rating_c', 'module' => 'Accounts', 'label' => 'LBL_CUSTOMER_RATING',
          'type' => 'enum', 'options' => 'customer_rating_dom'),
),
```

**Execution hooks:**
```php
'pre_execute' => array('<basepath>/scripts/pre_execute.php'),
'post_execute' => array('<basepath>/scripts/post_execute.php'),
'pre_uninstall' => array('<basepath>/scripts/pre_uninstall.php'),
'post_uninstall' => array('<basepath>/scripts/post_uninstall.php'),
```

### Step 4: Use script hooks (optional)

Create scripts in a `scripts/` directory at package root:
```php
<?php
// scripts/post_install.php
function post_install() {
    echo "Post-install: Running additional setup...<br>";
    // Custom post-install logic
}

function post_uninstall() {
    echo "Post-uninstall: Cleaning up...<br>";
    // Custom cleanup
}
```

### Step 5: Create the ZIP package

Package structure:
```
my_package/
├── manifest.php                    ← Required, at root
├── README.txt                      ← Optional (overrides readme key)
├── LICENSE.txt                     ← Optional
├── scripts/
│   ├── pre_install.php             ← Optional
│   ├── post_install.php            ← Optional
│   ├── pre_uninstall.php           ← Optional
│   └── post_uninstall.php          ← Optional
├── custom/
│   └── Extension/...               ← Files to copy
└── ...other files...
```

Create ZIP:
```bash
cd my_package && zip -r ../my_package.zip .
```

### Step 6: Install via Module Loader

1. Navigate to Admin → Module Loader
2. Upload the ZIP package
3. Click "Install"
4. Review installation log

### Step 7: Understand installation order

1. `pre_execute` files run
2. `scripts/pre_install.php` → `pre_install()` method
3. Core installation (file copying, vardefs, relationships, custom fields, etc.)
4. `post_execute` files run
5. `scripts/post_install.php` → `post_install()` method

### Step 8: Handle table creation and removal

- Tables are **implicitly created** via `beans`, `vardefs`, `custom_fields`, and `relationships`
- `$manifest['key']` prefixes modules/tables to prevent naming collisions
- `$manifest['remove_tables']` controls removal on uninstall: `true`, `false`, or `'prompt'` (default: `true`)

## Files, paths, and artifacts

### Key paths
| Path | Purpose |
|---|---|
| `manifest.php` | Package definition (at ZIP root) |
| `scripts/` | Optional lifecycle scripts |
| `<basepath>/` | Placeholder for package root in installdefs |

### Key concepts
- `remove_tables` defaults to `true` — be explicit about data preservation
- `<basepath>` refers to the package root directory
- Package ZIP must have `manifest.php` at the root

## Validation
- `manifest.php` is valid PHP with all three arrays defined
- ZIP has `manifest.php` at the root
- Module Loader uploads and installs without errors
- Installed components are visible and functional
- Uninstall works cleanly (if `is_uninstallable` = `yes`)

## Common pitfalls
- **Missing manifest.php at root**: Must be at ZIP root, not in a subdirectory
- **Not setting remove_tables**: Defaults to `true`; may delete data on uninstall
- **Not using <basepath>**: All from-paths in installdefs must use `<basepath>/` prefix
- **Not testing uninstall**: Always test both install and uninstall
- **Not handling upgrade manifest**: Use `$upgrade_manifest` for existing installations

## Escalation / handoff
- → `suitecrm-deployment-and-release` for deployment/release checklist
- → `suitecrm-backend-custom-framework` for understanding what to package
- → `suitecrm-vardefs-and-relationships` for vardefs/relationships to include

## Examples
- "Package my custom Accounts fields and hooks for deployment" → manifest.php with vardefs, logic_hooks, copy
- "Create a language pack for Spanish" → type: `langpack`, language installdefs
- "Upgrade an existing installed module" → Use `$upgrade_manifest` in new package version
- "Include a post-install script to run Quick Repair" → `scripts/post_install.php`
