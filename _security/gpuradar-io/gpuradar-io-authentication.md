---
anonymous_access: false
api_key_in: []
api_specs:
- filename: gpuradar-io-account-api-openapi.yml
  format: yaml
  label: GPU Radar Account API
  slug: gpuradar-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gpuradar-io/openapi/gpuradar-io-account-api-openapi.yml
- filename: gpuradar-io-games-api-openapi.yml
  format: yaml
  label: GPU Radar Games API
  slug: gpuradar-io-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gpuradar-io/openapi/gpuradar-io-games-api-openapi.yml
- filename: gpuradar-io-gpus-api-openapi.yml
  format: yaml
  label: GPU Radar GPUs API
  slug: gpuradar-io-gpus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gpuradar-io/openapi/gpuradar-io-gpus-api-openapi.yml
- filename: gpuradar-io-offers-api-openapi.yml
  format: yaml
  label: GPU Radar Offers API
  slug: gpuradar-io-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gpuradar-io/openapi/gpuradar-io-offers-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: GPU Radar Authentication
name_suffix: Authentication
oauth_flows: []
overview: GPU Radar secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: GPU Radar
provider_slug: gpuradar-io
scheme_count: 1
schemes:
- errors:
    '401': No bearer token, or a key we don't recognise.
    '403': The key is valid, but its plan doesn't include API access.
  header: 'Authorization: Bearer <key>'
  key_management: Create keys on the account page. Each key is shown only once; only a hash is saved, so a lost key is revoked and replaced.
  mcp: The MCP connector at https://gpuradar.io/mcp takes the same Bearer key (or the key in the path, https://gpuradar.io/mcp/YOUR_KEY).
  name: bearerAuth
  plans: 'REST: VIP and Trader plans only (Free and Hunter: no API access). MCP: every plan, with a daily tool-call quota.'
  scheme: bearer
  sources:
  - openapi/gpuradar-io-openapi.yml
  type: http
slug: gpuradar-io-authentication
source_filename: gpuradar-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- openapi/gpuradar-io-openapi.yml\n- https://gpuradar.io/api\n- https://gpuradar.io/mcp\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/gpuradar-io-openapi.yml\n  header: 'Authorization: Bearer <key>'\n  key_management: Create keys on the account page. Each key is shown only once; only a hash is saved, so a lost key is revoked and replaced.\n  plans: 'REST: VIP and Trader plans only (Free and Hunter: no API access). MCP: every plan, with a daily tool-call quota.'\n  mcp: The MCP connector at https://gpuradar.io/mcp takes the same Bearer key (or the key in the path, https://gpuradar.io/mcp/YOUR_KEY).\n  errors:\n    '401': No bearer token, or a key we don't recognise.\n    '403': The key is valid, but its plan doesn't include API access.\ndocs: https://gpuradar.io/api\nwebhook_signing:\n  header: X-GPURadar-Signature\n  algorithm: HMAC-SHA256\n  format: sha256=<hex\
  \ HMAC of the raw body>\n  docs: https://gpuradar.io/api/webhooks\n"
source_yaml_url: https://artifacts.apis.io/gpuradar-io/authentication/gpuradar-io-authentication.yml
summary_line: http · 1 scheme
tags:
- GPU
- Graphics Cards
- Price Comparison
- Price Tracking
- E-Commerce
- Hardware
- MCP
- Webhook
- Price Alerts
---
