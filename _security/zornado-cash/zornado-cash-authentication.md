---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: zornado-cash-direct-api-openapi.yml
  format: yaml
  label: Zornado Direct API
  slug: zornado-cash-direct-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zornado-cash/openapi/zornado-cash-direct-api-openapi.yml
- filename: zornado-cash-policy-api-openapi.yml
  format: yaml
  label: Zornado Policy API
  slug: zornado-cash-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zornado-cash/openapi/zornado-cash-policy-api-openapi.yml
- filename: zornado-cash-quotes-api-openapi.yml
  format: yaml
  label: Zornado Quotes API
  slug: zornado-cash-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zornado-cash/openapi/zornado-cash-quotes-api-openapi.yml
- filename: zornado-cash-rates-xml-api-openapi.yml
  format: yaml
  label: Zornado Rates.xml API
  slug: zornado-cash-rates-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zornado-cash/openapi/zornado-cash-rates-xml-api-openapi.yml
- filename: zornado-cash-route-api-openapi.yml
  format: yaml
  label: Zornado Route API
  slug: zornado-cash-route-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zornado-cash/openapi/zornado-cash-route-api-openapi.yml
- filename: zornado-cash-well-known-api-openapi.yml
  format: yaml
  label: Zornado .well Known API
  slug: zornado-cash-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zornado-cash/openapi/zornado-cash-well-known-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Zornado Authentication
name_suffix: Authentication
oauth_flows: []
overview: Zornado secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Zornado
provider_slug: zornado-cash
scheme_count: 2
schemes:
- in: header
  name: RouteToken
  parameter: X-Route-Token
  sources:
  - openapi/zornado-cash-openapi.yml
  type: apiKey
- in: header
  name: ReferralKey
  parameter: X-Referral-Key
  sources:
  - openapi/zornado-cash-openapi.yml
  type: apiKey
slug: zornado-cash-authentication
source_filename: zornado-cash-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/zornado-cash-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: RouteToken\n  type: apiKey\n  in: header\n  parameter: X-Route-Token\n  sources:\n  - openapi/zornado-cash-openapi.yml\n- name: ReferralKey\n  type: apiKey\n  in: header\n  parameter: X-Referral-Key\n  sources:\n  - openapi/zornado-cash-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/zornado-cash/authentication/zornado-cash-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Company
- Cryptocurrency
- Swap
- Monero
- Zcash
- Privacy
- MCP
- Agents
---
