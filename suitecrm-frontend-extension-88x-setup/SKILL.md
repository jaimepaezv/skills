---
name: suitecrm-frontend-extension-88x-setup
description: Set up and modify SuiteCRM 8.8+ front-end extensions based on defaultExt. Use when working on Angular-based UI customizations, extension.module.ts, webpack.config.js, angular.json merging, or extension build steps.
---

# SuiteCRM Frontend Extension Setup (8.8+)

## Purpose
Set up, configure, and build SuiteCRM 8.8+ frontend extensions using the `defaultExt` template. Covers the Angular 18 + Webpack Module Federation extension system, configuration files, build workflow, and enabling extensions.

## Use this skill when
- Creating a new frontend extension for SuiteCRM 8.8+
- Configuring `extension.module.ts`, `webpack.config.js`, `angular.json`
- Building extensions for development or production
- Enabling/disabling frontend extensions
- Understanding the frontend extension directory structure
- Adding custom components, services, or fields to the SuiteCRM UI

## Do not use this skill when
- Migrating a pre-8.8 extension to 8.8+ (use `suitecrm-frontend-migration-88x`)
- Implementing backend logic (use `suitecrm-process-api`, `suitecrm-save-handlers`)
- Working on SuiteCRM 8.7 or earlier (different frontend architecture)

## Version applicability
SuiteCRM 8.8+ (Angular 18, zone.js disabled, webpack retained)

## Inputs expected
- Extension name (e.g., `myExt`)
- Customization requirements (components, services, field logic)
- Build target (development or production)

## Procedure

### Step 1: Understand the extension structure

```
extensions/<extension-name>/
├── app/
│   ├── src/
│   │   ├── extension.module.ts     ← Required entry point
│   │   ├── components/             ← Custom components
│   │   ├── containers/             ← Container components
│   │   ├── fields/                 ← Custom field components
│   │   ├── services/               ← Custom services
│   │   └── views/                  ← Custom views
│   └── index.html                  ← Icon link href
├── backend/                        ← PHP backend (Symfony DI)
├── modules/                        ← Module-specific backend code
├── config/
│   └── extension.php               ← Extension config (remoteEntry, enabled)
├── public/                         ← Auto-generated production assets
├── webpack.config.js               ← Webpack Module Federation config
├── webpack.prod.config.js          ← Production webpack config
├── angular.json                    ← Angular project config (merged)
└── package.json                    ← Build scripts
```

### Step 2: Create the extension from defaultExt

1. Copy `extensions/defaultExt` to `extensions/<your-ext-name>`
2. Replace **every** instance of `defaultExt` with `<your-ext-name>` across:
   - `package.json` (build scripts)
   - `webpack.config.js`
   - `angular.json`
   - `config/extension.php`
   - `app/src/index.html`

### Step 3: Update webpack.config.js

Update exactly 3 fields:
```javascript
module.exports = {
  // ...
  output: {
    uniqueName: '<your-ext-name>',      // 1. Unique name
    filename: '<your-ext-name>.js',     // 2. Output filename
  },
  plugins: [
    new ModuleFederationPlugin({
      name: '<your-ext-name>',
      filename: 'remoteEntry.js',
      exposes: {
        './ExtensionModule': './app/src/extension.module.ts',  // 3. Entry point
      },
    }),
  ],
};
```

### Step 4: Update angular.json

Key updates:
- Set `outputPath` to `/extensions/<your-ext-name>/Resources/public` for production builds
- Ensure project name matches extension name
- Reference `defaultExt`'s `angular.json` as a template

**Note**: From 8.8.0, root `angular.json` is auto-generated and not tracked in VCS. Each extension maintains its own `angular.json` which is merged into the root via `yarn merge-angular-json`.

### Step 5: Update config/extension.php

```php
<?php
return [
    'remote_entry' => '../extensions/<your-ext-name>/remoteEntry.js',  // Note the ../
    'remote_name' => '<your-ext-name>',
    'enabled' => false,  // Set to true when ready
];
```

