---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Actimate Authentication
name_suffix: Authentication
oauth_flows: []
overview: Actimate declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Actimate
provider_slug: actimateai-io
scheme_count: 2
schemes:
- applies_to: https://app.actimateai.io/mcp
  authorization_endpoint: https://clerk.actimateai.io/oauth/authorize
  bearer_methods:
  - header
  challenge: 'HTTP 401 with WWW-Authenticate: Bearer resource_metadata="https://app.actimateai.io/.well-known/oauth-protected-resource/mcp" (probed 2026-12-24)'
  device_authorization_endpoint: https://clerk.actimateai.io/oauth/device_authorization
  dynamic_client_registration: true
  entitlement: Without an active Pro subscription the server returns HTTP 403 with the message 'MCP access is not enabled for this account.' (plugin README)
  grant_types:
  - authorization_code
  - refresh_token
  - urn:ietf:params:oauth:grant-type:device_code
  issuer: https://clerk.actimateai.io
  jwks_uri: https://clerk.actimateai.io/.well-known/jwks.json
  name: actimate_mcp_oauth
  pkce:
  - S256
  registration_endpoint: https://clerk.actimateai.io/oauth/register
  revocation_endpoint: https://clerk.actimateai.io/oauth/token/revoke
  scopes:
  - openid
  - profile
  - email
  token_endpoint: https://clerk.actimateai.io/oauth/token
  token_endpoint_auth_methods:
  - client_secret_basic
  - none
  - client_secret_post
  type: oauth2
- applies_to: '@actimate-ai/cli'
  flow: device_code
  name: actimate_cli_device_login
  note: actimate auth login prints a short code to approve in the browser; default requests read and write access, --profile read-only requests read-only access (www.actimate.io/developers).
  type: oauth2
slug: actimateai-io-authentication
source_filename: actimateai-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://app.actimateai.io/.well-known/oauth-protected-resource/mcp\n- https://app.actimateai.io/.well-known/oauth-authorization-server\n- https://github.com/ActimateAI/actimate-plugin\n- https://www.actimate.io/developers\ndocs: https://www.actimate.io/developers\nsummary: \"The hosted MCP server is an OAuth 2.1 protected resource (Bearer token in the Authorization header) whose authorization server is Clerk at clerk.actimateai.io; authorization code with PKCE (S256), dynamic client registration and refresh tokens; the CLI signs in with the device-code grant. There is no API key. An active Actimate Pro subscription is required.\"\nschemes:\n- name: actimate_mcp_oauth\n  type: oauth2\n  applies_to: https://app.actimateai.io/mcp\n  bearer_methods: [header]\n  issuer: https://clerk.actimateai.io\n  authorization_endpoint: https://clerk.actimateai.io/oauth/authorize\n  token_endpoint: https://clerk.actimateai.io/oauth/token\n\
  \  revocation_endpoint: https://clerk.actimateai.io/oauth/token/revoke\n  device_authorization_endpoint: https://clerk.actimateai.io/oauth/device_authorization\n  registration_endpoint: https://clerk.actimateai.io/oauth/register\n  jwks_uri: https://clerk.actimateai.io/.well-known/jwks.json\n  grant_types: [authorization_code, refresh_token, 'urn:ietf:params:oauth:grant-type:device_code']\n  pkce: [S256]\n  token_endpoint_auth_methods: [client_secret_basic, none, client_secret_post]\n  dynamic_client_registration: true\n  scopes: [openid, profile, email]\n  challenge: 'HTTP 401 with WWW-Authenticate: Bearer resource_metadata=\"https://app.actimateai.io/.well-known/oauth-protected-resource/mcp\" (probed 2026-12-24)'\n  entitlement: \"Without an active Pro subscription the server returns HTTP 403 with the message 'MCP access is not enabled for this account.' (plugin README)\"\n- name: actimate_cli_device_login\n  type: oauth2\n  flow: device_code\n  applies_to: '@actimate-ai/cli'\n  note:\
  \ \"actimate auth login prints a short code to approve in the browser; default requests read and write access, --profile read-only requests read-only access (www.actimate.io/developers).\"\n"
source_yaml_url: https://artifacts.apis.io/actimateai-io/authentication/actimateai-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Productivity
- ADHD
- Habit Tracking
- Task Management
- MCP
- Artificial Intelligence
- CLI
---
