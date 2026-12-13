---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: routescan-avm-api-openapi.yml
  format: yaml
  label: Routescan AVM API
  slug: routescan-avm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routescan/openapi/routescan-avm-api-openapi.yml
- filename: routescan-etherscan-api-openapi.yml
  format: yaml
  label: Routescan Etherscan API
  slug: routescan-etherscan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routescan/openapi/routescan-etherscan-api-openapi.yml
- filename: routescan-evm-api-openapi.yml
  format: yaml
  label: Routescan EVM API
  slug: routescan-evm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routescan/openapi/routescan-evm-api-openapi.yml
- filename: routescan-misc-api-openapi.yml
  format: yaml
  label: Routescan Misc API
  slug: routescan-misc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routescan/openapi/routescan-misc-api-openapi.yml
- filename: routescan-pvm-api-openapi.yml
  format: yaml
  label: Routescan PVM API
  slug: routescan-pvm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routescan/openapi/routescan-pvm-api-openapi.yml
- filename: routescan-staking-api-openapi.yml
  format: yaml
  label: Routescan Staking API
  slug: routescan-staking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routescan/openapi/routescan-staking-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Routescan Authentication
name_suffix: Authentication
oauth_flows: []
overview: Routescan secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Routescan
provider_slug: routescan
scheme_count: 1
schemes:
- description: Api Key
  in: header
  name: apiKey
  parameter: apikey
  sources:
  - openapi/routescan-openapi.json
  type: apiKey
slug: routescan-authentication
source_filename: routescan-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-10-27'\nmethod: derived\nsource: openapi/routescan-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: apikey\n  description: Api Key\n  sources:\n  - openapi/routescan-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/routescan/authentication/routescan-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
---
