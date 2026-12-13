---
anonymous_access: false
api_key_in: []
api_specs:
- filename: postbot-cz-balance-api-openapi.yml
  format: yaml
  label: Postbot Balance API
  slug: postbot-cz-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postbot-cz/openapi/postbot-cz-balance-api-openapi.yml
- filename: postbot-cz-keys-api-openapi.yml
  format: yaml
  label: Postbot Keys API
  slug: postbot-cz-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postbot-cz/openapi/postbot-cz-keys-api-openapi.yml
- filename: postbot-cz-oneoff-api-openapi.yml
  format: yaml
  label: Postbot Oneoff API
  slug: postbot-cz-oneoff-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postbot-cz/openapi/postbot-cz-oneoff-api-openapi.yml
- filename: postbot-cz-order-status-api-openapi.yml
  format: yaml
  label: Postbot Order Status API
  slug: postbot-cz-order-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postbot-cz/openapi/postbot-cz-order-status-api-openapi.yml
- filename: postbot-cz-orders-api-openapi.yml
  format: yaml
  label: Postbot Orders API
  slug: postbot-cz-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postbot-cz/openapi/postbot-cz-orders-api-openapi.yml
- filename: postbot-cz-preview-api-openapi.yml
  format: yaml
  label: Postbot Preview API
  slug: postbot-cz-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postbot-cz/openapi/postbot-cz-preview-api-openapi.yml
- filename: postbot-cz-send-api-openapi.yml
  format: yaml
  label: Postbot Send API
  slug: postbot-cz-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postbot-cz/openapi/postbot-cz-send-api-openapi.yml
- filename: postbot-cz-top-up-api-openapi.yml
  format: yaml
  label: Postbot Top Up API
  slug: postbot-cz-top-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postbot-cz/openapi/postbot-cz-top-up-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Postbot Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Postbot secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Postbot
provider_slug: postbot-cz
scheme_count: 2
schemes:
- bearerFormat: pb_...
  description: 'Postbot API key: `Authorization: Bearer pb_...`.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/postbot-cz-openapi.json
  type: http
- description: OAuth 2.1 authorization code flow. PKCE accepts S256 only, and a public client must use it. Register a client at https://postbot.cz/oauth/register. In this API only POST /keys takes an OAuth access token; the other operations take an API key. The same scopes gate the MCP tools at https://postbot.cz/mcp.
  flows:
  - authorizationUrl: https://postbot.cz/oauth/authorize
    flow: authorizationCode
    scopes: 2
    tokenUrl: https://postbot.cz/oauth/token
  name: oauth2
  sources:
  - openapi/postbot-cz-openapi.json
  type: oauth2
slug: postbot-cz-authentication
source_filename: postbot-cz-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/postbot-cz-openapi.json\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: pb_...\n  description: 'Postbot API key: `Authorization: Bearer pb_...`.'\n  sources:\n  - openapi/postbot-cz-openapi.json\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://postbot.cz/oauth/authorize\n    tokenUrl: https://postbot.cz/oauth/token\n    scopes: 2\n  description: OAuth 2.1 authorization code flow. PKCE accepts S256 only, and a public client\n    must use it. Register a client at https://postbot.cz/oauth/register. In this API only POST\n    /keys takes an OAuth access token; the other operations take an API key. The same scopes\n    gate the MCP tools at https://postbot.cz/mcp.\n  sources:\n  - openapi/postbot-cz-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/postbot-cz/authentication/postbot-cz-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Mail
- Czech Republic
- CLI
---
