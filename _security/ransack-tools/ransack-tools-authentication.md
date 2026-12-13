---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ransack-tools-fetch-api-openapi.yml
  format: yaml
  label: Ransack Fetch API
  slug: ransack-tools-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ransack-tools/openapi/ransack-tools-fetch-api-openapi.yml
- filename: ransack-tools-research-api-openapi.yml
  format: yaml
  label: Ransack Research API
  slug: ransack-tools-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ransack-tools/openapi/ransack-tools-research-api-openapi.yml
- filename: ransack-tools-search-api-openapi.yml
  format: yaml
  label: Ransack Search API
  slug: ransack-tools-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ransack-tools/openapi/ransack-tools-search-api-openapi.yml
- filename: ransack-tools-tasks-api-openapi.yml
  format: yaml
  label: Ransack Tasks API
  slug: ransack-tools-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ransack-tools/openapi/ransack-tools-tasks-api-openapi.yml
- filename: ransack-tools-usage-api-openapi.yml
  format: yaml
  label: Ransack Usage API
  slug: ransack-tools-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ransack-tools/openapi/ransack-tools-usage-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Ransack Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ransack secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Ransack
provider_slug: ransack-tools
scheme_count: 1
schemes:
- name: bearerAuth
  scheme: bearer
  sources:
  - openapi/ransack-tools-openapi.json
  type: http
slug: ransack-tools-authentication
source_filename: ransack-tools-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/ransack-tools-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/ransack-tools-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/ransack-tools/authentication/ransack-tools-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Search
- Fetch
- Agent Tools
- Software-as-a-Service
---
