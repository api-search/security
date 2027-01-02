---
anonymous_access: false
api_key_in: []
api_specs:
- filename: files-fm-app-api-openapi.yml
  format: yaml
  label: Files.fm App API
  slug: files-fm-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/files-fm/openapi/files-fm-app-api-openapi.yml
- filename: files-fm-auth-session-api-openapi.yml
  format: yaml
  label: Files.fm Auth & Session API
  slug: files-fm-auth-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/files-fm/openapi/files-fm-auth-session-api-openapi.yml
- filename: files-fm-calendar-api-openapi.yml
  format: yaml
  label: Files.fm Calendar API
  slug: files-fm-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/files-fm/openapi/files-fm-calendar-api-openapi.yml
- filename: files-fm-dms-api-openapi.yml
  format: yaml
  label: Files.fm DMS API
  slug: files-fm-dms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/files-fm/openapi/files-fm-dms-api-openapi.yml
- filename: files-fm-e-signature-api-openapi.yml
  format: yaml
  label: Files.fm E Signature API
  slug: files-fm-e-signature-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/files-fm/openapi/files-fm-e-signature-api-openapi.yml
- filename: files-fm-encryption-e2e-api-openapi.yml
  format: yaml
  label: Files.fm Encryption (E2E) API
  slug: files-fm-encryption-e2e-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/files-fm/openapi/files-fm-encryption-e2e-api-openapi.yml
- filename: files-fm-files-api-openapi.yml
  format: yaml
  label: Files.fm Files API
  slug: files-fm-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/files-fm/openapi/files-fm-files-api-openapi.yml
- filename: files-fm-folders-api-openapi.yml
  format: yaml
  label: Files.fm Folders API
  slug: files-fm-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/files-fm/openapi/files-fm-folders-api-openapi.yml
- filename: files-fm-mcp-api-openapi.yml
  format: yaml
  label: Files.fm MCP API
  slug: files-fm-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/files-fm/openapi/files-fm-mcp-api-openapi.yml
- filename: files-fm-recycle-bin-api-openapi.yml
  format: yaml
  label: Files.fm Recycle Bin API
  slug: files-fm-recycle-bin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/files-fm/openapi/files-fm-recycle-bin-api-openapi.yml
- filename: files-fm-search-api-openapi.yml
  format: yaml
  label: Files.fm Search API
  slug: files-fm-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/files-fm/openapi/files-fm-search-api-openapi.yml
- filename: files-fm-sharing-previews-api-openapi.yml
  format: yaml
  label: Files.fm Sharing & Previews API
  slug: files-fm-sharing-previews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/files-fm/openapi/files-fm-sharing-previews-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 6
method: searched
name: Files.fm Authentication
name_suffix: Authentication
oauth_flows: []
overview: Files.fm declares 6 security scheme(s) across its OpenAPI definitions.
provider_name: Files.fm
provider_slug: files-fm
scheme_count: 6
schemes:
- evidence: API access token | `user` + `user_access_token` (GET or POST) | Token for a user or dedicated service account. Generate/revoke at `https://files.fm/account#api_keys`. Recommended for automation.
  in: query or form body
  name: user + user_access_token
  type: apiKey
- evidence: 'HTTP Basic authentication | `Authorization: Basic base64(user:pass)` header'
  scheme: basic
  type: http
- evidence: Username or email + password. Supported for compatibility; avoid putting secrets in URLs/logs.
  in: query or form body
  name: user + pass
  type: apiKey
- evidence: Existing session cookie | Standard `PHPSESSID` cookie from a prior login
  in: cookie or query
  name: PHPSESSID / SessionID
  type: apiKey
- evidence: Sign in with OAuth (recommended). Add the server without a credential header. The client discovers the authorization server, registers itself, and opens the Files.fm sign-in and consent page.
  scope: MCP server only (https://files.fm/mcp)
  scopes_ref: scopes/files-fm-scopes.yml
  type: oauth2
- evidence: Google OAuth | `google_token` + `google_email` (GET or POST) | Verified ID token.
  name: Google OAuth ID token / Apple SSO code
  type: federated
slug: files-fm-authentication
source_filename: files-fm-authentication.yml
source_heading: Authentication Profile
source_url: https://api.files.fm/api/docs/filesfm_api_v2.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://api.files.fm/api/docs/filesfm_api_v2.md\ndocs: https://api.files.fm/api/docs/filesfm_api_v2.md\nsources:\n- https://api.files.fm/api/docs/filesfm_api_v2.md\n- https://api.files.fm/api/docs/filesfm_mcp.md\n- https://api.files.fm/api/docs/filesfm_api_dvs_tasks.md\n- https://api.files.fm/api/docs/filesfm_api_storage.md\nschemes:\n- type: apiKey\n  name: user + user_access_token\n  in: query or form body\n  evidence: \"API access token | `user` + `user_access_token` (GET or POST) | Token for a user or dedicated service account. Generate/revoke at `https://files.fm/account#api_keys`. Recommended for automation.\"\n- type: http\n  scheme: basic\n  evidence: \"HTTP Basic authentication | `Authorization: Basic base64(user:pass)` header\"\n- type: apiKey\n  name: user + pass\n  in: query or form body\n  evidence: \"Username or email + password. Supported for compatibility; avoid putting secrets in URLs/logs.\"\n- type: apiKey\n\
  \  name: PHPSESSID / SessionID\n  in: cookie or query\n  evidence: \"Existing session cookie | Standard `PHPSESSID` cookie from a prior login\"\n- type: oauth2\n  scope: MCP server only (https://files.fm/mcp)\n  evidence: \"Sign in with OAuth (recommended). Add the server without a credential header. The client discovers the authorization server, registers itself, and opens the Files.fm sign-in and consent page.\"\n  scopes_ref: scopes/files-fm-scopes.yml\n- type: federated\n  name: Google OAuth ID token / Apple SSO code\n  evidence: \"Google OAuth | `google_token` + `google_email` (GET or POST) | Verified ID token.\"\ntwo_factor: \"If the account requires 2FA, a successful credential check does not immediately grant a session.\"\nadmin_controls: In a business account the company administrator can turn API keys, AI API keys and FTP keys off for all users or chosen users.\nnote: Spec securitySchemes are basicAuth, cookieSession, apiKeyBearer and mcpBearerAuth. DVS actions take user and\
  \ user_access_token in the JSON body. Account creation via api/register.php is disabled.\n"
source_yaml_url: https://artifacts.apis.io/files-fm/authentication/files-fm-authentication.yml
summary_line: 6 schemes
tags:
- Cloud Storage
- File Sharing
- Document Management
- WebDAV
- MCP
- Latvia
- Company
---
