---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: everstage-datasheet-api-openapi.yml
  format: yaml
  label: Everstage Datasheet API
  slug: everstage-datasheet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everstage/openapi/everstage-datasheet-api-openapi.yml
- filename: everstage-everstage-cpq-api-openapi.yml
  format: yaml
  label: Everstage Everstage CPQ API
  slug: everstage-everstage-cpq-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everstage/openapi/everstage-everstage-cpq-api-openapi.yml
- filename: everstage-user-api-openapi.yml
  format: yaml
  label: Everstage User API
  slug: everstage-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everstage/openapi/everstage-user-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Everstage Authentication
name_suffix: Authentication
oauth_flows: []
overview: Everstage secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Everstage
provider_slug: everstage
scheme_count: 1
schemes:
- description: API key For Authentication
  in: header
  name: APIKeyHeader
  parameter: x-api-key
  sources:
  - openapi/everstage-openapi.json
  type: apiKey
slug: everstage-authentication
source_filename: everstage-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: derived\nsource: openapi/everstage-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: APIKeyHeader\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: API key For Authentication\n  sources:\n  - openapi/everstage-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/everstage/authentication/everstage-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Sales Compensation
- Commission Tracking
- CPQ
- Revenue Operations
- Finance
- Planning
- Enterprise Software
---