**Important**: The `remoteEntry` path uses `../extensions/` (not `./extensions/`) in 8.8+.

### Step 6: Implement extension.module.ts

```typescript
import {NgModule} from '@angular/core';
import {CommonModule} from '@angular/common';

@NgModule({
    declarations: [
        // Register custom components, pipes, directives
    ],
    imports: [
        CommonModule,
        // Import SuiteCRM core modules as needed
    ],
    providers: [
        // Register custom services
    ],
})
export class ExtensionModule {
    constructor() {
        console.log('Dynamic extension <your-ext-name>!');
    }

    init(): void {
        // Initialization logic — called when extension loads
    }
}
```

### Step 7: Update app/src/index.html

Update only the `href` attribute on the icon link:
```html
<link href="extensions/<your-ext-name>/favicon.ico" rel="icon" type="image/x-icon">
```

### Step 8: Build the extension

**Merge configs** (required before building):
```bash
yarn merge-angular-json
```

**Build core** (if core was modified):
```bash
yarn build        # or yarn build:core && yarn build:shell
```

**Build extension**:
```bash
# Development (watch mode):
yarn build-dev:extension <your-ext-name>

# Production:
yarn build:extension <your-ext-name>
```

### Step 9: Enable and test

1. Set `'enabled' => true` in `config/extension.php`
2. For production builds, clear cache: `php bin/console cache:clear`
3. Refresh browser, open console, verify initialization message
4. Iterate: modify code, rebuild, refresh

## Files, paths, and artifacts

### Key directories
| Path | Purpose |
|---|---|
| `extensions/defaultExt/` | Template for new extensions |
| `extensions/<name>/app/src/extension.module.ts` | Required entry point |
| `extensions/<name>/config/extension.php` | Extension config |
| `extensions/<name>/webpack.config.js` | Webpack Module Federation |
| `core/angular/base-angular.json` | Base Angular config template |
| `core/app/core/src/lib/common/` | Common library (import from `'core'`) |
| `public/extensions/<name>/` | Web-accessible compiled assets (dev) |
| `extensions/<name>/public/` | Production build output |

### Key commands
| Command | Purpose |
|---|---|
| `yarn merge-angular-json` | Generate root angular.json |
| `yarn build` | Build core + shell |
| `yarn build-dev:extension <name>` | Dev/watch build |
| `yarn build:extension <name>` | Production build |
| `php bin/console cache:clear` | Clear cache (prod builds) |

## Validation
- Extension name is replaced in all config files
- `yarn build-dev:extension <name>` completes without errors
- `config/extension.php` has correct `remote_entry` path (`../extensions/`)
- Browser console shows extension initialization message
- Custom components/services are accessible in the UI

## Common pitfalls
- **Not replacing all defaultExt references**: Must update package.json, webpack, angular.json, extension.php, index.html
- **Wrong remoteEntry path**: Must use `../extensions/<name>/remoteEntry.js` in 8.8+
- **Importing from 'common' instead of 'core'**: Use `'core'` in 8.8+
- **Building extension before core**: Build core first if it was modified
- **Not merging angular.json**: Required before building
- **Tracking angular.json in VCS**: Root angular.json is auto-generated; do not commit
- **Not clearing cache for production builds**: Run `php bin/console cache:clear`

## Escalation / handoff
- → `suitecrm-frontend-migration-88x` for migrating pre-8.8 extensions
- → `suitecrm-frontend-actions-and-logic` for field actions and display logic
- → `suitecrm-dev-environment` for dev environment setup
- → `suitecrm-architecture-map` for understanding frontend vs backend

## Examples
- "Create a new frontend extension called myCustomExt" → Copy defaultExt, replace all names, build
- "Add a custom service to my extension" → Register in extension.module.ts providers
- "My extension builds but doesn't load" → Check remoteEntry path, verify enabled => true
- "Build for production" → yarn build:extension <name>, cache:clear, enabled => true
