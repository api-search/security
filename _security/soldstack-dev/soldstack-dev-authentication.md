---
anonymous_access: false
api_key_in:
- header
- query
api_specs:
- filename: soldstack-dev-comps-api-openapi.yml
  format: yaml
  label: SoldStack Comps API
  slug: soldstack-dev-comps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soldstack-dev/openapi/soldstack-dev-comps-api-openapi.yml
- filename: soldstack-dev-values-api-openapi.yml
  format: yaml
  label: SoldStack Values API
  slug: soldstack-dev-values-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soldstack-dev/openapi/soldstack-dev-values-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: SoldStack Authentication
name_suffix: Authentication
oauth_flows: []
overview: SoldStack secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: SoldStack
provider_slug: soldstack-dev
scheme_count: 2
schemes:
- description: Your SoldStack key (ss_...). Get a free one at https://soldstack.dev
  in: header
  name: ApiKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/soldstack-dev-openapi.json
  type: apiKey
- description: 'The same key as a query parameter, for tools that can''t set headers. Prefer the header: URLs end up in logs.'
  in: query
  name: ApiKeyQuery
  parameter: api_key
  sources:
  - openapi/soldstack-dev-openapi.json
  type: apiKey
slug: soldstack-dev-authentication
source_filename: soldstack-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/soldstack-dev-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\n  - query\nschemes:\n- name: ApiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Your SoldStack key (ss_...). Get a free one at https://soldstack.dev\n  sources:\n  - openapi/soldstack-dev-openapi.json\n- name: ApiKeyQuery\n  type: apiKey\n  in: query\n  parameter: api_key\n  description: 'The same key as a query parameter, for tools that can''t set headers. Prefer\n    the header: URLs end up in logs.'\n  sources:\n  - openapi/soldstack-dev-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/soldstack-dev/authentication/soldstack-dev-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Marketplace
- Fashion
- Resale
- Data
---
