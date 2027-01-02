---
anonymous_access: false
api_key_in: []
api_specs:
- filename: corespeed-io-openapi-generated.yml
  format: yaml
  label: CoreSpeed API
  slug: corespeed-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corespeed-io/openapi/_ae-authored/corespeed-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: CoreSpeed Authentication
name_suffix: Authentication
oauth_flows: []
overview: CoreSpeed declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: CoreSpeed
provider_slug: corespeed-io
scheme_count: 3
schemes:
- applies_to: POST /mcp only
  authorization_endpoint: https://login.corespeed.io/oauth2/authorize
  authorization_server: https://login.corespeed.io
  flows:
  - authorization_code + PKCE (S256)
  - refresh_token
  - device_code
  - token-exchange
  name: MCP OAuth (browser sign-in)
  registration_endpoint: https://login.corespeed.io/oauth2/register
  scopes:
  - email
  - offline_access
  - openid
  - profile
  token_endpoint: https://login.corespeed.io/oauth2/token
  type: oauth2
- name: Bearer credential
  note: 'Authorization: Bearer takes an MCP OAuth token, a session JWT, or an API key.'
  scheme: bearer
  type: http
- in: header
  name: x-api-key
  note: Takes API keys only (sk-cs- member keys, sk-cs-space- space keys). Keys can carry a monthly spend cap, an expiry, permissions and a scope.
  type: apiKey
slug: corespeed-io-authentication
source_filename: corespeed-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: CoreSpeed authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource:\n- https://corespeed.io/docs/authentication\n- https://api.corespeed.io/.well-known/oauth-protected-resource/mcp\n- https://login.corespeed.io/.well-known/oauth-authorization-server\ndocs: https://corespeed.io/docs/authentication\nsummary: 'Every request resolves to one caller inside one organization. Four credentials: an MCP OAuth token (browser sign-in, accepted only on POST /mcp, audience-bound per RFC 8707), a member API key (sk-cs-), a space API key (sk-cs-space-; older keys sk-csa-), and a session JWT held by CoreSpeed''s own apps. GET /health, GET /version, the server card and the protected-resource metadata are unauthenticated.'\nschemes:\n- type: oauth2\n  name: MCP OAuth (browser sign-in)\n  flows:\n  - authorization_code + PKCE (S256)\n  - refresh_token\n  - device_code\n  - token-exchange\n  authorization_server: https://login.corespeed.io\n  authorization_endpoint: https://login.corespeed.io/oauth2/authorize\n\
  \  token_endpoint: https://login.corespeed.io/oauth2/token\n  registration_endpoint: https://login.corespeed.io/oauth2/register\n  scopes:\n  - email\n  - offline_access\n  - openid\n  - profile\n  applies_to: POST /mcp only\n- type: http\n  scheme: bearer\n  name: Bearer credential\n  note: 'Authorization: Bearer takes an MCP OAuth token, a session JWT, or an API key.'\n- type: apiKey\n  in: header\n  name: x-api-key\n  note: Takes API keys only (sk-cs- member keys, sk-cs-space- space keys). Keys can carry a monthly spend cap, an expiry, permissions and a scope.\n"
source_yaml_url: https://artifacts.apis.io/corespeed-io/authentication/corespeed-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- MCP
- AI Agents
- Agent Memory
- Connectors
- OAuth
- Media Generation
- Web Scraping
- CLI
---
