---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: x402pulse-dev-attention-api-openapi.yml
  format: yaml
  label: x402Pulse Attention API
  slug: x402pulse-dev-attention-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402pulse-dev/openapi/x402pulse-dev-attention-api-openapi.yml
- filename: x402pulse-dev-health-api-openapi.yml
  format: yaml
  label: x402Pulse Health API
  slug: x402pulse-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402pulse-dev/openapi/x402pulse-dev-health-api-openapi.yml
- filename: x402pulse-dev-oil-api-openapi.yml
  format: yaml
  label: x402Pulse Oil API
  slug: x402pulse-dev-oil-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402pulse-dev/openapi/x402pulse-dev-oil-api-openapi.yml
- filename: x402pulse-dev-politics-money-api-openapi.yml
  format: yaml
  label: x402Pulse Politics & money API
  slug: x402pulse-dev-politics-money-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402pulse-dev/openapi/x402pulse-dev-politics-money-api-openapi.yml
- filename: x402pulse-dev-prediction-markets-api-openapi.yml
  format: yaml
  label: x402Pulse Prediction markets API
  slug: x402pulse-dev-prediction-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402pulse-dev/openapi/x402pulse-dev-prediction-markets-api-openapi.yml
- filename: x402pulse-dev-pro-api-openapi.yml
  format: yaml
  label: x402Pulse Pro API
  slug: x402pulse-dev-pro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402pulse-dev/openapi/x402pulse-dev-pro-api-openapi.yml
- filename: x402pulse-dev-travel-api-openapi.yml
  format: yaml
  label: x402Pulse Travel API
  slug: x402pulse-dev-travel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402pulse-dev/openapi/x402pulse-dev-travel-api-openapi.yml
- filename: x402pulse-dev-wall-street-api-openapi.yml
  format: yaml
  label: x402Pulse Wall Street API
  slug: x402pulse-dev-wall-street-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402pulse-dev/openapi/x402pulse-dev-wall-street-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: x402Pulse Authentication
name_suffix: Authentication
oauth_flows: []
overview: x402Pulse secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: x402Pulse
provider_slug: x402pulse-dev
scheme_count: 1
schemes:
- description: An x402Pulse Pro key (xp_live_…). Optional on paid routes as an alternative to paying per call; required for /v1/pro/status.
  in: header
  name: apiKey
  parameter: x-api-key
  sources:
  - openapi/x402pulse-dev-openapi.json
  type: apiKey
slug: x402pulse-dev-authentication
source_filename: x402pulse-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/x402pulse-dev-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: An x402Pulse Pro key (xp_live_…). Optional on paid routes as an alternative to\n    paying per call; required for /v1/pro/status.\n  sources:\n  - openapi/x402pulse-dev-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/x402pulse-dev/authentication/x402pulse-dev-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Data API
- AI Agents
- Market Data
- Health Data
- Travel Data
- Pay-per-call
- Developer Tools
- Financial Data
---
