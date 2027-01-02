---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pipwire-io-accounts-api-openapi.yml
  format: yaml
  label: Pipwire Accounts API
  slug: pipwire-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipwire-io/openapi/pipwire-io-accounts-api-openapi.yml
- filename: pipwire-io-health-api-openapi.yml
  format: yaml
  label: Pipwire Health API
  slug: pipwire-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipwire-io/openapi/pipwire-io-health-api-openapi.yml
- filename: pipwire-io-market-api-openapi.yml
  format: yaml
  label: Pipwire Market API
  slug: pipwire-io-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipwire-io/openapi/pipwire-io-market-api-openapi.yml
- filename: pipwire-io-status-api-openapi.yml
  format: yaml
  label: Pipwire Status API
  slug: pipwire-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipwire-io/openapi/pipwire-io-status-api-openapi.yml
- filename: pipwire-io-trading-api-openapi.yml
  format: yaml
  label: Pipwire Trading API
  slug: pipwire-io-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipwire-io/openapi/pipwire-io-trading-api-openapi.yml
- filename: pipwire-io-usage-api-openapi.yml
  format: yaml
  label: Pipwire Usage API
  slug: pipwire-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipwire-io/openapi/pipwire-io-usage-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Pipwire Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pipwire declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Pipwire
provider_slug: pipwire-io
scheme_count: 1
schemes:
- applies_to:
  - https://api.pipwire.io/v1
  - https://api.pipwire.io/mcp
  - wss://api.pipwire.io/v1/accounts/{id}/stream (header or first {"type":"auth","key":...} message)
  format: 'Authorization: Bearer pw_...'
  header: Authorization
  in: header
  key_prefix: pw_
  key_types:
  - read
  - trade
  name: bearerApiKey
  scheme: bearer
  type: http
slug: pipwire-io-authentication
source_filename: pipwire-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://pipwire.io/docs\ndocs: https://pipwire.io/docs\nsummary: API key sent as a Bearer token (pw_ prefix). Keys are Read or Trade and can be limited to chosen accounts; per-key MCP trading mode and order caps. The OpenAPI document declares no securitySchemes,\n  so this profile comes from the docs.\nschemes:\n- name: bearerApiKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer pw_...'\n  key_prefix: pw_\n  key_types:\n  - read\n  - trade\n  applies_to:\n  - https://api.pipwire.io/v1\n  - https://api.pipwire.io/mcp\n  - wss://api.pipwire.io/v1/accounts/{id}/stream (header or first {\"type\":\"auth\",\"key\":...} message)\n"
source_yaml_url: https://artifacts.apis.io/pipwire-io/authentication/pipwire-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Trading
- MetaTrader 5
- Foreign Exchange
- Brokerage
- MCP
- WebSocket
- Fintech
---
