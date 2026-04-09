# Source Map — Audit Trail

This file maps every skill in this library to the official SuiteCRM documentation sources it was derived from. All claims are traceable.

## Source URLs

| ID  | URL                                                                                            | Description                              |
| --- | ---------------------------------------------------------------------------------------------- | ---------------------------------------- |
| S1  | https://docs.suitecrm.com/8.x/developer/                                                       | SuiteCRM 8.x Developer Guide (index)     |
| S2  | https://docs.suitecrm.com/8.x/admin/releases/8.9/                                              | SuiteCRM 8.9 Release Notes               |
| S3  | https://docs.suitecrm.com/8.x/admin/releases/8.8/                                              | SuiteCRM 8.8 Release Notes               |
| S4  | https://docs.suitecrm.com/8.x/admin/compatibility-matrix/                                      | SuiteCRM Compatibility Matrix            |
| S5  | https://docs.suitecrm.com/8.x/developer/installation-guide/8.8.0-front-end-installation-guide/ | Front-End Developer Install Guide 8.8.0+ |
| S6  | https://docs.suitecrm.com/8.x/developer/extensions/                                            | SuiteCRM 8 Extensions (index)            |
| S7  | https://docs.suitecrm.com/8.x/developer/extensions/extension-structure/                        | Extension Structure                      |
| S8  | https://docs.suitecrm.com/8.x/developer/extensions/frontend/88x-fe-extensions-setup/           | Frontend Extension Setup 8.8+            |
| S9  | https://docs.suitecrm.com/8.x/developer/extensions/frontend/migration/migration-8.8/           | Frontend Migration to 8.8                |
| S10 | https://docs.suitecrm.com/8.x/developer/extensions/backend/process-api/process-api/            | Process API                              |
| S11 | https://docs.suitecrm.com/8.x/developer/extensions/backend/save-handlers/                      | Save Handlers                            |
| S12 | https://docs.suitecrm.com/8.x/developer/extensions/backend/record-mappers/                     | Record Mappers                           |
| S13 | https://docs.suitecrm.com/developer/vardefs/                                                   | Vardefs                                  |
| S14 | https://docs.suitecrm.com/developer/logic-hooks/                                               | Logic Hooks                              |
| S15 | https://docs.suitecrm.com/developer/extension-framework/                                       | Extension Framework                      |
| S16 | https://docs.suitecrm.com/developer/module-installer/                                          | Module Installer                         |
| S17 | https://8-x.docs.suitecrm.com/developer/api/developer-setup-guide/introduction/                | API v8 Introduction                      |
| S18 | https://docs.suitecrm.com/developer/api/developer-setup-guide/json-api/                        | API v8 JSON:API                          |
| S19 | https://docs.suitecrm.com/admin/administration-panel/system/                                   | Admin Panel — System                     |
| S20 | https://docs.suitecrm.com/developer/best-practices/                                            | Developer Best Practices                 |

## Per-Skill Source Mapping

### suitecrm-architecture-map

| Source ID | Section               | Derived Content                                      | Confidence |
| --------- | --------------------- | ---------------------------------------------------- | ---------- |
| S1        | Developer Guide index | Overall architecture, frontend vs backend split      | High       |
| S6        | Extensions index      | Extension structure, backend vs frontend distinction | High       |
| S7        | Extension Structure   | Directory layout, isolation principles               | High       |

### suitecrm-version-compatibility

| Source ID | Section              | Derived Content                                     | Confidence |
| --------- | -------------------- | --------------------------------------------------- | ---------- |
| S2        | 8.9 Release Notes    | 8.9 features, breaking changes, deprecations        | High       |
| S3        | 8.8 Release Notes    | 8.8 features, breaking changes, Angular 18, PHP 8.3 | High       |
| S4        | Compatibility Matrix | PHP, Node.js, DB, browser version support           | High       |

### suitecrm-dev-environment

| Source ID | Section                        | Derived Content                      | Confidence |
| --------- | ------------------------------ | ------------------------------------ | ---------- |
| S5        | Front-End Install Guide 8.8.0+ | yarn, ng cli, build commands         | High       |
| S3        | 8.8 Release Notes              | Node.js 20.11.1, Yarn 4.5.0, PHP 8.3 | High       |
| S4        | Compatibility Matrix           | Version requirements for dev tools   | High       |

