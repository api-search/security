---
anonymous_access: false
api_key_in:
- header
- query
api_specs:
- filename: rever-catalog-api-openapi.yml
  format: yaml
  label: REVER Catalog API
  slug: rever-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rever/openapi/rever-catalog-api-openapi.yml
- filename: rever-exchanges-api-openapi.yml
  format: yaml
  label: REVER Exchanges API
  slug: rever-exchanges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rever/openapi/rever-exchanges-api-openapi.yml
- filename: rever-logistics-api-openapi.yml
  format: yaml
  label: REVER Logistics API
  slug: rever-logistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rever/openapi/rever-logistics-api-openapi.yml
- filename: rever-orders-api-openapi.yml
  format: yaml
  label: REVER Orders API
  slug: rever-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rever/openapi/rever-orders-api-openapi.yml
- filename: rever-processes-api-openapi.yml
  format: yaml
  label: REVER Processes API
  slug: rever-processes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rever/openapi/rever-processes-api-openapi.yml
- filename: rever-return-reasons-api-openapi.yml
  format: yaml
  label: REVER Return Reasons API
  slug: rever-return-reasons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rever/openapi/rever-return-reasons-api-openapi.yml
- filename: rever-settings-api-openapi.yml
  format: yaml
  label: REVER Settings API
  slug: rever-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rever/openapi/rever-settings-api-openapi.yml
- filename: rever-gift-cards-api-openapi.yml
  format: yaml
  label: REVER Gift Cards API
  slug: rever-gift-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rever/openapi/rever-gift-cards-api-openapi.yml
- filename: rever-promo-codes-api-openapi.yml
  format: yaml
  label: REVER Promo Codes API
  slug: rever-promo-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rever/openapi/rever-promo-codes-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 5
method: derived
name: REVER Authentication
name_suffix: Authentication
oauth_flows: []
overview: REVER secures its APIs with apiKey and http across 5 declared security schemes, as derived from its OpenAPI definitions.
provider_name: REVER
provider_slug: rever
scheme_count: 5
schemes:
- name: BearerAuth
  scheme: bearer
  sources:
  - openapi/rever-admin-openapi.yml
  type: http
- in: header
  name: API Key
  parameter: x-rever-api-key
  sources:
  - openapi/rever-admin-openapi.yml
  type: apiKey
- in: header
  name: ApiKeyAuth
  parameter: X-rever-api-key
  sources:
  - openapi/rever-custom-integration-openapi.yml
  type: apiKey
- in: query
  name: X-REVER-API-KEY
  parameter: X-REVER-API-KEY
  sources:
  - openapi/rever-storefront-openapi.yml
  type: apiKey
- description: Signature of the request, shaped `t={unix_seconds},v1={signature}`, where the signature is a hex HMAC-SHA256 of `{t}.{raw_body}` under the shared secret generated in your dashboard. Validate this header on every incoming webhook request; see Security and Authentication above.
  in: header
  name: REVER Signature
  parameter: X-REVER-Signature
  sources:
  - openapi/rever-webhooks-openapi.yml
  type: apiKey
slug: rever-authentication
source_filename: rever-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/rever-admin-openapi.yml, openapi/rever-custom-integration-openapi.yml, openapi/rever-storefront-openapi.yml,\n  openapi/rever-webhooks-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\n  - query\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/rever-admin-openapi.yml\n- name: API Key\n  type: apiKey\n  in: header\n  parameter: x-rever-api-key\n  sources:\n  - openapi/rever-admin-openapi.yml\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-rever-api-key\n  sources:\n  - openapi/rever-custom-integration-openapi.yml\n- name: X-REVER-API-KEY\n  type: apiKey\n  in: query\n  parameter: X-REVER-API-KEY\n  sources:\n  - openapi/rever-storefront-openapi.yml\n- name: REVER Signature\n  type: apiKey\n  in: header\n  parameter: X-REVER-Signature\n  description: Signature of the request, shaped `t={unix_seconds},v1={signature}`, where the\n   \
  \ signature is a hex HMAC-SHA256 of `{t}.{raw_body}` under the shared secret generated in\n    your dashboard. Validate this header on every incoming webhook request; see Security and\n    Authentication above.\n  sources:\n  - openapi/rever-webhooks-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/rever/authentication/rever-authentication.yml
summary_line: apiKey/http · 5 schemes
tags:
- Company
- Returns
- Exchange
- E-Commerce
- Reverse Logistics
- Refunds
- Webhook
- MCP
---
