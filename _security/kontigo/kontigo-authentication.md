---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: kontigo-customer-api-openapi.yml
  format: yaml
  label: Kontigo Customer API
  slug: kontigo-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kontigo/openapi/kontigo-customer-api-openapi.yml
- filename: kontigo-transfer-api-openapi.yml
  format: yaml
  label: Kontigo Transfer API
  slug: kontigo-transfer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kontigo/openapi/kontigo-transfer-api-openapi.yml
- filename: kontigo-bank-account-api-openapi.yml
  format: yaml
  label: Kontigo Bank Account API
  slug: kontigo-bank-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kontigo/openapi/kontigo-bank-account-api-openapi.yml
- filename: kontigo-exchange-rates-api-openapi.yml
  format: yaml
  label: Kontigo Exchange Rates API
  slug: kontigo-exchange-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kontigo/openapi/kontigo-exchange-rates-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Kontigo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Kontigo secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Kontigo
provider_slug: kontigo
scheme_count: 1
schemes:
- description: Every request to our API must include an API key in the header. The API key is passed in the x-api-key header.
  in: header
  issuance: Request your API key from `dev@kontigo.lat`. This key is required for every request.
  issuance_source: https://docs.kontigo.lat/docs/getting-started-1.md
  key_validation: Verifies the key’s prefix and its hash. Checks the key status and expiration. Sets the organization context for your requests.
  name: ApiKeyAuth
  parameter: x-api-key
  self_serve: false
  sources:
  - openapi/kontigo-api-documentation-api-openapi.yml
  - https://docs.kontigo.lat/docs/authentication.md
  type: apiKey
slug: kontigo-authentication
source_filename: kontigo-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: searched\nsource: https://docs.kontigo.lat/docs/authentication.md\ndocs: https://docs.kontigo.lat/docs/authentication\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: \"Every request to our API must include an API key in the header. The API key is passed in the x-api-key header.\"\n  key_validation: \"Verifies the key’s prefix and its hash. Checks the key status and expiration. Sets the organization context for your requests.\"\n  issuance: \"Request your API key from `dev@kontigo.lat`. This key is required for every request.\"\n  issuance_source: https://docs.kontigo.lat/docs/getting-started-1.md\n  self_serve: false\n  sources:\n  - openapi/kontigo-api-documentation-api-openapi.yml\n  - https://docs.kontigo.lat/docs/authentication.md\nnote: No OAuth, OIDC or mutual TLS is documented; keys are organization-scoped and issued by email\
  \ request, not from a self-serve console.\n"
source_yaml_url: https://artifacts.apis.io/kontigo/authentication/kontigo-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Fintech
- Neobank
- Stablecoins
- USDC
- Payments
- Latin America
- Y Combinator
---
