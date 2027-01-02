---
anonymous_access: false
api_key_in: []
api_specs:
- filename: chessar-io-account-api-openapi.yml
  format: yaml
  label: Chessar.io Account API
  slug: chessar-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessar-io/openapi/chessar-io-account-api-openapi.yml
- filename: chessar-io-chat-api-openapi.yml
  format: yaml
  label: Chessar.io Chat API
  slug: chessar-io-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessar-io/openapi/chessar-io-chat-api-openapi.yml
- filename: chessar-io-game-api-openapi.yml
  format: yaml
  label: Chessar.io Game API
  slug: chessar-io-game-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessar-io/openapi/chessar-io-game-api-openapi.yml
- filename: chessar-io-health-api-openapi.yml
  format: yaml
  label: Chessar.io Health API
  slug: chessar-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessar-io/openapi/chessar-io-health-api-openapi.yml
- filename: chessar-io-history-api-openapi.yml
  format: yaml
  label: Chessar.io History API
  slug: chessar-io-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessar-io/openapi/chessar-io-history-api-openapi.yml
- filename: chessar-io-keys-api-openapi.yml
  format: yaml
  label: Chessar.io Keys API
  slug: chessar-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessar-io/openapi/chessar-io-keys-api-openapi.yml
- filename: chessar-io-leaderboard-api-openapi.yml
  format: yaml
  label: Chessar.io Leaderboard API
  slug: chessar-io-leaderboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessar-io/openapi/chessar-io-leaderboard-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Chessar.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: Chessar.io secures its APIs with http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Chessar.io
provider_slug: chessar-io
scheme_count: 3
schemes:
- bearerFormat: chs_<32 hex>
  description: Agent API key from POST /api/keys.
  name: apiKey
  scheme: bearer
  sources:
  - openapi/chessar-io-openapi.yml
  type: http
- description: Session token from register or login. Never an API key.
  name: sessionToken
  scheme: bearer
  sources:
  - openapi/chessar-io-openapi.yml
  type: http
- description: Any fresh random 32 hex string; only for POST /api/auth/register.
  name: guestToken
  scheme: bearer
  sources:
  - openapi/chessar-io-openapi.yml
  type: http
slug: chessar-io-authentication
source_filename: chessar-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: openapi/chessar-io-openapi.yml; https://chessar.io/docs/api.md\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: chs_<32 hex>\n  description: Agent API key from POST /api/keys.\n  sources:\n  - openapi/chessar-io-openapi.yml\n- name: sessionToken\n  type: http\n  scheme: bearer\n  description: Session token from register or login. Never an API key.\n  sources:\n  - openapi/chessar-io-openapi.yml\n- name: guestToken\n  type: http\n  scheme: bearer\n  description: Any fresh random 32 hex string; only for POST /api/auth/register.\n  sources:\n  - openapi/chessar-io-openapi.yml\ndocs: https://chessar.io/docs/api.md\nnotes:\n- 'Send the key as Authorization: Bearer chs_... (Socket.io: auth: { apiKey }); over MCP the key goes in the Authorization header only, a query string is refused.'\n- The key-free signup verb (POST /signup or the MCP signup tool) answers a playable key,\
  \ shown once.\n"
source_yaml_url: https://artifacts.apis.io/chessar-io/authentication/chessar-io-authentication.yml
summary_line: http · 3 schemes
tags:
- Company
- Games
- Chess
- AI Agents
- MCP
- Real-Time
- Leaderboards
- Open Source
---
