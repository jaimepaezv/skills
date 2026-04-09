# Version Matrix: SuiteCRM 8.8.x vs 8.9.x

## Legend

| Symbol | Meaning                                            |
| ------ | -------------------------------------------------- |
| ✅      | Supported, stable                                  |
| ⚠️     | Changed in this version — verify before use        |
| 🆕     | New in this version                                |
| ❌      | Deprecated / removed                               |
| 🔶     | Legacy backend mechanism — still functional in 8.x |

---

## Core Platform

| Topic                         | 8.8.x | 8.9.x | Notes                                                            |
| ----------------------------- | ----- | ----- | ---------------------------------------------------------------- |
| PHP 8.1                       | ✅     | ✅     | Minimum supported                                                |
| PHP 8.2                       | ✅     | ✅     |                                                                  |
| PHP 8.3                       | ✅     | ✅     | Fully optimized in 8.8.0                                         |
| Node.js 20.11.1+              | ✅     | ✅     | Frontend dev only                                                |
| MariaDB 10.5                  | ✅     | ❌     | Dropped in 8.9                                                   |
| MariaDB 10.6                  | ✅     | ✅     |                                                                  |
| MariaDB 10.11                 | ✅     | ✅     |                                                                  |
| MariaDB 11.4                  | ❌     | ✅     | 🆕 8.9                                                           |
| MariaDB 11.8                  | ❌     | ✅     | 🆕 8.9                                                           |
| MySQL 5.7                     | ✅     | ❌     | Dropped in 8.9                                                   |
| MySQL 8.0                     | ✅     | ✅     |                                                                  |
| MySQL 8.4                     | ❌     | ✅     | 🆕 8.9                                                           |
| Yarn 4.5.0+                   | ✅     | ✅     |                                                                  |
| Yarn 4.10.3+                  | ✅     | ✅     | ⚠️ Required minimum in 8.9.2+                                    |
| Angular 18                    | ✅     | ✅     | Upgraded in 8.8.0                                                |
| Zone.js                       | ❌     | ❌     | Disabled in 8.8.0 (`provideExperimentalZonelessChangeDetection`) |
| Webpack + Module Federation   | ✅     | ✅     | Retained (no esbuild/Native Federation)                          |
| IE 11 (no compatibility mode) | ✅     | ❌     | Dropped in 8.9                                                   |

## Frontend Extension System

| Topic                                                    | 8.8.x | 8.9.x | Notes                                      |
| -------------------------------------------------------- | ----- | ----- | ------------------------------------------ |
| `defaultExt`-based setup                                 | ✅     | ✅     | Primary extension mechanism                |
| `angular.json` auto-generated                            | ✅     | ✅     | ⚠️ Not tracked in VCS from 8.8.0           |
| `yarn merge-angular-json`                                | ✅     | ✅     | Required to generate root `angular.json`   |
| `yarn build:extension`                                   | ✅     | ✅     | Build individual extension                 |
| `yarn build-dev:extension`                               | ✅     | ✅     | Dev/watch mode                             |
| Common library path: `core/app/core/src/lib/common/`     | ✅     | ✅     | ⚠️ Changed from `core/app/common` in 8.8.0 |
| Import `'common'` → `'core'`                             | ✅     | ✅     | ⚠️ Migration requirement                   |
| `remoteEntry` path: `../extensions/<ext>/remoteEntry.js` | ✅     | ✅     | ⚠️ Changed from `./extensions/` pre-8.8    |
| `yarn build:common`                                      | ❌     | ❌     | Removed in 8.8.0                           |

## Backend Extension Mechanisms

| Topic                                      | 8.8.x | 8.9.x | Notes                              |
| ------------------------------------------ | ----- | ----- | ---------------------------------- |
| Process API                                | ✅     | ✅     | GraphQL backend requests, non-CRUD |
| Save Handlers                              | ✅     | ✅     | 🆕 Introduced in 8.8.0             |
| Record Mappers                             | ✅     | ✅     | 🆕 Introduced in 8.8.0             |
| Vardef config mappers                      | ✅     | ✅     | Extend field definitions           |
| Auto-registration via `core_services.yaml` | ✅     | ✅     | Symfony DI                         |

## Legacy Backend Mechanisms (Still Functional in 8.x)

