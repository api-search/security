---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: eloqra-app-auth-api-openapi.yml
  format: yaml
  label: Eloqra Auth API
  slug: eloqra-app-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloqra-app/openapi/eloqra-app-auth-api-openapi.yml
- filename: eloqra-app-me-api-openapi.yml
  format: yaml
  label: Eloqra Me API
  slug: eloqra-app-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloqra-app/openapi/eloqra-app-me-api-openapi.yml
- filename: eloqra-app-projects-api-openapi.yml
  format: yaml
  label: Eloqra Projects API
  slug: eloqra-app-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloqra-app/openapi/eloqra-app-projects-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Eloqra Authentication
name_suffix: Authentication
oauth_flows: []
overview: Eloqra secures its APIs with apiKey, http, and oauth2 across 4 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Eloqra
provider_slug: eloqra-app
scheme_count: 4
schemes:
- description: Your account ID, from Settings → API.
  in: header
  name: accountId
  parameter: x-eloqra-account-id
  sources:
  - openapi/eloqra-app-openapi.yml
  type: apiKey
- description: Your API key, from Settings → API. Both headers are required.
  in: header
  name: apiKey
  parameter: x-api-key
  sources:
  - openapi/eloqra-app-openapi.yml
  type: apiKey
- applies_to: https://api.eloqra.app/mcp
  format: ACCOUNT_ID:API_KEY
  name: mcpBearer
  scheme: bearer
  sources:
  - https://eloqra.app/docs/mcp.md
  type: http
- applies_to: https://api.eloqra.app/mcp
  description: OAuth sign-in with an Allow consent screen; connected apps are listed and revocable under Settings → API.
  name: mcpOAuth
  sources:
  - https://eloqra.app/docs/mcp.md
  type: oauth2
slug: eloqra-app-authentication
source_filename: eloqra-app-authentication.yml
source_heading: Authentication Profile
source_url: https://eloqra.app/docs/api.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://eloqra.app/docs/api.md\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\nschemes:\n- name: accountId\n  type: apiKey\n  in: header\n  parameter: x-eloqra-account-id\n  description: Your account ID, from Settings → API.\n  sources:\n  - openapi/eloqra-app-openapi.yml\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: Your API key, from Settings → API. Both headers are required.\n  sources:\n  - openapi/eloqra-app-openapi.yml\n- name: mcpBearer\n  type: http\n  scheme: bearer\n  format: ACCOUNT_ID:API_KEY\n  applies_to: https://api.eloqra.app/mcp\n  sources:\n  - https://eloqra.app/docs/mcp.md\n- name: mcpOAuth\n  type: oauth2\n  applies_to: https://api.eloqra.app/mcp\n  description: OAuth sign-in with an Allow consent screen; connected apps are listed and revocable under Settings → API.\n  sources:\n  - https://eloqra.app/docs/mcp.md\ndocs: https://eloqra.app/docs/api#authentication\n\
  sources:\n- https://eloqra.app/docs/api.md\n- https://eloqra.app/docs/mcp.md\n- openapi/eloqra-app-openapi.yml\nnotes:\n- Both headers are required on every authenticated /v1 call. Requests missing either one, or with an invalid key, return 401 Unauthorized.\n- An account has one API key at a time. Only a hash is stored, so the full key is shown once. Regenerating it revokes the old key immediately.\n- POST /v1/auth/agent-init is public. For a new email it returns an accountId and a plaintext apiKey, plus an emailed claim link (expiresInDays\n  3).\n- 'MCP server (https://api.eloqra.app/mcp): OAuth sign-in (discovered automatically by claude.ai, ChatGPT, Cursor and Claude Code), or Authorization\n  Bearer ACCOUNT_ID:API_KEY. The REST headers also work there.'\n"
source_yaml_url: https://artifacts.apis.io/eloqra-app/authentication/eloqra-app-authentication.yml
summary_line: apiKey/http/oauth2 · 4 schemes
tags:
- Company
- Live Chat
- Customer Service
- Chat Widget
- Artificial Intelligence
- Telegram
- MCP
---
