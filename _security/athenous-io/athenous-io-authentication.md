---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: athenous-io-public-api-v1-api-openapi.yml
  format: yaml
  label: Athenous Public API v1 API
  slug: athenous-io-public-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenous-io/openapi/athenous-io-public-api-v1-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Athenous Authentication
name_suffix: Authentication
oauth_flows: []
overview: Athenous secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Athenous
provider_slug: athenous-io
scheme_count: 3
schemes:
- description: API key from Settings → API Keys (API, Pro, Agency, or Enterprise). Send on every request.
  in: header
  name: ApiKeyAuth
  parameter: X-Api-Key
  sources:
  - openapi/athenous-io-openapi.yml
  type: apiKey
- bearerFormat: JWT
  description: Workspace API key as Bearer ath_live_…, or an MCP OAuth access token (audience https://mcp.athenous.io/mcp). Browser session JWTs are rejected.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/athenous-io-openapi.yml
  type: http
- authorization_servers:
  - https://auth.athenous.io
  description: 'An AI assistant connected through the hosted MCP server with OAuth can call /v1 with its access token as Authorization: Bearer <token>; X-Athenous-Workspace-Id is then required. Grants are mcp:read and mcp:write and never get publishing, budget, connection, webhook, automation-run or reply scopes.'
  name: MCP OAuth grant
  sources:
  - https://developers.athenous.io/v1.html
  - https://mcp.athenous.io/.well-known/oauth-protected-resource
  type: oauth2
slug: athenous-io-authentication
source_filename: athenous-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://developers.athenous.io/v1.html\n- openapi/athenous-io-openapi.yml\n- https://mcp.athenous.io/.well-known/oauth-protected-resource\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  description: API key from Settings → API Keys (API, Pro, Agency, or Enterprise). Send on every request.\n  sources:\n  - openapi/athenous-io-openapi.yml\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: Workspace API key as Bearer ath_live_…, or an MCP OAuth access token (audience https://mcp.athenous.io/mcp). Browser session JWTs are rejected.\n  sources:\n  - openapi/athenous-io-openapi.yml\n- name: MCP OAuth grant\n  type: oauth2\n  description: 'An AI assistant connected through the hosted MCP server with OAuth can call /v1 with its access token as Authorization: Bearer <token>; X-Athenous-Workspace-Id\
  \ is then required. Grants are mcp:read and mcp:write and never get publishing, budget, connection, webhook, automation-run or reply scopes.'\n  authorization_servers:\n  - https://auth.athenous.io\n  sources:\n  - https://developers.athenous.io/v1.html\n  - https://mcp.athenous.io/.well-known/oauth-protected-resource\ndocs: https://developers.athenous.io/v1.html\nkey_format:\n  prefix: ath_live_\n  example_shape: ath_live_AbCdEfGh_…\n  note: 'Docs: the key is shown once; a key that is not ath_live_… is refused with legacy_key_not_allowed.'\nkey_issuance: 'In the app: Settings → API keys → Create API key → Public API v1. The plan must be Pro, Agency, or Enterprise (API plan per pricing), and two-factor authentication must be on. A key is bound to one workspace and carries explicit scopes.'\nworkspace_header: X-Athenous-Workspace-Id is optional with a key (must match the key workspace, else workspace_mismatch); required with an MCP grant (workspace_required).\n"
source_yaml_url: https://artifacts.apis.io/athenous-io/authentication/athenous-io-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Company
- Marketing
- Social Media
- Advertising
- Marketing Automation
- Agencies
- Artificial Intelligence
- MCP
---
