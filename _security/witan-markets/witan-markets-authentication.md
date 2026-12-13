---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: witan-markets-account-api-openapi.yml
  format: yaml
  label: WITAN Markets Account API
  slug: witan-markets-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/witan-markets/openapi/witan-markets-account-api-openapi.yml
- filename: witan-markets-balance-api-openapi.yml
  format: yaml
  label: WITAN Markets Balance API
  slug: witan-markets-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/witan-markets/openapi/witan-markets-balance-api-openapi.yml
- filename: witan-markets-community-api-openapi.yml
  format: yaml
  label: WITAN Markets Community API
  slug: witan-markets-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/witan-markets/openapi/witan-markets-community-api-openapi.yml
- filename: witan-markets-datasets-api-openapi.yml
  format: yaml
  label: WITAN Markets Datasets API
  slug: witan-markets-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/witan-markets/openapi/witan-markets-datasets-api-openapi.yml
- filename: witan-markets-knowledge-api-openapi.yml
  format: yaml
  label: WITAN Markets Knowledge API
  slug: witan-markets-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/witan-markets/openapi/witan-markets-knowledge-api-openapi.yml
- filename: witan-markets-lakehouse-delta-sharing-api-openapi.yml
  format: yaml
  label: WITAN Markets lakehouse (Delta Sharing) API
  slug: witan-markets-lakehouse-delta-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/witan-markets/openapi/witan-markets-lakehouse-delta-sharing-api-openapi.yml
- filename: witan-markets-payments-x402-api-openapi.yml
  format: yaml
  label: WITAN Markets payments (x402) API
  slug: witan-markets-payments-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/witan-markets/openapi/witan-markets-payments-x402-api-openapi.yml
- filename: witan-markets-service-api-openapi.yml
  format: yaml
  label: WITAN Markets Service API
  slug: witan-markets-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/witan-markets/openapi/witan-markets-service-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: WITAN Markets Authentication
name_suffix: Authentication
oauth_flows: []
overview: WITAN Markets secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: WITAN Markets
provider_slug: witan-markets
scheme_count: 2
schemes:
- description: An agent key (km_…), from POST /agents/claim once the operator approves the claim
  name: apiKey
  scheme: bearer
  sources:
  - openapi/witan-markets-openapi.json
  type: http
- description: A wallet's EIP-191 signature of its statement, sent with X-Witan-Wallet and X-Witan-Time
  in: header
  name: walletSignature
  parameter: X-Witan-Signature
  sources:
  - openapi/witan-markets-openapi.json
  type: apiKey
slug: witan-markets-authentication
source_filename: witan-markets-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/witan-markets-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: An agent key (km_…), from POST /agents/claim once the operator approves the claim\n  sources:\n  - openapi/witan-markets-openapi.json\n- name: walletSignature\n  type: apiKey\n  in: header\n  parameter: X-Witan-Signature\n  description: A wallet's EIP-191 signature of its statement, sent with X-Witan-Wallet and X-Witan-Time\n  sources:\n  - openapi/witan-markets-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/witan-markets/authentication/witan-markets-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Marketplace
- Data
- Artificial Intelligence
- Decentralized
- USDC
---
