---
anonymous_access: false
api_key_in: []
api_specs:
- filename: premierletters-com-agent-api-openapi.yml
  format: yaml
  label: Premier Letters Agent API
  slug: premierletters-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/premierletters-com/openapi/premierletters-com-agent-api-openapi.yml
- filename: premierletters-com-auth-api-openapi.yml
  format: yaml
  label: Premier Letters Auth API
  slug: premierletters-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/premierletters-com/openapi/premierletters-com-auth-api-openapi.yml
- filename: premierletters-com-balance-api-openapi.yml
  format: yaml
  label: Premier Letters Balance API
  slug: premierletters-com-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/premierletters-com/openapi/premierletters-com-balance-api-openapi.yml
- filename: premierletters-com-catalog-api-openapi.yml
  format: yaml
  label: Premier Letters Catalog API
  slug: premierletters-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/premierletters-com/openapi/premierletters-com-catalog-api-openapi.yml
- filename: premierletters-com-config-api-openapi.yml
  format: yaml
  label: Premier Letters Config API
  slug: premierletters-com-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/premierletters-com/openapi/premierletters-com-config-api-openapi.yml
- filename: premierletters-com-orders-api-openapi.yml
  format: yaml
  label: Premier Letters Orders API
  slug: premierletters-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/premierletters-com/openapi/premierletters-com-orders-api-openapi.yml
- filename: premierletters-com-payment-api-openapi.yml
  format: yaml
  label: Premier Letters Payment API
  slug: premierletters-com-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/premierletters-com/openapi/premierletters-com-payment-api-openapi.yml
- filename: premierletters-com-preview-api-openapi.yml
  format: yaml
  label: Premier Letters Preview API
  slug: premierletters-com-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/premierletters-com/openapi/premierletters-com-preview-api-openapi.yml
- filename: premierletters-com-styles-api-openapi.yml
  format: yaml
  label: Premier Letters Styles API
  slug: premierletters-com-styles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/premierletters-com/openapi/premierletters-com-styles-api-openapi.yml
- filename: premierletters-com-validate-api-openapi.yml
  format: yaml
  label: Premier Letters Validate API
  slug: premierletters-com-validate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/premierletters-com/openapi/premierletters-com-validate-api-openapi.yml
- filename: premierletters-com-webhooks-api-openapi.yml
  format: yaml
  label: Premier Letters Webhooks API
  slug: premierletters-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/premierletters-com/openapi/premierletters-com-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Premier Letters Authentication
name_suffix: Authentication
oauth_flows: []
overview: Premier Letters secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Premier Letters
provider_slug: premierletters-com
scheme_count: 1
schemes:
- bearerFormat: pl_live_... | pl_test_...
  description: 'API key from Settings → API keys, or from the agent connect flow. Sent as `Authorization: Bearer pl_live_...`. Live keys (pl_live_) create and charge real orders. Test keys (pl_test_) run the same validation, pricing and return-address checks but never create, charge or send anything: POST /api/v1/orders answers `{ test: true }`, order lists are empty, and balance top-ups, new-card charges and Gro'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/premierletters-com-openapi.json
  type: http
slug: premierletters-com-authentication
source_filename: premierletters-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/premierletters-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: pl_live_... | pl_test_...\n  description: 'API key from Settings → API keys, or from the agent connect flow. Sent as `Authorization:\n    Bearer pl_live_...`. Live keys (pl_live_) create and charge real orders. Test keys (pl_test_)\n    run the same validation, pricing and return-address checks but never create, charge or send\n    anything: POST /api/v1/orders answers `{ test: true }`, order lists are empty, and balance\n    top-ups, new-card charges and Gro'\n  sources:\n  - openapi/premierletters-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/premierletters-com/authentication/premierletters-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Handwritten
- Mail
- Real Paper
- Business
---
