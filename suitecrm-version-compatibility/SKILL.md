---
name: suitecrm-version-compatibility
description: Check SuiteCRM version-specific features, breaking changes, and compatibility between 8.8.x and 8.9.x. Use when determining what changed between versions, checking feature availability, or verifying compatibility before upgrading.
---

# SuiteCRM Version Compatibility

## Purpose
Provide a reference for version-specific features, breaking changes, and compatibility between SuiteCRM 8.8.x and 8.9.x. Help the agent make version-aware decisions when implementing customizations.

## Use this skill when
- Checking if a feature exists in the target SuiteCRM version
- Planning an upgrade from 8.8.x to 8.9.x
- Determining whether a customization pattern is available in the target version
- Understanding breaking changes between versions

## Do not use this skill when
- Planning the upgrade execution (use `suitecrm-upgrade-planning`)
- Checking general architecture (use `suitecrm-architecture-map`)

## Version applicability
Baseline: SuiteCRM 8.9.x | Minimum: SuiteCRM 8.8.0

## Inputs expected
- Target SuiteCRM version (8.8.x or 8.9.x)
- The specific feature or mechanism being checked
- Current version if upgrading

## Procedure

### Step 1: Check the version matrix
Refer to `VERSION-MATRIX.md` in this library's root for the full per-topic matrix.

### Step 2: Identify breaking changes for the target version

#### Breaking changes in 8.8.0
- `angular.json` is now auto-generated; **not tracked in VCS**
- Common library relocated: `core/app/common` → `core/app/core/src/lib/common/`
- Import paths: `'common'` → `'core'`
- Log path: `<root>/public/legacy` → `<root>/logs/legacy`
- Subpanel button widget config key: `insightWidget` → `subpanelWidget`
- 2FA TOTP secrets and backup codes now use new DB encoding (reset required when upgrading from 8.8-beta)
- Zone.js disabled (`provideExperimentalZonelessChangeDetection`)
- `{php}` tags in Smarty 4 templates crash the engine (8.8.1+)

#### Breaking changes in 8.9.x
- Legacy cron scheduler replaced by `php bin/console schedulers:run`
- No automatic migration for legacy `uploads/` files to new media storage
- Email Marketing: `inactive` records changed to `draft`, `type` set to `Legacy`
- IE 11 support dropped (except compatibility mode, which was already unsupported)
- MariaDB 10.5 and MySQL 5.7 support dropped

### Step 3: Identify new features

#### New in 8.8.0
- Save Handlers (modern replacement for before_save/after_save hooks)
- Record Mappers (data format translation)
- Angular 18
- PHP 8.3 support
- 2FA (TOTP)
- Outbound Email OAuth (8.8.1)
- Compact Record View, redesigned Subpanels
- Expanded field logic triggers: `onDependencyChange`, `onAnyLogic`, `onFieldInitialize`

#### New in 8.9.x
- Media Storage System (Local, AWS S3, Azure Blob)
- File and Attachment field types
- Multi-Relate field type
- Squire HTML Editor (replaced legacy HTML editor)
- `initDefaultProcess`, `asyncValidators`, dynamic footnotes, `activeOn`
- Campaigns & Email Marketing redesign
- New schedulers: Queue Email Marketing, Send Campaign Emails, Clean Up Temporary Files
- Default Outbound Email configuration
- Relate field enhancements (confirmation modals, filterOnEmpty, preset criteria)

### Step 4: Verify compatibility requirements

| Requirement | 8.8.x | 8.9.x |
|---|---|---|
| PHP | 8.1, 8.2, 8.3 | 8.1, 8.2, 8.3 |
| Node.js | 20.11.1+ | 20.11.1+ |
| Yarn | 4.5.0+ | 4.5.0+ (4.10.3+ for 8.9.2+) |
| MariaDB | 10.5, 10.6, 10.11 | 10.6, 10.11, 11.4, 11.8 |
| MySQL | 5.7, 8.0 | 8.0, 8.4 |
| Angular CLI | ^18 | ^18 |

## Files, paths, and artifacts
- `VERSION-MATRIX.md` in this library root — full matrix
- `config.php` — check `suitecrm_version` key
- `Api/V8/OAuth2/private.key` — OAuth2 setup (both versions)
- `logs/legacy/` — log files (8.8.0+); previously `public/legacy/`

## Validation
- The target version supports the required features
- Breaking changes have been addressed
- Compatibility requirements are met (PHP, Node.js, DB)

## Common pitfalls
- **Assuming 8.8 features work on 8.7**: Save Handlers, Record Mappers, and the 8.8 frontend architecture are not available before 8.8.0
- **Using legacy cron in 8.9**: `cron.php` entrypoint is replaced by `php bin/console schedulers:run`
- **Not updating import paths after migration**: `'common'` → `'core'` in frontend code
- **Using Yarn 4.5.0 on 8.9.2+**: Minimum is 4.10.3 from 8.9.2
- **Assuming new 8.9 field types exist in 8.8**: File, Attachment, and Multi-Relate types are 8.9-only

## Escalation / handoff
- → `suitecrm-upgrade-planning` for executing the upgrade
- → `suitecrm-frontend-migration-88x` for migrating frontend extensions to 8.8+
- → `suitecrm-architecture-map` for general architecture understanding

## Examples
- "Does Save Handlers work on SuiteCRM 8.7?" → No; introduced in 8.8.0. Use legacy logic hooks.
- "Can I use Multi-Relate fields on 8.8?" → No; introduced in 8.9.
- "What PHP versions does 8.9 support?" → PHP 8.1, 8.2, 8.3 (same as 8.8).
- "What's the minimum Yarn version for 8.9.2?" → Yarn 4.10.3.
