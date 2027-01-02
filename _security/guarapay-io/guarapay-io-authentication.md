---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: GuaraPay Authentication
name_suffix: Authentication
oauth_flows: []
overview: GuaraPay declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: GuaraPay
provider_slug: guarapay-io
scheme_count: 4
schemes:
- applies_to: https://mcp.guarapay.io
  authorization_url: https://app.guarapay.io/auth/mcp
  dynamic_client_registration: true
  flows:
  - authorizationCode
  name: OAuth 2.1 (MCP authorization)
  pkce: S256
  scopes:
  - mcp
  token_lifetime: 90 days
  token_url: https://api.guarabank.com/oauth/token
  type: oauth2
- header:
  - x-api-key
  - 'Authorization: Bearer'
  in: header
  name: Agent token
  note: Created by the account holder in the app; shown once; lives 90 days; revocable; works only for the MCP server.
  type: apiKey
- applies_to: https://api.guarabank.com/api/v1/partner/mcp
  header:
  - x-api-key
  in: header
  name: Partner API key
  type: apiKey
- grant_type: urn:workos:agent-auth:grant-type:claim
  name: Agent sign-up claim grant
  note: 'Documented agent registration: POST /agent/identity then poll /oauth/token with the claim_token (not exercised by this pass).'
  type: oauth2
slug: guarapay-io-authentication
source_filename: guarapay-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: GuaraPay authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://guarapay.io/auth.md\ndocs: https://guarapay.io/auth.md\nschemes:\n- type: oauth2\n  name: OAuth 2.1 (MCP authorization)\n  flows:\n  - authorizationCode\n  pkce: S256\n  dynamic_client_registration: true\n  authorization_url: https://app.guarapay.io/auth/mcp\n  token_url: https://api.guarabank.com/oauth/token\n  scopes:\n  - mcp\n  token_lifetime: 90 days\n  applies_to: https://mcp.guarapay.io\n- type: apiKey\n  name: Agent token\n  in: header\n  header:\n  - x-api-key\n  - 'Authorization: Bearer'\n  note: Created by the account holder in the app; shown once; lives 90 days; revocable; works only for the MCP server.\n- type: apiKey\n  name: Partner API key\n  in: header\n  header:\n  - x-api-key\n  applies_to: https://api.guarabank.com/api/v1/partner/mcp\n- type: oauth2\n  name: Agent sign-up claim grant\n  grant_type: urn:workos:agent-auth:grant-type:claim\n  note: 'Documented agent registration:\
  \ POST /agent/identity then poll /oauth/token with the claim_token (not exercised by\n    this pass).'\ndiscovery:\n- https://api.guarabank.com/.well-known/oauth-protected-resource\n- https://api.guarabank.com/.well-known/oauth-authorization-server\n- https://guarapay.io/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/guarapay-io/authentication/guarapay-io-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Payments
- Virtual Cards
- Cards
- Stablecoins
- Cryptocurrency
- MCP
- AI Agents
- Agentic Payments
- Fintech
---
