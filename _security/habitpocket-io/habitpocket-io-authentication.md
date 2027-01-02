---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: habitpocket-io-publicaccount-api-openapi.yml
  format: yaml
  label: Habit Pocket Public Account API
  slug: habitpocket-io-publicaccount-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/habitpocket-io/openapi/habitpocket-io-publicaccount-api-openapi.yml
- filename: habitpocket-io-publiccharts-api-openapi.yml
  format: yaml
  label: Habit Pocket Public Charts API
  slug: habitpocket-io-publiccharts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/habitpocket-io/openapi/habitpocket-io-publiccharts-api-openapi.yml
- filename: habitpocket-io-publicentries-api-openapi.yml
  format: yaml
  label: Habit Pocket Public Entries API
  slug: habitpocket-io-publicentries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/habitpocket-io/openapi/habitpocket-io-publicentries-api-openapi.yml
- filename: habitpocket-io-publichabits-api-openapi.yml
  format: yaml
  label: Habit Pocket Public Habits API
  slug: habitpocket-io-publichabits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/habitpocket-io/openapi/habitpocket-io-publichabits-api-openapi.yml
- filename: habitpocket-io-publiclayout-api-openapi.yml
  format: yaml
  label: Habit Pocket Public Layout API
  slug: habitpocket-io-publiclayout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/habitpocket-io/openapi/habitpocket-io-publiclayout-api-openapi.yml
- filename: habitpocket-io-publicsections-api-openapi.yml
  format: yaml
  label: Habit Pocket Public Sections API
  slug: habitpocket-io-publicsections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/habitpocket-io/openapi/habitpocket-io-publicsections-api-openapi.yml
- filename: habitpocket-io-publicstats-api-openapi.yml
  format: yaml
  label: Habit Pocket Public Stats API
  slug: habitpocket-io-publicstats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/habitpocket-io/openapi/habitpocket-io-publicstats-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Habit Pocket Authentication
name_suffix: Authentication
oauth_flows: []
overview: Habit Pocket secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Habit Pocket
provider_slug: habitpocket-io
scheme_count: 3
schemes:
- description: Your Public API key, e.g. mp_live_…
  in: header
  name: ApiKey
  parameter: X-API-KEY
  sources:
  - openapi/habitpocket-io-openapi.yml
  - https://habitpocket.io/api/
  type: apiKey
- description: 'The same API key sent as a standard Bearer token (Authorization: Bearer mp_live_xxxxx), documented as an alternative to X-API-KEY. Not declared in the OpenAPI securitySchemes.'
  name: BearerApiKey
  scheme: bearer
  sources:
  - https://habitpocket.io/api/
  type: http
- applies_to: https://api.habitpocket.io/mcp
  description: OAuth consent flow used by the Claude directory listing, claude.ai custom connectors and ChatGPT connectors to reach the hosted MCP server.
  dynamic_client_registration: https://api.habitpocket.io/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://app.habitpocket.io/oauth/authorize
      scopes:
        mcp: Access to the hosted MCP server
      tokenUrl: https://api.habitpocket.io/oauth/token
  name: MCPOAuth
  pkce: S256
  sources:
  - https://habitpocket.io/mcp/
  - https://api.habitpocket.io/.well-known/oauth-authorization-server
  - https://api.habitpocket.io/.well-known/oauth-protected-resource
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: habitpocket-io-authentication
source_filename: habitpocket-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://habitpocket.io/api/\ndocs: https://habitpocket.io/api/\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\nschemes:\n- name: ApiKey\n  type: apiKey\n  in: header\n  parameter: X-API-KEY\n  description: Your Public API key, e.g. mp_live_…\n  sources:\n  - openapi/habitpocket-io-openapi.yml\n  - https://habitpocket.io/api/\n- name: BearerApiKey\n  type: http\n  scheme: bearer\n  description: 'The same API key sent as a standard Bearer token (Authorization: Bearer mp_live_xxxxx), documented as an alternative to X-API-KEY. Not declared in the OpenAPI securitySchemes.'\n  sources:\n  - https://habitpocket.io/api/\n- name: MCPOAuth\n  type: oauth2\n  applies_to: https://api.habitpocket.io/mcp\n  description: OAuth consent flow used by the Claude directory listing, claude.ai custom connectors and ChatGPT connectors to reach the hosted MCP server.\n  flows:\n    authorizationCode:\n      authorizationUrl:\
  \ https://app.habitpocket.io/oauth/authorize\n      tokenUrl: https://api.habitpocket.io/oauth/token\n      scopes:\n        mcp: Access to the hosted MCP server\n  pkce: S256\n  dynamic_client_registration: https://api.habitpocket.io/oauth/register\n  token_endpoint_auth_methods:\n  - none\n  sources:\n  - https://habitpocket.io/mcp/\n  - https://api.habitpocket.io/.well-known/oauth-authorization-server\n  - https://api.habitpocket.io/.well-known/oauth-protected-resource\nkey_management:\n  create: Settings → Integrations in the app\n  revoke: Settings → Integrations; a revoked key stops working immediately\n  key_prefix: mp_live_\n  note: 'The API docs, the OpenAPI and the MCP guide show keys as mp_live_xxxxx; the homepage feature card shows \"X-API-KEY: hp_live_••••\". Both recorded as published.'\naccess:\n  plan_required: Pro\n  non_pro_status: 402\n  missing_or_invalid_key_status: 401\n  scope_of_key: An API key only ever accesses the key-holder's own data, using their own account.\n"
source_yaml_url: https://artifacts.apis.io/habitpocket-io/authentication/habitpocket-io-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- Company
- Habit Tracking
- Personal Productivity
- Health and Wellness
- Quantified Self
- MCP
- REST API
---
