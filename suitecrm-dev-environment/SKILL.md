---
name: suitecrm-dev-environment
description: Set up the SuiteCRM 8.8+ development environment including frontend tooling, backend prerequisites, and local workflow. Use when configuring PHP, Node.js, Yarn, Angular CLI, building frontend extensions, or preparing a dev environment.
---

# SuiteCRM Development Environment

## Purpose
Guide the setup of a SuiteCRM 8.8+ development environment, including PHP, Node.js, Yarn, Angular CLI prerequisites, frontend build tooling, and local development workflow.

## Use this skill when
- Setting up a new development environment for SuiteCRM 8.8+
- Installing frontend build dependencies (yarn, Angular CLI)
- Configuring PHP for backend development
- Troubleshooting build tooling issues
- Preparing for frontend extension development

## Do not use this skill when
- Working on SuiteCRM 8.7 or earlier (different tooling)
- Configuring production deployment (use `suitecrm-deployment-and-release`)
- Developing backend-only customizations (may not need frontend tooling)

## Version applicability
SuiteCRM 8.8+ (frontend tooling required only for frontend extension development)

## Inputs expected
- Target SuiteCRM version (8.8.x or 8.9.x)
- Whether frontend extension development is needed
- Current system state (OS, existing PHP/Node.js versions)

## Procedure

### Step 1: Install backend prerequisites

**PHP**
- Supported: PHP 8.1, 8.2, 8.3 (8.3 fully optimized from 8.8.0)
- Required extensions: standard SuiteCRM requirements (mysqli/pdo_mysql, gd, curl, mbstring, xml, zip, etc.)
- Verify: `php -v`

**Database**
- 8.8.x: MariaDB 10.5/10.6/10.11 or MySQL 5.7/8.0
- 8.9.x: MariaDB 10.6/10.11/11.4/11.8 or MySQL 8.0/8.4

### Step 2: Install frontend tooling (frontend development only)

**Node.js**
- Minimum: Node.js 20.11.1
- Verify: `node -v`

**Yarn**
- Minimum: Yarn 4.5.0 (4.10.3+ required for 8.9.2+)
- Verify: `yarn -v`

**Angular CLI**
- Version: Angular CLI ^18
- Verify: `ng --version`

### Step 3: Install SuiteCRM frontend dependencies

From the SuiteCRM root directory:
```bash
yarn install
```
This is needed only once or after upgrading to a new SuiteCRM version.

### Step 4: Build core packages (before building extensions)

```bash
yarn merge-angular-json   # Generates root angular.json (auto-generated, not in VCS)
yarn build                # Builds core + shell
# Or individually:
yarn build:core
yarn build:shell
```

### Step 5: Set up a frontend extension (if applicable)

1. Copy `extensions/defaultExt` to `extensions/<your-ext-name>`
2. Replace all instances of `defaultExt` with your extension name
3. Update `webpack.config.js`: `uniqueName`, `filename`, `exposes`
4. Update `angular.json`: set `outputPath` to `/extensions/<name>/Resources/public`
5. Update `config/extension.php`: set `remote_entry`, `remote_name`, `enabled => false`
6. Update `app/src/index.html`: icon link `href`
7. Run `yarn merge-angular-json`
8. Build extension: `yarn build-dev:extension <name>`
9. Set `enabled => true` in `config/extension.php`
10. Refresh browser, verify console message

### Step 6: Set up backend development

- Symfony autowiring and DI for backend extensions
- Backend code in `extensions/<name>/backend/` is auto-loaded
- Ensure PHP 8.3 for full optimization
- No special build step needed for backend-only extensions

## Files, paths, and artifacts

### Key directories
| Path | Purpose |
|---|---|
| SuiteCRM root | Application root |
| `extensions/defaultExt/` | Template for frontend extensions |
| `core/app/core/src/lib/common/` | Common library (8.8+) |
| `core/angular/base-angular.json` | Base Angular config template |
| `Api/V8/OAuth2/` | OAuth2 key files |
| `logs/legacy/` | Log files (8.8.0+) |

### Key commands
| Command | Purpose |
|---|---|
| `yarn install` | Install frontend dependencies |
| `yarn merge-angular-json` | Generate root angular.json |
| `yarn build` | Build core + shell |
| `yarn build:core` | Build core only |
| `yarn build:shell` | Build shell only |
| `yarn build:extension <name>` | Build extension (production) |
| `yarn build-dev:extension <name>` | Build extension (dev/watch) |
| `php bin/console cache:clear` | Clear Symfony cache |

## Validation
- `php -v` shows supported PHP version
- `node -v` shows 20.11.1+
- `yarn -v` shows 4.5.0+ (4.10.3+ for 8.9.2+)
- `ng --version` shows Angular 18
- `yarn build:extension <name>` completes without errors
- Extension console message appears on browser refresh

## Common pitfalls
- **Building extensions before core**: Always run `yarn build` before building extensions if core was modified
- **Using old Yarn version**: Yarn 4.10.3+ required for 8.9.2+
- **Tracking angular.json in VCS**: It's auto-generated from 8.8.0; do not commit
- **Wrong common library import path**: Use `'core'` not `'common'` in 8.8+
- **Missing `yarn merge-angular-json`**: Required before building if angular.json is missing
- **Not building core before extensions**: Extensions depend on core being built first

## Escalation / handoff
- → `suitecrm-frontend-extension-88x-setup` for detailed extension setup
- → `suitecrm-frontend-migration-88x` for migrating pre-8.8 extensions
- → `suitecrm-version-compatibility` for version requirements
- → `suitecrm-architecture-map` for understanding where changes belong

## Examples
- "Set up my local environment for SuiteCRM 8.9 frontend development" → Follow Steps 1-4
- "I copied defaultExt but my extension won't build" → Check Step 5, verify all name replacements
- "Do I need Angular CLI for backend-only changes?" → No; only needed for frontend extension development
