---
name: suitecrm-architecture-map
description: Map SuiteCRM 8 architecture and choose the correct customization mechanism. Use when understanding SuiteCRM structure, deciding between frontend extensions, backend extensions, legacy hooks, Process API, Save Handlers, Record Mappers, or vardef changes.
---

# SuiteCRM Architecture Map

## Purpose
Provide a mental model of SuiteCRM 8.x architecture, clearly distinguishing between the front-end extension layer (Angular 18 + Webpack Module Federation) and the legacy backend customization layer (vardefs, logic hooks, extension framework). Map any customization task to the correct mechanism.

## Use this skill when
- Understanding a new SuiteCRM 8 codebase for the first time
- Deciding where a customization belongs (frontend vs backend, modern vs legacy)
- Mapping a user requirement to a specific SuiteCRM mechanism
- Explaining SuiteCRM 8 architecture to a team
- Determining if a change is upgrade-safe

## Do not use this skill when
- Implementing a specific customization (use the targeted skill for that mechanism)
- Working on SuiteCRM 7.x only (architecture differs significantly)
- Troubleshooting a specific bug (use `suitecrm-debugging-and-logs`)

## Version applicability
SuiteCRM 8.8+ (frontend architecture changed significantly in 8.8.0)

## Inputs expected
- The specific customization task or user requirement
- The SuiteCRM version (8.8.x vs 8.9.x)
- Whether the change affects UI, data, or both

## Procedure

### Step 1: Identify the customization layer
Ask: **Does this change affect the user interface or the data/business logic?**

| Affects | Layer | Mechanism |
|---|---|---|
| UI rendering, field appearance, panel visibility, sidebar widgets, charts | Frontend | SuiteCRM 8 frontend extensions (Angular) |
| Data structure, fields, relationships | Backend (legacy) | Vardefs + Extension Framework |
| Save-time business logic | Backend | Save Handlers (modern) or Logic Hooks (legacy) |
| Non-CRUD operations (mass update, delete, export, PDF) | Backend | Process API |
| Data format translation (API ↔ internal) | Backend | Record Mappers |
| External system integration | Backend/API | API v8 (OAuth2) |

### Step 2: Understand the two-layer architecture

**Layer 1 — Frontend Extension System (SuiteCRM 8.8+)**
- Angular 18 micro-apps loaded via Webpack Module Federation
- Extensions live in `extensions/<extension_name>/`
- Each extension is self-contained: `app/src/extension.module.ts` is the entry point
- Build: `yarn build-dev:extension <name>` (dev) or `yarn build:extension <name>` (prod)
- Customizations: field actions, display logic, panel logic, custom widgets, charts
- Zone.js disabled (`provideExperimentalZonelessChangeDetection`)

**Layer 2 — Backend Customization Layer (legacy + modern 8.x mechanisms)**
- **Extension Framework** (`custom/Extension/`) — the core upgrade-safe pattern
- **Vardefs** — module structure, field definitions, relationships
- **Logic Hooks** — legacy event system (still functional, being replaced)
- **Process API** — modern non-CRUD backend operations via GraphQL
- **Save Handlers** — modern save-time logic (replaces `before_save`/`after_save` hooks)
- **Record Mappers** — data format translation at API/entity boundaries

### Step 3: Choose the mechanism

Use this decision tree:

