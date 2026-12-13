---
anonymous_access: false
api_key_in: []
api_specs:
- filename: runcabin-com-agentapi-api-openapi.yml
  format: yaml
  label: RunCabin Agent API
  slug: runcabin-com-agentapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runcabin-com/openapi/runcabin-com-agentapi-api-openapi.yml
- filename: runcabin-com-agentlogin-api-openapi.yml
  format: yaml
  label: RunCabin Agent Login API
  slug: runcabin-com-agentlogin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runcabin-com/openapi/runcabin-com-agentlogin-api-openapi.yml
- filename: runcabin-com-agentplanapi-api-openapi.yml
  format: yaml
  label: RunCabin Agent Plan API
  slug: runcabin-com-agentplanapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runcabin-com/openapi/runcabin-com-agentplanapi-api-openapi.yml
- filename: runcabin-com-agentportapi-api-openapi.yml
  format: yaml
  label: RunCabin Agent Port API
  slug: runcabin-com-agentportapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runcabin-com/openapi/runcabin-com-agentportapi-api-openapi.yml
- filename: runcabin-com-instantpublish-api-openapi.yml
  format: yaml
  label: RunCabin Instant Publish API
  slug: runcabin-com-instantpublish-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runcabin-com/openapi/runcabin-com-instantpublish-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: RunCabin Authentication
name_suffix: Authentication
oauth_flows: []
overview: RunCabin secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: RunCabin
provider_slug: runcabin-com
scheme_count: 1
schemes:
- description: A RunCabin API key (cabin_live_...) or an OAuth access token.
  name: bearer
  scheme: bearer
  sources:
  - openapi/dev-runcabin-com-openapi.json
  - openapi/runcabin-com-openapi.json
  type: http
slug: runcabin-com-authentication
source_filename: runcabin-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/dev-runcabin-com-openapi.json, openapi/runcabin-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: A RunCabin API key (cabin_live_...) or an OAuth access token.\n  sources:\n  - openapi/dev-runcabin-com-openapi.json\n  - openapi/runcabin-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/runcabin-com/authentication/runcabin-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Small Business
- Web Development
- AI Builder
- Software-as-a-Service
- Marketing
---
