---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: polytest-io-account-api-openapi.yml
  format: yaml
  label: PolyTest Account API
  slug: polytest-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polytest-io/openapi/polytest-io-account-api-openapi.yml
- filename: polytest-io-health-api-openapi.yml
  format: yaml
  label: PolyTest Health API
  slug: polytest-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polytest-io/openapi/polytest-io-health-api-openapi.yml
- filename: polytest-io-markets-api-openapi.yml
  format: yaml
  label: PolyTest Markets API
  slug: polytest-io-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polytest-io/openapi/polytest-io-markets-api-openapi.yml
- filename: polytest-io-snapshots-api-openapi.yml
  format: yaml
  label: PolyTest Snapshots API
  slug: polytest-io-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polytest-io/openapi/polytest-io-snapshots-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: PolyTest Authentication
name_suffix: Authentication
oauth_flows: []
overview: PolyTest secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: PolyTest
provider_slug: polytest-io
scheme_count: 1
schemes:
- description: API key from https://www.polytest.io/app/keys. Requires an active trial or subscription (3-day free trial available).
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/polytest-io-openapi.yml
  type: apiKey
slug: polytest-io-authentication
source_filename: polytest-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/polytest-io-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: API key from https://www.polytest.io/app/keys. Requires an active trial or subscription\n    (3-day free trial available).\n  sources:\n  - openapi/polytest-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/polytest-io/authentication/polytest-io-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Prediction Markets
- Polymarket
- Backtesting
- Market Data
- Trading
- Cryptocurrency
- Historical Data
- MCP
---
