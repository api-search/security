---
anonymous_access: false
api_key_in: []
api_specs:
- filename: kompare-io-destinations-api-openapi.yml
  format: yaml
  label: Kompare travel search Destinations API
  slug: kompare-io-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kompare-io/openapi/kompare-io-destinations-api-openapi.yml
- filename: kompare-io-markets-api-openapi.yml
  format: yaml
  label: Kompare travel search Markets API
  slug: kompare-io-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kompare-io/openapi/kompare-io-markets-api-openapi.yml
- filename: kompare-io-search-api-openapi.yml
  format: yaml
  label: Kompare travel search Search API
  slug: kompare-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kompare-io/openapi/kompare-io-search-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Kompare travel search Authentication
name_suffix: Authentication
oauth_flows: []
overview: Kompare travel search secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Kompare travel search
provider_slug: kompare-io
scheme_count: 1
schemes:
- description: 'Your secret API key from the publisher console: `Authorization: Bearer kmp_live_...`. Server-side only.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/kompare-io-openapi.json
  type: http
slug: kompare-io-authentication
source_filename: kompare-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/kompare-io-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: 'Your secret API key from the publisher console: `Authorization: Bearer kmp_live_...`.\n    Server-side only.'\n  sources:\n  - openapi/kompare-io-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/kompare-io/authentication/kompare-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Travel
- Travel API
- Travel Search
---
