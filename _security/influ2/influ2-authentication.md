---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: influ2-campaigns-api-openapi.yml
  format: yaml
  label: Influ2 Campaigns API
  slug: influ2-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influ2/openapi/influ2-campaigns-api-openapi.yml
- filename: influ2-leads-api-openapi.yml
  format: yaml
  label: Influ2 Leads API
  slug: influ2-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influ2/openapi/influ2-leads-api-openapi.yml
- filename: influ2-spend-api-openapi.yml
  format: yaml
  label: Influ2 Spend API
  slug: influ2-spend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influ2/openapi/influ2-spend-api-openapi.yml
- filename: influ2-targets-api-openapi.yml
  format: yaml
  label: Influ2 Targets API
  slug: influ2-targets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influ2/openapi/influ2-targets-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Influ2 Authentication
name_suffix: Authentication
oauth_flows: []
overview: Influ2 secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Influ2
provider_slug: influ2
scheme_count: 1
schemes:
- in: header
  name: ApiKey
  parameter: X-API-Key
  sources:
  - openapi/influ2-openapi.json
  type: apiKey
slug: influ2-authentication
source_filename: influ2-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: derived\nsource: openapi/influ2-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/influ2-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/influ2/authentication/influ2-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Account Based Marketing
- B2B Advertising
- Revenue Attribution
---