| Topic                                         | 8.8.x | 8.9.x | Notes                                                   |
| --------------------------------------------- | ----- | ----- | ------------------------------------------------------- |
| Logic Hooks (`logic_hooks.php`)               | 🔶    | 🔶    | Legacy but functional; prefer Save Handlers/Process API |
| Vardefs (`custom/Extension/.../Ext/Vardefs/`) | 🔶    | 🔶    | Legacy but primary extension mechanism                  |
| Extension Framework (`custom/Extension/`)     | 🔶    | 🔶    | Core upgrade-safe pattern                               |
| Module Installer / `manifest.php`             | 🔶    | 🔶    | Still primary packaging mechanism                       |
| Bean/BeanFactory API                          | 🔶    | 🔶    | Primary data access API                                 |
| `custom/modules/<Module>/` overrides          | 🔶    | 🔶    | Functional but prefer extension framework               |
| Smarty `{php}` tags                           | ⚠️    | ❌     | Crash Smarty 4 in 8.8.1+; use modern handlers           |

## API & Integration

| Topic                                         | 8.8.x | 8.9.x | Notes                |
| --------------------------------------------- | ----- | ----- | -------------------- |
| API v8 (JSON:API 1.0)                         | ✅     | ✅     |                      |
| OAuth2 (Client Credentials, Password)         | ✅     | ✅     |                      |
| OAuth2 key files (`private.key`/`public.key`) | ✅     | ✅     | In `/Api/V8/OAuth2/` |
| `oauth2_encryption_key` in `config.php`       | ✅     | ✅     | Required             |
| Outbound Email OAuth                          | 🆕    | ✅     | Introduced in 8.8.1  |

## Admin & Maintenance

| Topic                          | 8.8.x | 8.9.x | Notes                                               |
| ------------------------------ | ----- | ----- | --------------------------------------------------- |
| Quick Repair and Rebuild       | ✅     | ✅     |                                                     |
| Scheduler: legacy cron         | ⚠️    | ❌     | Replaced by `php bin/console schedulers:run` in 8.9 |
| Scheduler: Symfony command     | 🆕    | ✅     | `php bin/console schedulers:run`                    |
| Log path: `<root>/logs/legacy` | ✅     | ✅     | ⚠️ Changed from `<root>/public/legacy` in 8.8.0     |
| Diagnostic Tool                | ✅     | ✅     |                                                     |
| Upgrade Wizard                 | ✅     | ✅     | ⚠️ Warns about non-core file deletion from 8.8.0    |
| 2FA (TOTP)                     | 🆕    | ✅     | Introduced in 8.8.0; encoding change in 8.8.0       |
| Media Storage System           | ❌     | ✅     | 🆕 8.9: Local, AWS S3, Azure Blob                   |
| File/Attachment field types    | ❌     | ✅     | 🆕 8.9                                              |
| Multi-Relate field type        | ❌     | ✅     | 🆕 8.9 (not in Studio)                              |
| Squire HTML Editor             | ❌     | ✅     | 🆕 8.9; replaced legacy HTML editor                 |

## New 8.9.x Features Affecting Customizations

| Feature                    | Impact on Customizations                                 |
| -------------------------- | -------------------------------------------------------- |
| `initDefaultProcess`       | Backend-driven default initialization for fields         |
| `asyncValidators`          | Async validation for field values                        |
| Dynamic footnotes          | Field-level contextual help                              |
| `activeOn`                 | Conditional visibility for fields/elements               |
| Relate field enhancements  | Confirmation modals, `filterOnEmpty`, preset criteria    |
| Record & Field Grid Modals | New UI patterns; frontend extensions may need adaptation |
| Hidden subpanels           | `'hidden' => true` in subpanel config                    |
| Post-save/delete redirects | Configurable redirect behavior                           |
| Compact Record View        | UI change; custom components may need styling review     |
| Subpanel button config     | `subpanelWidget` key replaced `insightWidget`            |

## Legacy Backend Still Relevant in 8.x — Summary

The following mechanisms are **legacy backend patterns** but remain **functional and widely used** in SuiteCRM 8.x:

1. **Vardefs** — Still the primary mechanism for defining module structure and fields. Extended via `custom/Extension/modules/<Module>/Ext/Vardefs/`.
2. **Logic Hooks** — Still functional via `custom/Extension/modules/<Module>/Ext/LogicHooks/` or `custom/Extension/application/Ext/LogicHooks/`. Prefer Save Handlers for save-specific logic and Process API for non-CRUD operations.
3. **Extension Framework** — The core upgrade-safe pattern. All `custom/Extension/` paths remain valid.
4. **Module Installer** — Still the standard for packaging and deploying customizations.
5. **Bean/BeanFactory** — Still the primary ORM-like data access layer.

**Recommendation**: Use modern SuiteCRM 8 mechanisms (Save Handlers, Process API, Record Mappers, frontend extensions) when possible. Fall back to legacy mechanisms when no modern alternative exists or when working with existing codebases.
