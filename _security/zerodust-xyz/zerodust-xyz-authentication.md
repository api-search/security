---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: zerodust-xyz-balances-api-openapi.yml
  format: yaml
  label: ZeroDust Balances API
  slug: zerodust-xyz-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerodust-xyz/openapi/zerodust-xyz-balances-api-openapi.yml
- filename: zerodust-xyz-chains-api-openapi.yml
  format: yaml
  label: ZeroDust Chains API
  slug: zerodust-xyz-chains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerodust-xyz/openapi/zerodust-xyz-chains-api-openapi.yml
- filename: zerodust-xyz-erc8004-api-openapi.yml
  format: yaml
  label: ZeroDust Erc8004 API
  slug: zerodust-xyz-erc8004-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerodust-xyz/openapi/zerodust-xyz-erc8004-api-openapi.yml
- filename: zerodust-xyz-health-api-openapi.yml
  format: yaml
  label: ZeroDust Health API
  slug: zerodust-xyz-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerodust-xyz/openapi/zerodust-xyz-health-api-openapi.yml
- filename: zerodust-xyz-prices-api-openapi.yml
  format: yaml
  label: ZeroDust Prices API
  slug: zerodust-xyz-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerodust-xyz/openapi/zerodust-xyz-prices-api-openapi.yml
- filename: zerodust-xyz-quote-api-openapi.yml
  format: yaml
  label: ZeroDust Quote API
  slug: zerodust-xyz-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerodust-xyz/openapi/zerodust-xyz-quote-api-openapi.yml
- filename: zerodust-xyz-reports-api-openapi.yml
  format: yaml
  label: ZeroDust Reports API
  slug: zerodust-xyz-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerodust-xyz/openapi/zerodust-xyz-reports-api-openapi.yml
- filename: zerodust-xyz-sweep-api-openapi.yml
  format: yaml
  label: ZeroDust Sweep API
  slug: zerodust-xyz-sweep-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerodust-xyz/openapi/zerodust-xyz-sweep-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: ZeroDust Authentication
name_suffix: Authentication
oauth_flows: []
overview: ZeroDust secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: ZeroDust
provider_slug: zerodust-xyz
scheme_count: 2
schemes:
- in: header
  name: apiKey
  parameter: X-API-Key
  sources:
  - openapi/zerodust-xyz-openapi.json
  type: apiKey
- name: bearerAuth
  scheme: bearer
  sources:
  - openapi/zerodust-xyz-openapi.json
  type: http
slug: zerodust-xyz-authentication
source_filename: zerodust-xyz-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/zerodust-xyz-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/zerodust-xyz-openapi.json\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/zerodust-xyz-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/zerodust-xyz/authentication/zerodust-xyz-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Cryptocurrency
- Wallets
- Sweep
- DeFi
- Zero Dust
---