```
User requirement
  │
  ├─ "Change how something looks/behaves in the UI"
  │   └─→ Frontend extension (8.8+)
  │         ├─ Field action → suitecrm-frontend-actions-and-logic
  │         ├─ Custom widget/chart → suitecrm-frontend-extension-88x-setup
  │         └─ Migration from pre-8.8 → suitecrm-frontend-migration-88x
  │
  ├─ "Add/modify a field, relationship, or module structure"
  │   └─→ Vardefs + Extension Framework
  │         └─→ suitecrm-vardefs-and-relationships
  │
  ├─ "Run code when a record is saved"
  │   ├─ SuiteCRM 8.8+ → Save Handlers (preferred)
  │   └─ Existing codebase → Logic Hooks (still valid)
  │         └─→ suitecrm-save-handlers or suitecrm-logic-hooks
  │
  ├─ "Perform a non-CRUD action (mass update, export, delete, PDF)"
  │   └─→ Process API
  │         └─→ suitecrm-process-api
  │
  ├─ "Change how data is formatted for API or frontend"
  │   └─→ Record Mappers
  │         └─→ suitecrm-record-mappers
  │
  └─ "Integrate with an external system"
      └─→ API v8
            └─→ suitecrm-api-v8-oauth2
```

### Step 4: Verify upgrade safety
- Never edit core files
- Always use `custom/` or extension framework for backend changes
- Always use `extensions/` for frontend changes
- Package as installable modules when distributing

## Files, paths, and artifacts

### Key directories
| Path | Purpose |
|---|---|
| `extensions/<name>/` | Frontend extension root |
| `extensions/<name>/app/src/extension.module.ts` | Frontend entry point |
| `extensions/<name>/backend/` | Backend PHP code (Symfony DI) |
| `extensions/<name>/modules/` | Module-specific backend code |
| `extensions/<name>/config/extension.php` | Extension config (remoteEntry, enabled) |
| `custom/Extension/` | Extension framework root |
| `custom/Extension/modules/<Module>/Ext/Vardefs/` | Vardef extensions |
| `custom/Extension/modules/<Module>/Ext/LogicHooks/` | Logic hook extensions |
| `custom/Extension/application/Ext/LogicHooks/` | Application-level hooks |
| `custom/modules/<Module>/` | Module-specific overrides (legacy) |

### Key commands
| Command | Purpose |
|---|---|
| `yarn merge-angular-json` | Generate root angular.json (8.8+) |
| `yarn build:extension <name>` | Production build extension |
| `yarn build-dev:extension <name>` | Dev/watch build extension |
| `php bin/console cache:clear` | Clear Symfony cache (prod builds) |
| Quick Repair & Rebuild | Compile extensions, sync DB |

## Validation
- The chosen mechanism matches the customization requirement
- The path pattern is upgrade-safe (uses `custom/` or `extensions/`)
- No core files will be modified
- The correct skill for implementation has been identified

## Common pitfalls
- **Confusing frontend and backend**: Frontend extensions use Angular/Webpack; backend uses PHP/extension framework. They are separate systems.
- **Assuming 7.x patterns apply to 8.x**: The frontend is completely rebuilt in 8.x (Angular + Module Federation). Legacy Smarty/PHP frontend patterns do not apply.
- **Using legacy hooks when modern alternatives exist**: Prefer Save Handlers over `before_save`/`after_save` hooks in 8.8+. Prefer Process API for non-CRUD operations.
- **Editing core vardefs**: Always extend via `custom/Extension/modules/<Module>/Ext/Vardefs/`.

## Escalation / handoff
- → `suitecrm-vardefs-and-relationships` for field/relationship definitions
- → `suitecrm-save-handlers` for save-time business logic (8.8+ modern)
- → `suitecrm-logic-hooks` for legacy hook-based logic
- → `suitecrm-process-api` for non-CRUD backend operations
- → `suitecrm-frontend-extension-88x-setup` for frontend extension scaffolding
- → `suitecrm-frontend-actions-and-logic` for frontend field/panel logic
- → `suitecrm-record-mappers` for data format translation
- → `suitecrm-api-v8-oauth2` for external API integration

## Examples
- "I need to add a custom button that exports selected records to PDF" → Process API
- "I need to hide a field based on another field's value in the UI" → Frontend extension (display logic)
- "I need to calculate a total from line items when saving an invoice" → Save Handlers (8.8+) or Logic Hooks (legacy)
- "I need to add a custom sidebar widget showing KPIs" → Frontend extension