### suitecrm-upgrade-planning

| Source ID | Section           | Derived Content                                                | Confidence |
| --------- | ----------------- | -------------------------------------------------------------- | ---------- |
| S2        | 8.9 Release Notes | Breaking changes in 8.9 (cron, file storage, email marketing)  | High       |
| S3        | 8.8 Release Notes | Breaking changes in 8.8 (angular.json, log path, 2FA encoding) | High       |
| S19       | Upgrade Wizard    | Upgrade process, verification steps                            | High       |

### suitecrm-backend-custom-framework

| Source ID | Section             | Derived Content                                                 | Confidence |
| --------- | ------------------- | --------------------------------------------------------------- | ---------- |
| S15       | Extension Framework | `custom/Extension/` structure, rebuild process, extension types | High       |
| S7        | Extension Structure | Extension directory layout, isolation                           | High       |
| S20       | Best Practices      | Upgrade safety, `custom/` usage, version control                | High       |

### suitecrm-vardefs-and-relationships

| Source ID | Section             | Derived Content                                                       | Confidence |
| --------- | ------------------- | --------------------------------------------------------------------- | ---------- |
| S13       | Vardefs             | Vardef structure, field definitions, relationships, extension pattern | High       |
| S15       | Extension Framework | Custom extension path for vardefs                                     | High       |

### suitecrm-logic-hooks

| Source ID | Section             | Derived Content                                               | Confidence |
| --------- | ------------------- | ------------------------------------------------------------- | ---------- |
| S14       | Logic Hooks         | Hook types, registration, file paths, legacy pattern warnings | High       |
| S15       | Extension Framework | Logic hook extension path                                     | High       |
| S20       | Best Practices      | Job queue for long-running hooks, recursive loop prevention   | High       |

### suitecrm-process-api

| Source ID | Section     | Derived Content                                               | Confidence |
| --------- | ----------- | ------------------------------------------------------------- | ---------- |
| S10       | Process API | Interface, auto-registration, GraphQL payload, execution flow | High       |
| S14       | Logic Hooks | Comparison: when to use Process API vs hooks                  | High       |

### suitecrm-save-handlers

| Source ID | Section       | Derived Content                                                   | Confidence |
| --------- | ------------- | ----------------------------------------------------------------- | ---------- |
| S11       | Save Handlers | Mapper types, execution modes, getOrder(), legacy hook comparison | High       |
| S14       | Logic Hooks   | Comparison: Save Handlers vs before_save/after_save hooks         | High       |

### suitecrm-record-mappers

| Source ID | Section        | Derived Content                                              | Confidence |
| --------- | -------------- | ------------------------------------------------------------ | ---------- |
| S12       | Record Mappers | Levels, types, modes, getOrder(), replaceDefaultTypeMapper() | High       |

### suitecrm-api-v8-oauth2

| Source ID | Section             | Derived Content                                       | Confidence |
| --------- | ------------------- | ----------------------------------------------------- | ---------- |
| S17       | API v8 Introduction | RESTful architecture, JSON:API 1.0, OAuth2            | High       |
| S18       | JSON:API            | Endpoints, auth, pagination, filtering, code examples | High       |

### suitecrm-module-installer-packaging

| Source ID | Section          | Derived Content                                                         | Confidence |
| --------- | ---------------- | ----------------------------------------------------------------------- | ---------- |
| S16       | Module Installer | manifest.php structure, installdefs, packaging workflow, table creation | High       |

### suitecrm-frontend-extension-88x-setup

| Source ID | Section                       | Derived Content                                                               | Confidence |
| --------- | ----------------------------- | ----------------------------------------------------------------------------- | ---------- |
| S8        | Frontend Extension Setup 8.8+ | defaultExt, webpack.config.js, angular.json, extension.module.ts, build steps | High       |
| S7        | Extension Structure           | Extension directory layout, frontend/backend separation                       | High       |

### suitecrm-frontend-migration-88x

