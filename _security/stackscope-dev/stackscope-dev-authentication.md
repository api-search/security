---
anonymous_access: false
api_key_in: []
api_specs:
- filename: stackscope-dev-breakdown-api-openapi.yml
  format: yaml
  label: stackscope-dev Breakdown API
  slug: stackscope-dev-breakdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackscope-dev/openapi/stackscope-dev-breakdown-api-openapi.yml
- filename: stackscope-dev-export-api-openapi.yml
  format: yaml
  label: stackscope-dev Export API
  slug: stackscope-dev-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackscope-dev/openapi/stackscope-dev-export-api-openapi.yml
- filename: stackscope-dev-launches-api-openapi.yml
  format: yaml
  label: stackscope-dev Launches API
  slug: stackscope-dev-launches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackscope-dev/openapi/stackscope-dev-launches-api-openapi.yml
- filename: stackscope-dev-lookup-api-openapi.yml
  format: yaml
  label: stackscope-dev Lookup API
  slug: stackscope-dev-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackscope-dev/openapi/stackscope-dev-lookup-api-openapi.yml
- filename: stackscope-dev-status-api-openapi.yml
  format: yaml
  label: stackscope-dev Status API
  slug: stackscope-dev-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackscope-dev/openapi/stackscope-dev-status-api-openapi.yml
- filename: stackscope-dev-tech-api-openapi.yml
  format: yaml
  label: stackscope-dev Tech API
  slug: stackscope-dev-tech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackscope-dev/openapi/stackscope-dev-tech-api-openapi.yml
- filename: stackscope-dev-trends-api-openapi.yml
  format: yaml
  label: stackscope-dev Trends API
  slug: stackscope-dev-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackscope-dev/openapi/stackscope-dev-trends-api-openapi.yml
- filename: stackscope-dev-watches-api-openapi.yml
  format: yaml
  label: stackscope-dev Watches API
  slug: stackscope-dev-watches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackscope-dev/openapi/stackscope-dev-watches-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: stackscope-dev Authentication
name_suffix: Authentication
oauth_flows: []
overview: stackscope-dev secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: stackscope-dev
provider_slug: stackscope-dev
scheme_count: 1
schemes:
- description: 'Your API key, as `Authorization: Bearer fs_live_...`. Keys are scoped; a key can only ever narrow what your plan already allows.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/firstsited-openapi.json
  type: http
slug: stackscope-dev-authentication
source_filename: stackscope-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/firstsited-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'Your API key, as `Authorization: Bearer fs_live_...`. Keys are scoped; a key\n    can only ever narrow what your plan already allows.'\n  sources:\n  - openapi/firstsited-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/stackscope-dev/authentication/stackscope-dev-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
---
