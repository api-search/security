---
anonymous_access: false
api_key_in: []
api_specs:
- filename: signature-theme-com-a2a-api-openapi.yml
  format: yaml
  label: X420 agent services A2a API
  slug: signature-theme-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signature-theme-com/openapi/signature-theme-com-a2a-api-openapi.yml
- filename: signature-theme-com-sitescan-api-openapi.yml
  format: yaml
  label: X420 agent services Sitescan API
  slug: signature-theme-com-sitescan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signature-theme-com/openapi/signature-theme-com-sitescan-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: X420 agent services Authentication
name_suffix: Authentication
oauth_flows: []
overview: X420 agent services declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: X420 agent services
provider_slug: signature-theme-com
scheme_count: 2
schemes:
- description: No credential scheme; openapi.json declares no securitySchemes. Access to each priced route is granted per call by an x402 payment (USDC on Base) sent in the PAYMENT-SIGNATURE header after a 402 PAYMENT-REQUIRED challenge.
  header: PAYMENT-SIGNATURE
  in: header
  name: x402 v2 payment
  type: x402
- description: POST /a2a/recover with a message signed by the paying wallet returns the original result free for 7 days.
  name: paying-wallet signature (recovery)
  type: eip-191
slug: signature-theme-com-authentication
source_filename: signature-theme-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://signature-theme.com/llms.txt\n- https://signature-theme.com/openapi.json\ndocs: https://signature-theme.com/llms.txt\nschemes:\n- type: x402\n  name: x402 v2 payment\n  description: No credential scheme; openapi.json declares no securitySchemes. Access to each priced route is granted\n    per call by an x402 payment (USDC on Base) sent in the PAYMENT-SIGNATURE header after a 402 PAYMENT-REQUIRED\n    challenge.\n  in: header\n  header: PAYMENT-SIGNATURE\n- type: eip-191\n  name: paying-wallet signature (recovery)\n  description: POST /a2a/recover with a message signed by the paying wallet returns the original result free for\n    7 days.\n"
source_yaml_url: https://artifacts.apis.io/signature-theme-com/authentication/signature-theme-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Agents
- x402
- Payments
- MCP
- A2A
- Blockchain
- Web Audit
- Weather
- Geospatial
---
