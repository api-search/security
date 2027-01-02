---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Onlay Authentication
name_suffix: Authentication
oauth_flows: []
overview: Onlay declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Onlay
provider_slug: onlay-io
scheme_count: 3
schemes:
- authorization_url: https://api.onlay.io/oauth/authorize
  flows:
  - authorization_code
  name: OAuth 2.0 (MCP)
  note: Access token lasts an hour and is renewed silently; an app unused for a month must sign in again.
  pkce: S256
  registration_url: https://api.onlay.io/oauth/register
  revocation_url: https://api.onlay.io/oauth/revoke
  scopes:
  - documents
  token_endpoint_auth: none
  token_url: https://api.onlay.io/oauth/token
  type: oauth2
- header: 'Authorization: Bearer <key>'
  issued_at: https://app.onlay.io/keys
  key_prefix: onlay_
  name: API key
  note: Keys never expire and are revoked in the dashboard. The CLI also obtains a key via a device-code sign-in at https://app.onlay.io/device.
  scheme: bearer
  type: http
- env: ONLAY_DEPLOY_KEY
  name: Deploy key
  note: Per-app CI key that can register deploys for that app and nothing else.
  type: apiKey
slug: onlay-io-authentication
source_filename: onlay-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://onlay.io/docs.md (Sign in and keys; MCP server); https://api.onlay.io/.well-known/oauth-authorization-server\ndocs: https://onlay.io/docs#sign-in\nschemes:\n- name: OAuth 2.0 (MCP)\n  type: oauth2\n  flows:\n  - authorization_code\n  pkce: S256\n  authorization_url: https://api.onlay.io/oauth/authorize\n  token_url: https://api.onlay.io/oauth/token\n  registration_url: https://api.onlay.io/oauth/register\n  revocation_url: https://api.onlay.io/oauth/revoke\n  scopes:\n  - documents\n  token_endpoint_auth: none\n  note: Access token lasts an hour and is renewed silently; an app unused for a month must sign in again.\n- name: API key\n  type: http\n  scheme: bearer\n  header: 'Authorization: Bearer <key>'\n  key_prefix: onlay_\n  issued_at: https://app.onlay.io/keys\n  note: Keys never expire and are revoked in the dashboard. The CLI also obtains a key via a device-code sign-in\n    at https://app.onlay.io/device.\n-\
  \ name: Deploy key\n  type: apiKey\n  env: ONLAY_DEPLOY_KEY\n  note: Per-app CI key that can register deploys for that app and nothing else.\nsummary: Publishing needs an API key or an OAuth token; reading, commenting and editing a shared document never\n  do.\n"
source_yaml_url: https://artifacts.apis.io/onlay-io/authentication/onlay-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Documents
- Collaboration
- Feedback
- AI Agents
- MCP
- Markdown
- Publishing
---
