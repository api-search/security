---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: xrplme-online-paid-x402-api-openapi.yml
  format: yaml
  label: XRPLME Paid (x402) API
  slug: xrplme-online-paid-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xrplme-online/openapi/xrplme-online-paid-x402-api-openapi.yml
- filename: xrplme-online-wc-api-openapi.yml
  format: yaml
  label: XRPLME Wc API
  slug: xrplme-online-wc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xrplme-online/openapi/xrplme-online-wc-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: XRPLME Authentication
name_suffix: Authentication
oauth_flows: []
overview: XRPLME secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: XRPLME
provider_slug: xrplme-online
scheme_count: 1
schemes:
- description: x402 payment proof header obtained out-of-band. No wallet, seed, or key is ever transmitted to or stored by this API.
  in: header
  name: x402
  parameter: X-PAYMENT-SIGNATURE
  sources:
  - openapi/xrplme-online-openapi.json
  type: apiKey
slug: xrplme-online-authentication
source_filename: xrplme-online-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/xrplme-online-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: x402\n  type: apiKey\n  in: header\n  parameter: X-PAYMENT-SIGNATURE\n  description: x402 payment proof header obtained out-of-band. No wallet, seed, or key is ever\n    transmitted to or stored by this API.\n  sources:\n  - openapi/xrplme-online-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/xrplme-online/authentication/xrplme-online-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Artificial Intelligence
- Creative Tools
- Data
- Payments
- XRP
- No Sign Up
---
