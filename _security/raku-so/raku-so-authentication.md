---
anonymous_access: false
api_key_in: []
api_specs:
- filename: raku-so-entities-api-openapi.yml
  format: yaml
  label: Raku Entities API
  slug: raku-so-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raku-so/openapi/raku-so-entities-api-openapi.yml
- filename: raku-so-memories-api-openapi.yml
  format: yaml
  label: Raku Memories API
  slug: raku-so-memories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raku-so/openapi/raku-so-memories-api-openapi.yml
- filename: raku-so-search-api-openapi.yml
  format: yaml
  label: Raku Search API
  slug: raku-so-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raku-so/openapi/raku-so-search-api-openapi.yml
- filename: raku-so-system-api-openapi.yml
  format: yaml
  label: Raku System API
  slug: raku-so-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raku-so/openapi/raku-so-system-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Raku Authentication
name_suffix: Authentication
oauth_flows: []
overview: Raku secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Raku
provider_slug: raku-so
scheme_count: 1
schemes:
- name: HTTPBearer
  scheme: bearer
  sources:
  - openapi/raku-so-openapi.json
  type: http
slug: raku-so-authentication
source_filename: raku-so-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/raku-so-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: HTTPBearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/raku-so-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/raku-so/authentication/raku-so-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Visual Inspection
- Platform
- Enterprise
- Australia
---
