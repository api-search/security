---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sablebolt-io-catalog-api-openapi.yml
  format: yaml
  label: Sablebolt Catalog API
  slug: sablebolt-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sablebolt-io/openapi/sablebolt-io-catalog-api-openapi.yml
- filename: sablebolt-io-market-api-openapi.yml
  format: yaml
  label: Sablebolt Market API
  slug: sablebolt-io-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sablebolt-io/openapi/sablebolt-io-market-api-openapi.yml
- filename: sablebolt-io-pricing-api-openapi.yml
  format: yaml
  label: Sablebolt Pricing API
  slug: sablebolt-io-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sablebolt-io/openapi/sablebolt-io-pricing-api-openapi.yml
- filename: sablebolt-io-swaps-api-openapi.yml
  format: yaml
  label: Sablebolt Swaps API
  slug: sablebolt-io-swaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sablebolt-io/openapi/sablebolt-io-swaps-api-openapi.yml
- filename: sablebolt-io-system-api-openapi.yml
  format: yaml
  label: Sablebolt System API
  slug: sablebolt-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sablebolt-io/openapi/sablebolt-io-system-api-openapi.yml
auth_types: []
description: Sablebolt's swap API does not require an API key. A management token is issued when registering a webhook and must be sent as a Bearer token in the Authorization header for subscription management.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Sablebolt Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sablebolt declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Sablebolt
provider_slug: sablebolt-io
scheme_count: 1
schemes:
- evidence: 'Registering a webhook returns a management token, shown once, that replacing or removing the subscription requires as `Authorization: Bearer <token>`'
  header: Authorization
  how_to_obtain: Returned once when creating a webhook subscription
  location: header
  name: Webhook management token
  type: http-bearer
slug: sablebolt-io-authentication
source_filename: sablebolt-io-authentication.yml
source_heading: Authentication Profile
source_url: https://sablebolt.io/blog/a-swap-api-without-an-api-key-what-an-agent-can-do.md
source_yaml: "generated: '2026-12-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://sablebolt.io/blog/a-swap-api-without-an-api-key-what-an-agent-can-do.md\nsources:\n- https://sablebolt.io/blog/a-swap-api-without-an-api-key-what-an-agent-can-do.md\n- https://sablebolt.io/blog/the-fee-token-why-usdt-needs-trx-bnb-eth-ton-sol.md\ndescription: Sablebolt's swap API does not require an API key. A management token is issued when registering a webhook and must be sent as a Bearer\n  token in the Authorization header for subscription management.\nschemes:\n- type: http-bearer\n  name: Webhook management token\n  evidence: 'Registering a webhook returns a management token, shown once, that replacing or removing the subscription requires as `Authorization:\n    Bearer <token>`'\n  location: header\n  header: Authorization\n  how_to_obtain: Returned once when creating a webhook subscription\ndocs: https://sablebolt.io/blog/a-swap-api-without-an-api-key-what-an-agent-can-do.md\n"
source_yaml_url: https://artifacts.apis.io/sablebolt-io/authentication/sablebolt-io-authentication.yml
summary_line: 1 scheme
tags:
- Crypto Swaps
- Privacy
- No Account
- AI-powered
- Payment Links
---
