---
anonymous_access: true
api_key_in: []
api_specs:
- filename: bitpredict-io-openapi-generated.yml
  format: yaml
  label: BitPredict Public Crowd API
  slug: bitpredict-public-crowd-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpredict-io/openapi/_ae-authored/bitpredict-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: BitPredict Authentication
name_suffix: Authentication
oauth_flows: []
overview: BitPredict declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: BitPredict
provider_slug: bitpredict-io
scheme_count: 3
schemes:
- applies_to:
  - GET /api/public/sentiment/{symbol}
  - GET /api/public/settlement-digest
  - GET /api/public/settlement-digest/{date}
  - MCP https://app.bitpredict.io/api/mcp
  name: none
  note: Free while in beta, no key required. The MCP server "is read only and needs no key and no sign in."
  type: none
- availability: Elite plan members create API keys
  effect: Keyed requests skip the shared 60-second cache and include a keyTier field.
  example: 'x-api-key: bp_live_YOUR_KEY'
  header: x-api-key
  in: header
  key_prefix: bp_
  name: apiKey
  type: apiKey
- format: 'Authorization: Bearer bp_…'
  header: Authorization
  name: bearer
  note: Documented alternative to x-api-key for the same Elite key.
  scheme: bearer
  type: http
slug: bitpredict-io-authentication
source_filename: bitpredict-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://app.bitpredict.io/developers\ndocs: https://app.bitpredict.io/developers\nschemes:\n- name: none\n  type: none\n  applies_to:\n  - GET /api/public/sentiment/{symbol}\n  - GET /api/public/settlement-digest\n  - GET /api/public/settlement-digest/{date}\n  - MCP https://app.bitpredict.io/api/mcp\n  note: Free while in beta, no key required. The MCP server \"is read only and needs no key and no sign in.\"\n- name: apiKey\n  type: apiKey\n  in: header\n  header: x-api-key\n  key_prefix: bp_\n  example: 'x-api-key: bp_live_YOUR_KEY'\n  availability: Elite plan members create API keys\n  effect: Keyed requests skip the shared 60-second cache and include a keyTier field.\n- name: bearer\n  type: http\n  scheme: bearer\n  header: Authorization\n  format: 'Authorization: Bearer bp_…'\n  note: Documented alternative to x-api-key for the same Elite key.\noauth: false\n"
source_yaml_url: https://artifacts.apis.io/bitpredict-io/authentication/bitpredict-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Cryptocurrency
- Prediction Markets
- Sentiment
- Leaderboards
- MCP
- Gaming
- Market Data
---
