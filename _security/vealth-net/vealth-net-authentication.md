---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vealth-net-health-api-openapi.yml
  format: yaml
  label: Vealth Health API
  slug: vealth-net-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vealth-net/openapi/vealth-net-health-api-openapi.yml
- filename: vealth-net-labor-api-openapi.yml
  format: yaml
  label: Vealth Labor API
  slug: vealth-net-labor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vealth-net/openapi/vealth-net-labor-api-openapi.yml
- filename: vealth-net-lbc-api-openapi.yml
  format: yaml
  label: Vealth Lbc API
  slug: vealth-net-lbc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vealth-net/openapi/vealth-net-lbc-api-openapi.yml
- filename: vealth-net-michelin-api-openapi.yml
  format: yaml
  label: Vealth Michelin API
  slug: vealth-net-michelin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vealth-net/openapi/vealth-net-michelin-api-openapi.yml
- filename: vealth-net-retire-api-openapi.yml
  format: yaml
  label: Vealth Retire API
  slug: vealth-net-retire-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vealth-net/openapi/vealth-net-retire-api-openapi.yml
- filename: vealth-net-sdg-api-openapi.yml
  format: yaml
  label: Vealth Sdg API
  slug: vealth-net-sdg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vealth-net/openapi/vealth-net-sdg-api-openapi.yml
- filename: vealth-net-work-api-openapi.yml
  format: yaml
  label: Vealth Work API
  slug: vealth-net-work-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vealth-net/openapi/vealth-net-work-api-openapi.yml
- filename: vealth-net-x402-api-openapi.yml
  format: yaml
  label: Vealth X402 API
  slug: vealth-net-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vealth-net/openapi/vealth-net-x402-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Vealth Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vealth secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Vealth
provider_slug: vealth-net
scheme_count: 1
schemes:
- description: x402 payment protocol. On an unauthenticated request, paid endpoints return HTTP 402 with standard `accepts[]` (exact scheme) and a base64 `PAYMENT-REQUIRED` response header. The caller signs an EIP-3009 `transferWithAuthorization` for the quoted amount to the named `payTo` (USDC on Base chainId 8453, or USDG on chainId 4663 where offered) and retries with the base64 payload in the **`X-PAYMENT`**
  name: x402
  scheme: x402
  sources:
  - openapi/vealth-net-openapi.json
  type: http
slug: vealth-net-authentication
source_filename: vealth-net-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/vealth-net-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: x402\n  type: http\n  scheme: x402\n  description: x402 payment protocol. On an unauthenticated request, paid endpoints return HTTP\n    402 with standard `accepts[]` (exact scheme) and a base64 `PAYMENT-REQUIRED` response header.\n    The caller signs an EIP-3009 `transferWithAuthorization` for the quoted amount to the named\n    `payTo` (USDC on Base chainId 8453, or USDG on chainId 4663 where offered) and retries with\n    the base64 payload in the **`X-PAYMENT`**\n  sources:\n  - openapi/vealth-net-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/vealth-net/authentication/vealth-net-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Ecological
- Platform
- Coordination
- Sustainable
---
