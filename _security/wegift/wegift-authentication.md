---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: wegift-balance-api-openapi.yml
  format: yaml
  label: Wegift Balance API
  slug: wegift-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wegift/openapi/wegift-balance-api-openapi.yml
- filename: wegift-orders-api-openapi.yml
  format: yaml
  label: Wegift Orders API
  slug: wegift-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wegift/openapi/wegift-orders-api-openapi.yml
- filename: wegift-products-api-openapi.yml
  format: yaml
  label: Wegift Products API
  slug: wegift-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wegift/openapi/wegift-products-api-openapi.yml
- filename: wegift-shop-api-openapi.yml
  format: yaml
  label: Wegift Shop API
  slug: wegift-shop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wegift/openapi/wegift-shop-api-openapi.yml
- filename: wegift-utility-api-openapi.yml
  format: yaml
  label: Wegift Utility API
  slug: wegift-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wegift/openapi/wegift-utility-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Wegift Authentication
name_suffix: Authentication
oauth_flows: []
overview: Wegift secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Wegift
provider_slug: wegift
scheme_count: 1
schemes:
- description: The Runa API uses API keys to authenticate requests. API keys are sent via the X-Api-Key header. Keys are a short prefix and a secret separated by a dot; the entire key is shown only once, at creation.
  expiration: 12 months (the default) or No expiration, chosen at creation; keys expire at 00:00 UTC on their expiry date and are then rejected with 403 forbidden.
  in: header
  key_prefixes:
    playground: XX
    production: wg
  management: https://app.runa.io/api-keys
  name: ApiKeyAuth
  parameter: X-Api-Key
  scoped: true
  scopes_ref: scopes/wegift-scopes.yml
  sources:
  - openapi/wegift-openapi.yml
  - https://developer.runa.io/best-practices/authentication
  - https://developer.runa.io/getting-started/environments
  type: apiKey
slug: wegift-authentication
source_filename: wegift-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://developer.runa.io/best-practices/authentication\ndocs: https://developer.runa.io/best-practices/authentication\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  description: \"The Runa API uses API keys to authenticate requests. API keys are sent via the X-Api-Key header. Keys are a short prefix and a secret separated by a dot; the entire key is shown only once, at creation.\"\n  key_prefixes:\n    production: wg\n    playground: XX\n  scoped: true\n  scopes_ref: scopes/wegift-scopes.yml\n  expiration: \"12 months (the default) or No expiration, chosen at creation; keys expire at 00:00 UTC on their expiry date and are then rejected with 403 forbidden.\"\n  management: https://app.runa.io/api-keys\n  sources:\n  - openapi/wegift-openapi.yml\n  - https://developer.runa.io/best-practices/authentication\n  - https://developer.runa.io/getting-started/environments\n"
source_yaml_url: https://artifacts.apis.io/wegift/authentication/wegift-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
---