| Source ID | Section           | Derived Content                                                                                 | Confidence |
| --------- | ----------------- | ----------------------------------------------------------------------------------------------- | ---------- |
| S9        | Migration to 8.8  | Angular 18, zone.js removal, common library relocation, webpack changes, step-by-step migration | High       |
| S3        | 8.8 Release Notes | Breaking changes affecting frontend                                                             | High       |

### suitecrm-frontend-actions-and-logic

| Source ID | Section                                        | Derived Content                                                 | Confidence                                            |
| --------- | ---------------------------------------------- | --------------------------------------------------------------- | ----------------------------------------------------- |
| S6        | Extensions > Front-end > Action/Logic Examples | Field actions, display logic, panel logic, process-driven menus | Medium (doc page content limited; structure from TOC) |

### suitecrm-metadata-and-field-config

| Source ID | Section                                          | Derived Content                                                        | Confidence |
| --------- | ------------------------------------------------ | ---------------------------------------------------------------------- | ---------- |
| S1        | Developer > Metadata > Field Definition Metadata | Field options, async validators, filter, footnotes, initDefaultProcess | High       |
| S2        | 8.9 Release Notes                                | New 8.9 field features (File, Attachment, Multi-Relate)                | High       |

### suitecrm-repair-rebuild-admin

| Source ID | Section              | Derived Content                                                     | Confidence |
| --------- | -------------------- | ------------------------------------------------------------------- | ---------- |
| S19       | Admin Panel — System | Quick Repair, Rebuild options, admin tools, schedulers, diagnostics | High       |

### suitecrm-debugging-and-logs

| Source ID | Section              | Derived Content                                        | Confidence |
| --------- | -------------------- | ------------------------------------------------------ | ---------- |
| S19       | Admin Panel — System | Logger settings, Diagnostic Tool, log path changes     | High       |
| S3        | 8.8 Release Notes    | Log path changed from `public/legacy` to `logs/legacy` | High       |

### suitecrm-security-and-auth

| Source ID | Section             | Derived Content                                   | Confidence |
| --------- | ------------------- | ------------------------------------------------- | ---------- |
| S20       | Best Practices      | Entry validation, POST redirection, secure coding | High       |
| S17       | API v8 Introduction | OAuth2, ACL, authentication                       | High       |
| S2        | 8.9 Release Notes   | CVEs patched, security fixes                      | High       |

### suitecrm-testing-and-validation

| Source ID | Section              | Derived Content                                  | Confidence |
| --------- | -------------------- | ------------------------------------------------ | ---------- |
| S19       | Admin Panel — System | Diagnostic Tool, repair options                  | High       |
| S20       | Best Practices       | Dev/test/prod pipeline, backups, version control | High       |

### suitecrm-deployment-and-release

| Source ID | Section          | Derived Content                             | Confidence |
| --------- | ---------------- | ------------------------------------------- | ---------- |
| S16       | Module Installer | Packaging, installation, uninstallation     | High       |
| S20       | Best Practices   | Release pipeline, rollback, version control | High       |

### suitecrm-performance-and-ops

| Source ID | Section           | Derived Content                                                      | Confidence |
| --------- | ----------------- | -------------------------------------------------------------------- | ---------- |
| S20       | Best Practices    | Job queue offloading, minimize raw SQL, Bean usage                   | High       |
| S3        | 8.8 Release Notes | Zone.js disabled for performance, delayed non-critical backend calls | High       |
| S2        | 8.9 Release Notes | New schedulers, performance fixes                                    | High       |

## Confidence Legend

| Level  | Meaning                                                                 |
| ------ | ----------------------------------------------------------------------- |
| High   | Directly documented in official SuiteCRM docs with specific details     |
| Medium | Partially documented; structure known from TOC but full content limited |
| Low    | Inferred from related documentation; requires manual verification       |

## Discrepancies Noted

| Skill                               | Discrepancy                                                                                       | Resolution                                                                                                                                 |
| ----------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| suitecrm-frontend-actions-and-logic | Official doc page content limited (TOC only); actual code examples on sub-pages not fully fetched | Marked as Medium confidence. Agent should verify patterns against a live SuiteCRM 8.8+ instance or reference the `defaultExt` source code. |

## Local Repository Inspection

No local SuiteCRM repository was found in the current workspace. All content derives from official documentation. If a local repo becomes available, reconcile and update the affected skills' `reference.md` files.
