---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: airdropterverifikasi-com-bsc-api-openapi.yml
  format: yaml
  label: Airdrop Terverifikasi Safety Checks Bsc API
  slug: airdropterverifikasi-com-bsc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airdropterverifikasi-com/openapi/airdropterverifikasi-com-bsc-api-openapi.yml
- filename: airdropterverifikasi-com-health-api-openapi.yml
  format: yaml
  label: Airdrop Terverifikasi Safety Checks Health API
  slug: airdropterverifikasi-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airdropterverifikasi-com/openapi/airdropterverifikasi-com-health-api-openapi.yml
- filename: airdropterverifikasi-com-pembayaran-api-openapi.yml
  format: yaml
  label: Airdrop Terverifikasi Safety Checks Pembayaran API
  slug: airdropterverifikasi-com-pembayaran-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airdropterverifikasi-com/openapi/airdropterverifikasi-com-pembayaran-api-openapi.yml
- filename: airdropterverifikasi-com-phishing-api-openapi.yml
  format: yaml
  label: Airdrop Terverifikasi Safety Checks Phishing API
  slug: airdropterverifikasi-com-phishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airdropterverifikasi-com/openapi/airdropterverifikasi-com-phishing-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Airdrop Terverifikasi Safety Checks Authentication
name_suffix: Authentication
oauth_flows: []
overview: Airdrop Terverifikasi Safety Checks secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Airdrop Terverifikasi Safety Checks
provider_slug: airdropterverifikasi-com
scheme_count: 1
schemes:
- description: x402 v2 payment payload (base64 JSON) after receiving HTTP 402
  in: header
  name: x402
  parameter: PAYMENT-SIGNATURE
  sources:
  - openapi/airdropterverifikasi-com-openapi.json
  type: apiKey
slug: airdropterverifikasi-com-authentication
source_filename: airdropterverifikasi-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: derived\nsource: openapi/airdropterverifikasi-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: x402\n  type: apiKey\n  in: header\n  parameter: PAYMENT-SIGNATURE\n  description: x402 v2 payment payload (base64 JSON) after receiving HTTP 402\n  sources:\n  - openapi/airdropterverifikasi-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/airdropterverifikasi-com/authentication/airdropterverifikasi-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Cryptocurrency
- Airdrop
- Security
- Indonesia
---
