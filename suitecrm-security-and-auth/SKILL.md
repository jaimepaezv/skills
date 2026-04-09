---
name: suitecrm-security-and-auth
description: Implement secure SuiteCRM customizations, understand authentication, ACL, and avoid insecure code patterns. Use when working with OAuth2, access control, entry point validation, XSS prevention, or secure coding practices.
---

# SuiteCRM Security and Authentication

## Purpose
Guide secure customization of SuiteCRM 8, covering authentication (OAuth2 for API v8), access control (ACL), entry point validation, POST request handling, XSS prevention, and secure coding practices. Helps avoid common security pitfalls in custom code.

## Use this skill when
- Creating custom entry points or controllers
- Implementing OAuth2 authentication for API access
- Configuring access control roles and permissions
- Validating user input in custom code
- Handling POST requests in custom code
- Preventing XSS in custom fields or templates
- Securing custom frontend extensions
- Reviewing custom code for security vulnerabilities

## Do not use this skill when
- Configuring 2FA for users (admin feature)
- Implementing backend business logic (use `suitecrm-save-handlers`)
- Configuring outbound email OAuth (admin feature)

## Version applicability
SuiteCRM 8.8+, 8.9+

**Note**: SuiteCRM 8.9.1 and 8.9.3 addressed critical CVEs (SQL Injection, XSS, RCE, SSRF, Path Traversal, Open Redirect, Arbitrary File Upload, Access Control, Privilege Escalation)

## Inputs expected
- The customization being secured
- Authentication requirements (internal, API, external)
- Access control requirements (roles, teams)

## Procedure

### Step 1: Secure custom entry points

**Always** begin custom files with entry validation:
```php
<?php
if(!defined('sugarEntry') || !sugarEntry) die('Not A Valid Entry Point');
```

This prevents direct, unauthorized file access.

### Step 2: Handle POST requests safely

After processing POST requests in custom controllers/entry points, **always** redirect:
```php
<?php
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    // Process the POST data
    // ...
    // Redirect to prevent duplicate actions on refresh
    SugarApplication::redirect('index.php?module=Accounts&action=index');
    exit;
}
```

### Step 3: OAuth2 setup for API v8

Follow the API v8 OAuth2 setup (see `suitecrm-api-v8-oauth2`):
- Generate RSA key pair with correct permissions
- Set `oauth2_encryption_key` in `config.php`
- Enable Apache `mod_rewrite`

### Step 4: Access Control (ACL)

SuiteCRM's ACL system controls access to modules, fields, and operations:

- **Roles** define access levels (All, Group, Owner, None)
- **Users** are assigned to roles
- **Teams** control record-level visibility

**When creating custom code:**
- Check ACL before performing operations:
  ```php
  if (!$bean->ACLAccess('edit')) {
      die('Access Denied');
  }
  ```
- Respect team-based visibility
- Do not bypass ACL in custom code

### Step 5: Prevent XSS

- **Run "Remove XSS" repair** periodically from Admin panel
- **Sanitize user input** in custom entry points
- **Use parameterized queries** — never concatenate SQL
- **Avoid `{php}` tags in Smarty templates** — crash in Smarty 4 (8.8.1+) and are a security risk
- **Encode output** when rendering user-provided data

### Step 6: Secure custom vardefs

- Do not expose sensitive fields in Studio (`studio` => `hidden`)
- Use `source` => `'non-db'` for virtual fields that should not be persisted
- Validate field types match expected data

### Step 7: Secure Process API handlers

Process API handlers are protected by core ACL checks, but:
- Implement additional validation in `validate()` method
- Do not trust frontend-supplied data without server-side validation
- Log all Process API executions for audit

### Step 8: Secure frontend extensions

- Do not expose sensitive data in Angular components
- Validate API responses before using them
- Handle error states gracefully (do not expose stack traces)
- Do not hardcode credentials or API keys in frontend code

## Files, paths, and artifacts

### Key security paths
| Path | Purpose |
|---|---|
| `Api/V8/OAuth2/private.key` | OAuth2 private key (600 permissions) |
| `Api/V8/OAuth2/public.key` | OAuth2 public key (660 permissions) |
| `config.php` | `oauth2_encryption_key` |
| `logs/legacy/` | Security audit logs |

### Security-critical code patterns
| Pattern | Requirement |
|---|---|
| Entry point validation | `if(!defined('sugarEntry') || !sugarEntry) die('Not A Valid Entry Point');` |
| POST handling | Always redirect with `SugarApplication::redirect()` after processing |
| ACL checks | Check `$bean->ACLAccess('action')` before operations |
| SQL queries | Use Bean/BeanFactory; avoid raw SQL; use parameterized queries |
| User input | Sanitize and validate before use |
| Output encoding | Encode user-provided data when rendering |

## Validation
- All custom entry points have sugarEntry validation
- All POST handlers redirect after processing
- OAuth2 keys have correct permissions
- ACL checks are in place before operations
- XSS repair runs clean
- No credentials in source code
- Frontend extensions do not expose sensitive data

## Common pitfalls
- **Missing entry point validation**: Custom PHP files are directly accessible
- **Not redirecting after POST**: Page refresh triggers duplicate action
- **Hardcoded credentials**: Never store secrets in code or frontend
- **Raw SQL without parameterization**: SQL injection risk
- **Using {php} in Smarty**: Security risk and crashes Smarty 4 (8.8.1+)
- **Ignoring CVEs**: Keep SuiteCRM updated; 8.9.1 and 8.9.3 patched critical vulnerabilities
- **Exposing sensitive fields**: Set `studio` => `hidden` for internal-only fields

## Escalation / handoff
- → `suitecrm-api-v8-oauth2` for OAuth2 API authentication
- → `suitecrm-backend-custom-framework` for secure customization patterns
- → `suitecrm-debugging-and-logs` for investigating security incidents
- → `suitecrm-repair-rebuild-admin` for running XSS repair

## Examples
- "Create a custom entry point" → Add sugarEntry validation, handle POST with redirect
- "Check if a user can edit a record" → `$bean->ACLAccess('edit')`
- "Prevent XSS in custom field output" → Sanitize input, run XSS repair
- "Secure a Process API handler" → Implement validate(), log executions
