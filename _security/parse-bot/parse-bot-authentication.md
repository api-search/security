---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: parse-bot-dispatch-api-openapi.yml
  format: yaml
  label: Parse Dispatch API
  slug: parse-bot-dispatch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parse-bot/openapi/parse-bot-dispatch-api-openapi.yml
- filename: parse-bot-execute-api-openapi.yml
  format: yaml
  label: Parse Execute API
  slug: parse-bot-execute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parse-bot/openapi/parse-bot-execute-api-openapi.yml
- filename: parse-bot-export-api-openapi.yml
  format: yaml
  label: Parse Export API
  slug: parse-bot-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parse-bot/openapi/parse-bot-export-api-openapi.yml
- filename: parse-bot-marketplace-api-openapi.yml
  format: yaml
  label: Parse Marketplace API
  slug: parse-bot-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parse-bot/openapi/parse-bot-marketplace-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Parse Authentication
name_suffix: Authentication
oauth_flows: []
overview: Parse secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Parse
provider_slug: parse-bot
scheme_count: 3
schemes:
- description: API key for programmatic access. Create one in the Parse dashboard at https://parse.bot (Settings → API Keys). Keys start with 'pmx_'.
  in: header
  key_prefix: pmx_
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/parse-bot-openapi.yml
  - https://docs.parse.bot/authentication.md
  type: apiKey
- description: 'The same pmx_ API key may be sent as Authorization: Bearer; if both headers are sent, X-API-Key wins.'
  name: BearerApiKey
  scheme: bearer
  sources:
  - https://docs.parse.bot/authentication.md
  type: http
- applies_to: https://api.parse.bot/mcp
  description: OAuth 2.1 with PKCE for MCP clients; JWT access tokens expire after 1 hour, single-use refresh tokens valid 7 days.
  flows:
    authorizationCode:
      authorizationUrl: https://api.parse.bot/oauth/authorize
      pkce: S256
      scopes:
      - mcp
      tokenUrl: https://api.parse.bot/oauth/token
  name: MCP OAuth
  registration_endpoint: https://api.parse.bot/oauth/register
  sources:
  - https://docs.parse.bot/mcp.md
  - https://api.parse.bot/.well-known/oauth-authorization-server
  type: oauth2
slug: parse-bot-authentication
source_filename: parse-bot-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.parse.bot/authentication.md\ndocs: https://docs.parse.bot/authentication\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: API key for programmatic access. Create one in the Parse dashboard at https://parse.bot (Settings → API Keys). Keys start with 'pmx_'.\n  key_prefix: pmx_\n  sources:\n  - openapi/parse-bot-openapi.yml\n  - https://docs.parse.bot/authentication.md\n- name: BearerApiKey\n  type: http\n  scheme: bearer\n  description: 'The same pmx_ API key may be sent as Authorization: Bearer; if both headers are sent, X-API-Key wins.'\n  sources:\n  - https://docs.parse.bot/authentication.md\n- name: MCP OAuth\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://api.parse.bot/oauth/authorize\n      tokenUrl: https://api.parse.bot/oauth/token\n     \
  \ pkce: S256\n      scopes:\n      - mcp\n  registration_endpoint: https://api.parse.bot/oauth/register\n  description: OAuth 2.1 with PKCE for MCP clients; JWT access tokens expire after 1 hour, single-use refresh tokens valid 7 days.\n  applies_to: https://api.parse.bot/mcp\n  sources:\n  - https://docs.parse.bot/mcp.md\n  - https://api.parse.bot/.well-known/oauth-authorization-server\nkey_management: Keys are created only in the dashboard (Settings → API Keys), shown once, optional expiry, revocation is instant.\n"
source_yaml_url: https://artifacts.apis.io/parse-bot/authentication/parse-bot-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- Company
- Web Scraping
- Data Extraction
- API Generation
- MCP
- AI Agents
- Marketplace
---
