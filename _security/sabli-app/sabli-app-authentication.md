---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sabli-app-match-api-openapi.yml
  format: yaml
  label: Sabli Match API
  slug: sabli-app-match-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sabli-app/openapi/sabli-app-match-api-openapi.yml
- filename: sabli-app-minds-api-openapi.yml
  format: yaml
  label: Sabli Minds API
  slug: sabli-app-minds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sabli-app/openapi/sabli-app-minds-api-openapi.yml
- filename: sabli-app-runs-api-openapi.yml
  format: yaml
  label: Sabli Runs API
  slug: sabli-app-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sabli-app/openapi/sabli-app-runs-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Sabli Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sabli secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Sabli
provider_slug: sabli-app
scheme_count: 1
schemes:
- description: A Sabli API key (mk_…), from https://sabli.app/connect
  name: apiKey
  scheme: bearer
  sources:
  - openapi/sabli-app-openapi.yml
  type: http
slug: sabli-app-authentication
source_filename: sabli-app-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/sabli-app-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: A Sabli API key (mk_…), from https://sabli.app/connect\n  sources:\n  - openapi/sabli-app-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/sabli-app/authentication/sabli-app-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Marketplace
- Expert Advice
- MCP
- Software-as-a-Service
---
