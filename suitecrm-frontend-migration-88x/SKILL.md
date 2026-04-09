---
name: suitecrm-frontend-migration-88x
description: Migrate pre-8.8 frontend extensions to SuiteCRM 8.8+. Use when upgrading frontend extensions from SuiteCRM 8.7 or earlier to 8.8+, handling Angular 18 migration, zone.js removal, common library relocation, and webpack config updates.
---

# SuiteCRM Frontend Migration to 8.8+

## Purpose
Guide the migration of pre-8.8 frontend extensions to SuiteCRM 8.8+. Covers Angular 18 breaking changes, zone.js removal, common library path relocation, webpack config updates, `angular.json` generation changes, and the step-by-step migration procedure.

## Use this skill when
- Upgrading a SuiteCRM instance from 8.7 or earlier to 8.8+
- Migrating existing frontend extensions to the 8.8+ architecture
- Fixing broken frontend extensions after an 8.8+ upgrade
- Updating import paths, webpack configs, and build commands

## Do not use this skill when
- Creating new extensions for 8.8+ (use `suitecrm-frontend-extension-88x-setup`)
- Upgrading backend-only customizations (may not need frontend migration)
- Migrating from SuiteCRM 7 to 8 (much larger migration scope)

## Version applicability
SuiteCRM 8.8+ (migration target: 8.8.0 minimum)

## Inputs expected
- Existing frontend extension directory (pre-8.8)
- SuiteCRM 8.8+ package (for reference configs)
- List of custom components/services/fields in the extension

## Procedure

### Step 1: Understand what changed in 8.8

| Change | Impact |
|---|---|
| Angular upgraded to v18 | Breaking changes in Angular APIs; templates may need updates |
| Zone.js disabled | `provideExperimentalZonelessChangeDetection` replaces zone.js; change detection behavior changes |
| `yarn build:common` removed | Build command no longer exists; use `yarn build` |
| `angular.json` auto-generated | No longer tracked in VCS; generated via `yarn merge-angular-json` |
| Common library relocated | `core/app/common` → `core/app/core/src/lib/common/` |
| Import path changed | `'common'` → `'core'` in all source files |
| Build commands updated | `yarn build`, `yarn build-dev`, `yarn build:extension` added |
| `remoteEntry` path changed | `./extensions/<ext>/remoteEntry.js` → `../extensions/<ext>/remoteEntry.js` |

### Step 2: Update Node.js and Yarn

Verify supported versions:
- Node.js: 20.11.1+
- Yarn: 4.5.0+ (4.10.3+ for 8.9.2+)

### Step 3: Extract SuiteCRM 8.8+ reference package

Extract the SuiteCRM 8.8+ package to a temporary folder outside your instance. Use this as a reference for updated config files.

### Step 4: Update config files in extension

Copy updated config files from the 8.8+ `defaultExt` into your extension's `app/` directory:
- `angular.json`
- `karma.conf.js`
- `tsconfig.app.json`
- `tsconfig.spec.json`
- `tslint.json`
- `webpack.config.js`
- `webpack.prod.config.js`

Then customize them for your extension (see Step 5).

### Step 5: Update common library imports

In **all** extension source files, update imports:
```typescript
// Before (pre-8.8):
import { Something } from 'common/something';

// After (8.8+):
import { Something } from 'core/something';
```

Search and replace across all `.ts` files:
```bash
grep -r "from 'common" extensions/<name>/app/ -l | xargs sed -i "s|from 'common|from 'core|g"
```

### Step 6: Update extension.module.ts

Reference the 8.8+ `defaultExt` version:
```typescript
import {NgModule} from '@angular/core';
import {CommonModule} from '@angular/common';

@NgModule({
    declarations: [],
    imports: [
        CommonModule,
    ],
})
export class ExtensionModule {
    constructor() {
        console.log('Dynamic extension <name>!');
    }

    init(): void {
    }
}
```

### Step 7: Fix remoteEntry paths

In `config/extension.php` for all extensions:
```php
// Before (pre-8.8):
'remote_entry' => './extensions/<extension>/remoteEntry.js',

// After (8.8+):
'remote_entry' => '../extensions/<extension>/remoteEntry.js',
```

### Step 8: Refactor for Angular 18 breaking changes

Review custom frontend code for:
- Deprecated Angular APIs removed in Angular 18
- Change detection behavior (zone.js disabled)
- Template syntax changes
- Dependency injection changes

### Step 9: Update webpack configs

Update `webpack.config.js` and `webpack.prod.config.js` to match the 8.8+ structure. Reference `defaultExt` for the correct structure.

### Step 10: Rebuild

```bash
# Generate root angular.json
yarn merge-angular-json

# Build core (if needed)
yarn build

# Build each extension
yarn build:extension <extension_name>

# Or dev mode
yarn build-dev:extension <extension_name>
```

**Do not rebuild core** unless you modified core files. If necessary, run `yarn build` **before** building extensions.

## Files, paths, and artifacts

### Key path changes
| Pre-8.8 | 8.8+ |
|---|---|
| `core/app/common` | `core/app/core/src/lib/common/` |
| `from 'common'` | `from 'core'` |
| `./extensions/<ext>/remoteEntry.js` | `../extensions/<ext>/remoteEntry.js` |
| `angular.json` in VCS | Auto-generated; not in VCS |
| `yarn build:common` | Removed; use `yarn build` |

### Files to update
- `extensions/<name>/app/**/*.ts` (import paths)
- `extensions/<name>/app/src/extension.module.ts`
- `extensions/<name>/config/extension.php` (remoteEntry path)
- `extensions/<name>/webpack.config.js`
- `extensions/<name>/webpack.prod.config.js`
- `extensions/<name>/angular.json`

## Validation
- All import paths use `'core'` not `'common'`
- `remoteEntry` paths use `../extensions/`
- `yarn merge-angular-json` succeeds
- `yarn build-dev:extension <name>` completes without errors
- Extensions load and function correctly in browser
- No zone.js-related errors in console

## Common pitfalls
- **Missing import path updates**: Every `'common'` import must become `'core'`
- **Old remoteEntry path**: Must prepend `../` in 8.8+
- **Using yarn build:common**: Command removed in 8.8
- **Not rebuilding core before extensions**: If core changed, build it first
- **Angular 18 breaking changes**: Review custom code for removed APIs
- **Committing angular.json**: It's auto-generated from 8.8.0

## Escalation / handoff
- → `suitecrm-frontend-extension-88x-setup` for new extension setup reference
- → `suitecrm-version-compatibility` for 8.8 breaking changes overview
- → `suitecrm-upgrade-planning` for broader upgrade context
- → `suitecrm-dev-environment` for dev tooling version requirements

## Examples
- "My extension broke after upgrading to 8.8" → Check import paths, remoteEntry, rebuild
- "Migrate all extensions from 8.7 to 8.9" → Follow all steps for each extension
- "What's the new import path for common library?" → `'core'` instead of `'common'`
- "Where is angular.json now?" → Auto-generated via `yarn merge-angular-json`; not in VCS
