---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: piazzainfesta-it-categorie-api-openapi.yml
  format: yaml
  label: Piazza in Festa Categorie API
  slug: piazzainfesta-it-categorie-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/piazzainfesta-it/openapi/piazzainfesta-it-categorie-api-openapi.yml
- filename: piazzainfesta-it-comuni-api-openapi.yml
  format: yaml
  label: Piazza in Festa Comuni API
  slug: piazzainfesta-it-comuni-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/piazzainfesta-it/openapi/piazzainfesta-it-comuni-api-openapi.yml
- filename: piazzainfesta-it-eventi-api-openapi.yml
  format: yaml
  label: Piazza in Festa Eventi API
  slug: piazzainfesta-it-eventi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/piazzainfesta-it/openapi/piazzainfesta-it-eventi-api-openapi.yml
- filename: piazzainfesta-it-regioni-api-openapi.yml
  format: yaml
  label: Piazza in Festa Regioni API
  slug: piazzainfesta-it-regioni-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/piazzainfesta-it/openapi/piazzainfesta-it-regioni-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Piazza in Festa Authentication
name_suffix: Authentication
oauth_flows: []
overview: Piazza in Festa secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Piazza in Festa
provider_slug: piazzainfesta-it
scheme_count: 1
schemes:
- in: header
  name: ApiKey
  parameter: X-Api-Key
  sources:
  - openapi/piazzainfesta-it-openapi.json
  type: apiKey
slug: piazzainfesta-it-authentication
source_filename: piazzainfesta-it-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: derived\nsource: openapi/piazzainfesta-it-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKey\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  sources:\n  - openapi/piazzainfesta-it-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/piazzainfesta-it/authentication/piazzainfesta-it-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Italian
- Event
- Mapping
- Open Data
- Community
---
