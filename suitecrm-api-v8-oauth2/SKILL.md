---
name: suitecrm-api-v8-oauth2
description: Integrate with SuiteCRM API v8 using OAuth2 authentication. Use when building external integrations, consuming REST endpoints, managing OAuth2 tokens, or working with JSON:API-compliant requests to SuiteCRM.
---

# SuiteCRM API v8 and OAuth2

## Purpose
Guide integration with SuiteCRM's API v8 — a RESTful, JSON:API 1.0-compliant API secured by OAuth2 authentication. Cover endpoint structure, OAuth2 setup, request/response format, pagination, filtering, and safe integration patterns.

## Use this skill when
- Building an external application that reads/writes SuiteCRM data
- Consuming SuiteCRM REST endpoints programmatically
- Setting up OAuth2 authentication for API access
- Querying records with filtering, sorting, or pagination
- Creating, updating, or deleting records via API
- Accessing module metadata or field definitions via API

## Do not use this skill when
- Customizing SuiteCRM internally (use backend/frontend extension skills)
- Configuring outbound email OAuth (admin feature, not API v8)
- Implementing Process API handlers (internal backend mechanism)

## Version applicability
SuiteCRM 8.8+, 8.9+

## Inputs expected
- SuiteCRM instance URL
- OAuth2 credentials (client_id, client_secret)
- User credentials (for Password grant) or just client credentials (for Client Credentials grant)
- Target module(s) and operation(s)

## Procedure

### Step 1: Set up OAuth2 server prerequisites

1. **Generate RSA key pair** in `/Api/V8/OAuth2/`:
   ```bash
   openssl genrsa -out private.key 2048
   openssl rsa -in private.key -pubout -out public.key
   ```
2. **Set permissions**:
   - `private.key`: `600` (owner read/write only)
   - `public.key`: `660` (owner read/write, group read)
   - Ownership: `www-data:www-data`
3. **Configure encryption key** in `config.php`:
   ```php
   'oauth2_encryption_key' => '<your-secure-random-string>',
   ```
4. **Enable Apache `mod_rewrite`** with `AllowOverride All` in SuiteCRM directory

### Step 2: Obtain an access token

**Password Grant** (user-specific access):
```http
POST {{suitecrm.url}}/Api/access_token
Content-Type: application/json

{
  "grant_type": "password",
  "client_id": "<GUID>",
  "client_secret": "<SHA256>",
  "username": "<user>",
  "password": "<password>"
}
```

**Client Credentials Grant** (application-level access):
```http
POST {{suitecrm.url}}/Api/access_token
Content-Type: application/json

{
  "grant_type": "client_credentials",
  "client_id": "<GUID>",
  "client_secret": "<SHA256>"
}
```

Response:
```json
{
  "token_type": "Bearer",
  "expires_in": 3600,
  "access_token": "<jwt-token>",
  "refresh_token": "<refresh-token>"
}
```

### Step 3: Use API endpoints

**Base URL**: `{{suitecrm.url}}/Api/V8/`

| Endpoint | Method | Purpose |
|---|---|---|
| `/meta/modules` | GET | List available modules |
| `/meta/fields/{moduleName}` | GET | Get field metadata for a module |
| `/module/{moduleName}/{id}` | GET | Get single record |
| `/module/{moduleName}` | GET | List records |
| `/module` | POST | Create record |
| `/module` | PATCH | Update record |
| `/module/{moduleName}/{id}` | DELETE | Delete record |
| `/module/{moduleName}/{id}/relationships/{linkFieldName}` | GET/POST | Get/create relationships |
| `/module/{moduleName}/{id}/relationships/{linkFieldName}/{relatedBeanId}` | DELETE | Remove relationship |
| `/logout` | POST | Logout |

### Step 4: Create a record

```http
POST {{suitecrm.url}}/Api/V8/module
Authorization: Bearer <token>
Content-Type: application/json

{
  "data": {
    "type": "Accounts",
    "attributes": {
      "name": "Test account",
      "account_type": "Customer"
    }
  }
}
```

### Step 5: Update a record

```http
PATCH {{suitecrm.url}}/Api/V8/module
Authorization: Bearer <token>
Content-Type: application/json

{
  "data": {
    "type": "Accounts",
    "id": "11a71596-83e7-624d-c792-5ab9006dd493",
    "attributes": {
      "name": "Updated name"
    }
  }
}
```

### Step 6: Query with pagination, sort, and filter

```http
GET {{suitecrm.url}}/Api/V8/module/Accounts?fields[Accounts]=name,account_type&page[number]=3&page[size]=10&sort=-name&filter[account_type][eq]=Customer
Authorization: Bearer <token>
```

**Pagination parameters**:
- `page[number]`: Page index
- `page[size]`: Items per page
- Response includes `meta.total-pages` and `links` (first, prev, next, last)

**Sorting**:
- `?sort=field` (ASC)
- `?sort=-field` (DESC)
- Single-field sorting only

**Filtering**:
- `?filter[field][operator]=value`
- `?filter[operator]=and` or `or` for logical grouping
- Supported operators: `eq`, `neq`, `gt`, `gte`, `lt`, `lte`

### Step 7: Handle response format

```json
{
  "data": {
    "type": "Accounts",
    "id": "11a71596-83e7-624d-c792-5ab9006dd493",
    "attributes": {
      "name": "Test account",
      "account_type": "Customer"
    },
    "relationships": {
      "contacts": {
        "data": [
          { "type": "Contacts", "id": "<uuid>" }
        ]
      }
    }
  },
  "meta": {
    "total-pages": 54
  },
  "links": {
    "first": "...",
    "prev": "...",
    "next": "...",
    "last": "..."
  }
}
```

## Files, paths, and artifacts

### Key paths
| Path | Purpose |
|---|---|
| `Api/V8/OAuth2/private.key` | OAuth2 private key |
| `Api/V8/OAuth2/public.key` | OAuth2 public key |
| `config.php` | `oauth2_encryption_key` setting |
| `/Api/V8/` | API base URL |

### Scopes
- Scopes are **not implemented** in SuiteCRM API v8

## Validation
- OAuth2 keys have correct permissions (600/660) and ownership (www-data)
- `oauth2_encryption_key` is set in `config.php`
- Access token is obtained successfully
- API endpoints return JSON:API-compliant responses
- Pagination, sorting, and filtering work as expected

## Common pitfalls
- **Wrong key permissions**: `private.key` must be 600; too-open permissions will cause failures
- **Missing oauth2_encryption_key**: Required in `config.php`
- **No mod_rewrite**: Apache must have `mod_rewrite` enabled with `AllowOverride All`
- **Assuming scopes work**: Scopes are not implemented in SuiteCRM API v8
- **Multi-field sorting**: Only single-field sorting is supported
- **Not handling token expiry**: Tokens expire; implement refresh logic

## Escalation / handoff
- → `suitecrm-security-and-auth` for OAuth2 security best practices
- → `suitecrm-record-mappers` for data format translation affecting API payloads
- → `suitecrm-vardefs-and-relationships` for understanding field definitions exposed via API

## Examples
- "Get all Accounts of type Customer" → `GET /Api/V8/module/Accounts?filter[account_type][eq]=Customer`
- "Create a Contact linked to an Account" → `POST /Api/V8/module` with relationship data
- "Get metadata for Contacts module" → `GET /Api/V8/meta/fields/Contacts`
- "Delete a record" → `DELETE /Api/V8/module/Contacts/{id}`
