---
anonymous_access: false
api_key_in: []
api_specs:
- filename: qrocodile-io-health-api-openapi.yml
  format: yaml
  label: QRocodile Health API
  slug: qrocodile-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrocodile-io/openapi/qrocodile-io-health-api-openapi.yml
- filename: qrocodile-io-keys-api-openapi.yml
  format: yaml
  label: QRocodile Keys API
  slug: qrocodile-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrocodile-io/openapi/qrocodile-io-keys-api-openapi.yml
- filename: qrocodile-io-qr-api-openapi.yml
  format: yaml
  label: QRocodile Qr API
  slug: qrocodile-io-qr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrocodile-io/openapi/qrocodile-io-qr-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: QRocodile Authentication
name_suffix: Authentication
oauth_flows: []
overview: QRocodile secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: QRocodile
provider_slug: qrocodile-io
scheme_count: 2
schemes:
- bearerFormat: qk_live_…
  browser_use: CORS withholds Authorization from browser origins on purpose; call render endpoints from a backend.
  description: 'Your API key, sent as a bearer token: `Authorization: Bearer qk_live_…`. Get one free on the qrocodile.io/en/qr-code-api page: enter your email, confirm the 6-digit code from the mail, and the key is shown exactly once — it cannot be retrieved afterwards.'
  key_issuance: Self-service via POST /v1/keys (email) then POST /v1/keys/confirm (6-digit code, valid 24 hours). Repeating signup for the same address and confirming rotates the key in place.
  name: apiKey
  scheme: bearer
  sources:
  - openapi/qrocodile-io-openapi.yml
  - https://qrocodile.io/en/qr-code-api/
  surface: REST API (api.qrocodile.io)
  type: http
- description: The MCP server is authenticated with OAuth; the user signs in with a 6-digit code sent by email, no API key needed. No scopes are documented.
  name: mcpOAuth
  sources:
  - https://qrocodile.io/en/mcp/
  - https://qrocodile.io/llms.txt
  surface: Remote MCP server (mcp.qrocodile.io)
  type: oauth2
slug: qrocodile-io-authentication
source_filename: qrocodile-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://qrocodile.io/en/qr-code-api/\ndocs: https://qrocodile.io/en/qr-code-api/\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: qk_live_…\n  surface: REST API (api.qrocodile.io)\n  description: 'Your API key, sent as a bearer token: `Authorization: Bearer qk_live_…`. Get\n    one free on the qrocodile.io/en/qr-code-api page: enter your email, confirm the 6-digit\n    code from the mail, and the key is shown exactly once — it cannot be retrieved afterwards.'\n  key_issuance: Self-service via POST /v1/keys (email) then POST /v1/keys/confirm (6-digit code, valid 24 hours). Repeating signup for the same address and confirming rotates the key in place.\n  browser_use: CORS withholds Authorization from browser origins on purpose; call render endpoints from a backend.\n  sources:\n  - openapi/qrocodile-io-openapi.yml\n  - https://qrocodile.io/en/qr-code-api/\n-\
  \ name: mcpOAuth\n  type: oauth2\n  surface: Remote MCP server (mcp.qrocodile.io)\n  description: The MCP server is authenticated with OAuth; the user signs in with a 6-digit code sent by email, no API key needed. No scopes are documented.\n  sources:\n  - https://qrocodile.io/en/mcp/\n  - https://qrocodile.io/llms.txt\n"
source_yaml_url: https://artifacts.apis.io/qrocodile-io/authentication/qrocodile-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- QR Codes
- Image Generation
- Design
- SVG
- MCP
- Developer Tools
---
