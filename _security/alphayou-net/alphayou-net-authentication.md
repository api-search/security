---
anonymous_access: true
api_key_in:
- header
api_specs:
- filename: alphayou-net-products-api-openapi.yml
  format: yaml
  label: AlphaYou Products API
  slug: alphayou-net-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphayou-net/openapi/alphayou-net-products-api-openapi.yml
- filename: alphayou-net-traders-api-openapi.yml
  format: yaml
  label: AlphaYou Traders API
  slug: alphayou-net-traders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphayou-net/openapi/alphayou-net-traders-api-openapi.yml
- filename: alphayou-net-alphayou-api-openapi.yml
  format: yaml
  label: AlphaYou Alpha You API
  slug: alphayou-net-alphayou-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphayou-net/openapi/alphayou-net-alphayou-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
- none
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: AlphaYou Authentication
name_suffix: Authentication
oauth_flows: []
overview: AlphaYou secures its APIs with apiKey, http, oauth2, and none across 4 declared security schemes, as derived from its OpenAPI definitions.
provider_name: AlphaYou
provider_slug: alphayou-net
scheme_count: 4
schemes:
- applies_to: api.alphayou.net
  in: header
  key_prefix: ay_
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/_original/alphayou-net-openapi.json
  type: apiKey
- description: The same AlphaYou key sent as a Bearer token; works on REST and the hosted MCP server.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/_original/alphayou-net-openapi.json
  type: http
- authorization_server: https://alphayou.net
  description: Advertised by the protected-resource document for the hosted MCP server; client registration endpoint published. Not described on the docs authentication page.
  flow: authorizationCode
  name: OAuth (MCP)
  pkce: S256
  scopes:
  - research:read
  sources:
  - https://api.alphayou.net/.well-known/oauth-protected-resource
  - https://alphayou.net/.well-known/oauth-authorization-server
  type: oauth2
- description: The market research MCP server and the documented app.alphayou.net endpoints need no credential.
  name: Keyless
  sources:
  - https://alphayou.net/developers
  - openapi/_original/alphayou-net-app-openapi.json
  type: none
slug: alphayou-net-authentication
source_filename: alphayou-net-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://docs.alphayou.net/api/authentication\n- openapi/_original/alphayou-net-openapi.json\n- openapi/_original/alphayou-net-app-openapi.json\n- https://alphayou.net/.well-known/oauth-authorization-server\ndocs: https://docs.alphayou.net/api/authentication\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  - none\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  key_prefix: ay_\n  applies_to: api.alphayou.net\n  sources:\n  - openapi/_original/alphayou-net-openapi.json\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: The same AlphaYou key sent as a Bearer token; works on REST and the hosted MCP server.\n  sources:\n  - openapi/_original/alphayou-net-openapi.json\n- name: OAuth (MCP)\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  authorization_server: https://alphayou.net\n  scopes:\n  - research:read\n  description: Advertised\
  \ by the protected-resource document for the hosted MCP server; client registration endpoint published. Not described\n    on the docs authentication page.\n  sources:\n  - https://api.alphayou.net/.well-known/oauth-protected-resource\n  - https://alphayou.net/.well-known/oauth-authorization-server\n- name: Keyless\n  type: none\n  description: The market research MCP server and the documented app.alphayou.net endpoints need no credential.\n  sources:\n  - https://alphayou.net/developers\n  - openapi/_original/alphayou-net-app-openapi.json\nkey_management:\n  self_serve: https://alphayou.net/developers\n  live_keys: 2 per account, 5 on Business\n  rotation: Make a new key, switch, then revoke the old one.\n  introspection: GET /api/mcp/whoami\n"
source_yaml_url: https://artifacts.apis.io/alphayou-net/authentication/alphayou-net-authentication.yml
summary_line: apiKey/http/oauth2/none · header ApiKeyAuth · 4 schemes
tags:
- Finance
- Stock Research
- Trading Tools
- Market Analytics
- Alerts
- SEC Filings
- MCP
---
