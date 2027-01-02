---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: nox-metals-health-api-openapi.yml
  format: yaml
  label: Nox Metals Health API
  slug: nox-metals-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nox-metals/openapi/nox-metals-health-api-openapi.yml
- filename: nox-metals-materials-api-openapi.yml
  format: yaml
  label: Nox Metals Materials API
  slug: nox-metals-materials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nox-metals/openapi/nox-metals-materials-api-openapi.yml
- filename: nox-metals-noxdrops-api-openapi.yml
  format: yaml
  label: Nox Metals Nox Drops API
  slug: nox-metals-noxdrops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nox-metals/openapi/nox-metals-noxdrops-api-openapi.yml
- filename: nox-metals-orders-api-openapi.yml
  format: yaml
  label: Nox Metals Orders API
  slug: nox-metals-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nox-metals/openapi/nox-metals-orders-api-openapi.yml
- filename: nox-metals-prices-api-openapi.yml
  format: yaml
  label: Nox Metals Prices API
  slug: nox-metals-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nox-metals/openapi/nox-metals-prices-api-openapi.yml
- filename: nox-metals-rfqs-api-openapi.yml
  format: yaml
  label: Nox Metals RFQs API
  slug: nox-metals-rfqs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nox-metals/openapi/nox-metals-rfqs-api-openapi.yml
- filename: nox-metals-webhooks-api-openapi.yml
  format: yaml
  label: Nox Metals Webhooks API
  slug: nox-metals-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nox-metals/openapi/nox-metals-webhooks-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Nox Metals Authentication
name_suffix: Authentication
oauth_flows: []
overview: Nox Metals secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Nox Metals
provider_slug: nox-metals
scheme_count: 1
schemes:
- description: Every request carries the API key in the `x-api-key` header. A missing or invalid key gets 401 `unauthorized`; a valid key that lacks the required scope gets 403 `forbidden` (see the scopes artifact for `rfqs:read` and `rfqs:write`).
  in: header
  name: apiKey
  parameter: x-api-key
  sources:
  - openapi/nox-metals-openapi.yml
  type: apiKey
slug: nox-metals-authentication
source_filename: nox-metals-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://noxmetals.com/api-docs\ndocs: https://noxmetals.com/api-docs\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\n  notes: >-\n    Keys are prefixed `nox_live_` for production and `nox_test_` for sandbox\n    (UAT); the sandbox is served on separate hosts\n    (developer-api-uat.noxmetals.com and developer-api-uat.noxmetals.co) and\n    only accepts `nox_test_` keys, and production hosts only accept `nox_live_`\n    keys. Obtain a key from the \"Get a key\" link in the api-docs page.\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: >-\n    Every request carries the API key in the `x-api-key` header. A missing or\n    invalid key gets 401 `unauthorized`; a valid key that lacks the required\n    scope gets 403 `forbidden` (see the scopes artifact for `rfqs:read` and\n    `rfqs:write`).\n  sources:\n  - openapi/nox-metals-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/nox-metals/authentication/nox-metals-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Aluminum
- Metals Supplier
- Cut-to-Size Metal
- Industrial Materials
- Manufacturing
- Fabrication
- Supply Chain
---
