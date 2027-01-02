---
anonymous_access: true
api_key_in: []
api_specs:
- filename: window-sticker-vin-api-sticker-api-openapi.yml
  format: yaml
  label: Window Sticker VIN API Sticker API
  slug: window-sticker-vin-api-sticker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/window-sticker-vin-api/openapi/window-sticker-vin-api-sticker-api-openapi.yml
- filename: window-sticker-vin-api-vin-api-openapi.yml
  format: yaml
  label: Window Sticker VIN API Vin API
  slug: window-sticker-vin-api-vin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/window-sticker-vin-api/openapi/window-sticker-vin-api-vin-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Window Sticker VIN API Authentication
name_suffix: Authentication
oauth_flows: []
overview: Window Sticker VIN API declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Window Sticker VIN API
provider_slug: window-sticker-vin-api
scheme_count: 3
schemes:
- applies_to:
  - https://windowsticker.org/api/v1/vin/{vin}
  - https://windowsticker.org/api/v1/batch
  - https://windowsticker.org/api/v1/watches
  - https://windowsticker.org/api/v1/webhook
  evidence: 'llms.txt: "Send the key as: Authorization: Bearer <key>   (or X-API-Key: <key>)". Probed GET /api/v1/vin/{vin} without a key on 2026-12-18: HTTP 401 {"error":"key_required"}.'
  name: bearerAuth
  scheme: bearer
  type: http
- applies_to:
  - https://windowsticker.org/api/v1/*
  evidence: openapi.json components.securitySchemes.apiKeyHeader
  header: X-API-Key
  in: header
  name: apiKeyHeader
  type: apiKey
- applies_to:
  - https://windowsticker.org/api/sticker/{vin}
  - https://windowsticker.org/mcp
  evidence: 'openapi.json getSticker security: []; llms.txt: "/mcp allows 10 tool calls a day per IP address without a key".'
  name: anonymous
  type: none
slug: window-sticker-vin-api-authentication
source_filename: window-sticker-vin-api-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: searched\nsource: https://windowsticker.org/llms.txt\ndocs: https://windowsticker.org/api-docs\nsignup: https://windowsticker.org/api-keys\nsummary: >-\n  Since 2026-12-02 an API key is required on /api/v1 (llms.txt: \"An API key is required on /api/v1\").\n  The key is sent as \"Authorization: Bearer <key>\" or \"X-API-Key: <key>\", and is obtained with an email\n  address at https://windowsticker.org/api-keys (a free plan exists). The OpenAPI declares bearerAuth and\n  apiKeyHeader as the global security requirement. The PDF endpoint /api/sticker/{vin} declares security []\n  (keyless), and the MCP server is key optional with 10 keyless tool calls per IP address per day.\nrequires_auth: true\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  applies_to:\n  - https://windowsticker.org/api/v1/vin/{vin}\n  - https://windowsticker.org/api/v1/batch\n  - https://windowsticker.org/api/v1/watches\n  - https://windowsticker.org/api/v1/webhook\n\
  \  evidence: 'llms.txt: \"Send the key as: Authorization: Bearer <key>   (or X-API-Key: <key>)\". Probed GET /api/v1/vin/{vin} without a key on 2026-12-18: HTTP 401 {\"error\":\"key_required\"}.'\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  header: X-API-Key\n  applies_to:\n  - https://windowsticker.org/api/v1/*\n  evidence: openapi.json components.securitySchemes.apiKeyHeader\n- name: anonymous\n  type: none\n  applies_to:\n  - https://windowsticker.org/api/sticker/{vin}\n  - https://windowsticker.org/mcp\n  evidence: 'openapi.json getSticker security: []; llms.txt: \"/mcp allows 10 tool calls a day per IP address without a key\".'\npublic: false\ncors:\n  enabled: true\n  note: llms.txt \"CORS enabled, with a free plan.\"\nnotes: >-\n  No OAuth, no OpenID Connect, no mTLS. Supersedes the 2026-09-20 keyless profile (owner correction 2026-12-18).\n"
source_yaml_url: https://artifacts.apis.io/window-sticker-vin-api/authentication/window-sticker-vin-api-authentication.yml
summary_line: 3 schemes
tags:
- Automotive
- Vehicle Data
- VIN Decoding
- Monroney
- Window sticker
- Government open data
- Auto Retail
- Dealer tooling
---
