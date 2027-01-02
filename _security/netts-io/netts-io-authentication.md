---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: netts-io-account-api-openapi.yml
  format: yaml
  label: Netts Account API
  slug: netts-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netts-io/openapi/netts-io-account-api-openapi.yml
- filename: netts-io-aml-api-openapi.yml
  format: yaml
  label: Netts AML API
  slug: netts-io-aml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netts-io/openapi/netts-io-aml-api-openapi.yml
- filename: netts-io-balances-api-openapi.yml
  format: yaml
  label: Netts Balances API
  slug: netts-io-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netts-io/openapi/netts-io-balances-api-openapi.yml
- filename: netts-io-bandwidth-api-openapi.yml
  format: yaml
  label: Netts Bandwidth API
  slug: netts-io-bandwidth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netts-io/openapi/netts-io-bandwidth-api-openapi.yml
- filename: netts-io-energy-api-openapi.yml
  format: yaml
  label: Netts Energy API
  slug: netts-io-energy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netts-io/openapi/netts-io-energy-api-openapi.yml
- filename: netts-io-host-mode-api-openapi.yml
  format: yaml
  label: Netts Host Mode API
  slug: netts-io-host-mode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netts-io/openapi/netts-io-host-mode-api-openapi.yml
- filename: netts-io-postpaid-api-openapi.yml
  format: yaml
  label: Netts Postpaid API
  slug: netts-io-postpaid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netts-io/openapi/netts-io-postpaid-api-openapi.yml
- filename: netts-io-pricing-api-openapi.yml
  format: yaml
  label: Netts Pricing API
  slug: netts-io-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netts-io/openapi/netts-io-pricing-api-openapi.yml
- filename: netts-io-reports-api-openapi.yml
  format: yaml
  label: Netts Reports API
  slug: netts-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netts-io/openapi/netts-io-reports-api-openapi.yml
- filename: netts-io-sub-users-api-openapi.yml
  format: yaml
  label: Netts Sub Users API
  slug: netts-io-sub-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netts-io/openapi/netts-io-sub-users-api-openapi.yml
- filename: netts-io-usdt-api-openapi.yml
  format: yaml
  label: Netts USDT API
  slug: netts-io-usdt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netts-io/openapi/netts-io-usdt-api-openapi.yml
- filename: netts-io-webhooks-api-openapi.yml
  format: yaml
  label: Netts Webhooks API
  slug: netts-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netts-io/openapi/netts-io-webhooks-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Netts Authentication
name_suffix: Authentication
oauth_flows: []
overview: Netts secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Netts
provider_slug: netts-io
scheme_count: 1
schemes:
- description: API key from the dashboard. Some Host Mode endpoints also accept the key as an `api_key` field in the request body — this is stated in the schema of the particular operation.
  in: header
  name: ApiKeyAuth
  parameter: X-API-KEY
  sources:
  - openapi/netts-io-openapi.yml
  type: apiKey
slug: netts-io-authentication
source_filename: netts-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/netts-io-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-KEY\n  description: API key from the dashboard. Some Host Mode endpoints also accept the key as an\n    `api_key` field in the request body — this is stated in the schema of the particular operation.\n  sources:\n  - openapi/netts-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/netts-io/authentication/netts-io-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- TRON
- Blockchain
- Cryptocurrency
- Energy Rental
- USDT
- AML
- Compliance
- MCP
---
