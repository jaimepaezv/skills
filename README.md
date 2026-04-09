# SuiteCRM Skills Library

## Overview

A production-grade, deeply researched, modular skill library for working with **SuiteCRM 8.x** (baseline 8.9.x, minimum compatibility 8.8.0) .

This library helps an agent:

- Understand SuiteCRM architecture quickly
- Work safely with SuiteCRM 8.x customizations
- Distinguish SuiteCRM 8 front-end extension patterns from legacy backend patterns still relevant in 8.x
- Generate upgrade-safe implementations
- Package and validate changes correctly
- Avoid hallucinating unsupported SuiteCRM paths, APIs, commands, or customization mechanisms

## Library Structure

```
.qwen/skills/
├── README.md                  ← This file
├── SKILLS-INDEX.md            ← Full skill index table
├── VERSION-MATRIX.md          ← 8.8.x vs 8.9.x feature matrix
├── SOURCE-MAP.md              ← Audit trail for all sources
├── AUTHORING-STANDARD.md      ← Conventions for extending this library
│
├── suitecrm-architecture-map/             Architecture & mental model
├── suitecrm-version-compatibility/        Version intelligence
├── suitecrm-dev-environment/              Dev environment setup
├── suitecrm-upgrade-planning/             Upgrade planning & execution
├── suitecrm-backend-custom-framework/     Custom/ directory & extension framework
├── suitecrm-vardefs-and-relationships/    Vardefs & relationships
├── suitecrm-logic-hooks/                  Legacy logic hooks
├── suitecrm-process-api/                  Process API (8.x backend)
├── suitecrm-save-handlers/                Save Handlers (8.x backend)
├── suitecrm-record-mappers/               Record Mappers (8.x backend)
├── suitecrm-api-v8-oauth2/                API v8 & OAuth2
├── suitecrm-module-installer-packaging/   Module Installer & packaging
├── suitecrm-frontend-extension-88x-setup/ Frontend extension setup (8.8+)
├── suitecrm-frontend-migration-88x/       Frontend migration to 8.8+
├── suitecrm-frontend-actions-and-logic/   Frontend actions & logic
├── suitecrm-metadata-and-field-config/    Metadata & field configuration
├── suitecrm-repair-rebuild-admin/         Repair, Rebuild & Admin panel
├── suitecrm-debugging-and-logs/           Debugging & diagnostics
├── suitecrm-security-and-auth/            Security & authentication
├── suitecrm-testing-and-validation/       Testing & validation
├── suitecrm-deployment-and-release/       Deployment & release
└── suitecrm-performance-and-ops/          Performance & operations
```

## How Skills Are Triggered

Each skill has a `description` in its YAML frontmatter with specific trigger keywords. Examples:

| User prompt                         | Triggered skill                                    |
| ----------------------------------- | -------------------------------------------------- |
| "Add a custom field to Accounts"    | `suitecrm-vardefs-and-relationships`               |
| "Run code before saving a Contact"  | `suitecrm-save-handlers` or `suitecrm-logic-hooks` |
| "Build a frontend extension"        | `suitecrm-frontend-extension-88x-setup`            |
| "Call SuiteCRM from external app"   | `suitecrm-api-v8-oauth2`                           |
| "Package my changes for deployment" | `suitecrm-module-installer-packaging`              |

## Design Principles

1. **Narrow scope** — Each skill does one thing well
2. **Upgrade-safe** — Prefer `custom/`, extension framework, installable packages over core edits
3. **Version-aware** — Every skill states its version applicability
4. **Source-backed** — Every claim traces to official docs (see `SOURCE-MAP.md`)
5. **Boundary-aware** — Every skill states when NOT to use it
6. **Chainable** — Skills cross-reference each other for complex workflows

## Maintaining the Library

- To update a skill: edit its `SKILL.md` directly
- To add a skill: follow `AUTHORING-STANDARD.md`, update index files
- To remove a skill: delete its directory
- Commit `.qwen/skills/` to version control for team sharing

## Version Compatibility

| Version                  | Status                                                                            |
| ------------------------ | --------------------------------------------------------------------------------- |
| SuiteCRM 8.9.x           | **Baseline** — all skills tested against 8.9.x                                    |
| SuiteCRM 8.8.x           | **Minimum** — all skills compatible down to 8.8.0                                 |
| SuiteCRM 8.7.x and below | **Not guaranteed** — skills may reference legacy patterns that behave differently |

See `VERSION-MATRIX.md` for detailed per-topic compatibility.
