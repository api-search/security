---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: delynith-com-address-api-openapi.yml
  format: yaml
  label: Delynith Address API
  slug: delynith-com-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delynith-com/openapi/delynith-com-address-api-openapi.yml
- filename: delynith-com-compliance-api-openapi.yml
  format: yaml
  label: Delynith Compliance API
  slug: delynith-com-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delynith-com/openapi/delynith-com-compliance-api-openapi.yml
- filename: delynith-com-defi-api-openapi.yml
  format: yaml
  label: Delynith Defi API
  slug: delynith-com-defi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delynith-com/openapi/delynith-com-defi-api-openapi.yml
- filename: delynith-com-evm-api-openapi.yml
  format: yaml
  label: Delynith Evm API
  slug: delynith-com-evm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delynith-com/openapi/delynith-com-evm-api-openapi.yml
- filename: delynith-com-finance-api-openapi.yml
  format: yaml
  label: Delynith Finance API
  slug: delynith-com-finance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delynith-com/openapi/delynith-com-finance-api-openapi.yml
- filename: delynith-com-fx-api-openapi.yml
  format: yaml
  label: Delynith Fx API
  slug: delynith-com-fx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delynith-com/openapi/delynith-com-fx-api-openapi.yml
- filename: delynith-com-healthcare-api-openapi.yml
  format: yaml
  label: Delynith Healthcare API
  slug: delynith-com-healthcare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delynith-com/openapi/delynith-com-healthcare-api-openapi.yml
- filename: delynith-com-market-api-openapi.yml
  format: yaml
  label: Delynith Market API
  slug: delynith-com-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delynith-com/openapi/delynith-com-market-api-openapi.yml
- filename: delynith-com-news-api-openapi.yml
  format: yaml
  label: Delynith News API
  slug: delynith-com-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delynith-com/openapi/delynith-com-news-api-openapi.yml
- filename: delynith-com-research-api-openapi.yml
  format: yaml
  label: Delynith Research API
  slug: delynith-com-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delynith-com/openapi/delynith-com-research-api-openapi.yml
- filename: delynith-com-security-api-openapi.yml
  format: yaml
  label: Delynith Security API
  slug: delynith-com-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delynith-com/openapi/delynith-com-security-api-openapi.yml
- filename: delynith-com-utility-api-openapi.yml
  format: yaml
  label: Delynith Utility API
  slug: delynith-com-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delynith-com/openapi/delynith-com-utility-api-openapi.yml
- filename: delynith-com-x402-api-openapi.yml
  format: yaml
  label: Delynith X402 API
  slug: delynith-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delynith-com/openapi/delynith-com-x402-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Delynith Authentication
name_suffix: Authentication
oauth_flows: []
overview: Delynith secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Delynith
provider_slug: delynith-com
scheme_count: 1
schemes:
- description: Base64-encoded x402 v2 EIP-3009 payment authorization signed for the exact requirements returned in the HTTP 402 PAYMENT-REQUIRED header (Base mainnet USDC).
  in: header
  name: PaymentSignature
  parameter: PAYMENT-SIGNATURE
  sources:
  - openapi/delynith-com-openapi.yml
  type: apiKey
slug: delynith-com-authentication
source_filename: delynith-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: derived\nsource: openapi/delynith-com-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: PaymentSignature\n  type: apiKey\n  in: header\n  parameter: PAYMENT-SIGNATURE\n  description: Base64-encoded x402 v2 EIP-3009 payment authorization signed for the exact requirements\n    returned in the HTTP 402 PAYMENT-REQUIRED header (Base mainnet USDC).\n  sources:\n  - openapi/delynith-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/delynith-com/authentication/delynith-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Blockchain
- Security
- Artificial Intelligence
- Payments
---
