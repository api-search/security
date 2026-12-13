---
anonymous_access: false
api_key_in: []
api_specs:
- filename: spiralstake-xyz-app-api-openapi.yml
  format: yaml
  label: Spiral Stake App API
  slug: spiralstake-xyz-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiralstake-xyz/openapi/spiralstake-xyz-app-api-openapi.yml
- filename: spiralstake-xyz-collateral-api-openapi.yml
  format: yaml
  label: Spiral Stake Collateral API
  slug: spiralstake-xyz-collateral-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiralstake-xyz/openapi/spiralstake-xyz-collateral-api-openapi.yml
- filename: spiralstake-xyz-health-api-openapi.yml
  format: yaml
  label: Spiral Stake Health API
  slug: spiralstake-xyz-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiralstake-xyz/openapi/spiralstake-xyz-health-api-openapi.yml
- filename: spiralstake-xyz-markets-api-openapi.yml
  format: yaml
  label: Spiral Stake Markets API
  slug: spiralstake-xyz-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiralstake-xyz/openapi/spiralstake-xyz-markets-api-openapi.yml
- filename: spiralstake-xyz-ops-api-openapi.yml
  format: yaml
  label: Spiral Stake Ops API
  slug: spiralstake-xyz-ops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiralstake-xyz/openapi/spiralstake-xyz-ops-api-openapi.yml
- filename: spiralstake-xyz-partner-api-openapi.yml
  format: yaml
  label: Spiral Stake Partner API
  slug: spiralstake-xyz-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiralstake-xyz/openapi/spiralstake-xyz-partner-api-openapi.yml
- filename: spiralstake-xyz-prices-api-openapi.yml
  format: yaml
  label: Spiral Stake Prices API
  slug: spiralstake-xyz-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiralstake-xyz/openapi/spiralstake-xyz-prices-api-openapi.yml
- filename: spiralstake-xyz-public-api-openapi.yml
  format: yaml
  label: Spiral Stake Public API
  slug: spiralstake-xyz-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiralstake-xyz/openapi/spiralstake-xyz-public-api-openapi.yml
- filename: spiralstake-xyz-ready-api-openapi.yml
  format: yaml
  label: Spiral Stake Ready API
  slug: spiralstake-xyz-ready-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiralstake-xyz/openapi/spiralstake-xyz-ready-api-openapi.yml
- filename: spiralstake-xyz-stable-apy-api-openapi.yml
  format: yaml
  label: Spiral Stake Stable Apy API
  slug: spiralstake-xyz-stable-apy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiralstake-xyz/openapi/spiralstake-xyz-stable-apy-api-openapi.yml
- filename: spiralstake-xyz-strategies-api-openapi.yml
  format: yaml
  label: Spiral Stake Strategies API
  slug: spiralstake-xyz-strategies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiralstake-xyz/openapi/spiralstake-xyz-strategies-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Spiral Stake Authentication
name_suffix: Authentication
oauth_flows: []
overview: Spiral Stake secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Spiral Stake
provider_slug: spiralstake-xyz
scheme_count: 1
schemes:
- description: 'Partner API key: `Authorization: Bearer <key>`.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/spiralstake-xyz-openapi.json
  type: http
slug: spiralstake-xyz-authentication
source_filename: spiralstake-xyz-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/spiralstake-xyz-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'Partner API key: `Authorization: Bearer <key>`.'\n  sources:\n  - openapi/spiralstake-xyz-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/spiralstake-xyz/authentication/spiralstake-xyz-authentication.yml
summary_line: http · 1 scheme
tags:
- Blockchain
- DeFi
- Leverage
- Protocol
- Open Source
---
