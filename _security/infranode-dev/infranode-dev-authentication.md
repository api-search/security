---
anonymous_access: true
api_key_in: []
api_specs:
- filename: infranode-dev-cities-api-openapi.yml
  format: yaml
  label: InfraNode Cities API
  slug: infranode-dev-cities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranode-dev/openapi/infranode-dev-cities-api-openapi.yml
- filename: infranode-dev-compare-api-openapi.yml
  format: yaml
  label: InfraNode Compare API
  slug: infranode-dev-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranode-dev/openapi/infranode-dev-compare-api-openapi.yml
- filename: infranode-dev-live-api-openapi.yml
  format: yaml
  label: InfraNode Live API
  slug: infranode-dev-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranode-dev/openapi/infranode-dev-live-api-openapi.yml
- filename: infranode-dev-meta-api-openapi.yml
  format: yaml
  label: InfraNode Meta API
  slug: infranode-dev-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranode-dev/openapi/infranode-dev-meta-api-openapi.yml
- filename: infranode-dev-stations-api-openapi.yml
  format: yaml
  label: InfraNode Stations API
  slug: infranode-dev-stations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranode-dev/openapi/infranode-dev-stations-api-openapi.yml
auth_types:
- none
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: InfraNode Authentication
name_suffix: Authentication
oauth_flows: []
overview: InfraNode secures its APIs with none across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: InfraNode
provider_slug: infranode-dev
scheme_count: 1
schemes:
- description: 'No. The API is open and keyless: every endpoint is publicly readable, no signup, no key. Calls are simply limited per IP.'
  name: keyless
  type: none
slug: infranode-dev-authentication
source_filename: infranode-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://infranode.dev/en/\n- openapi/_original/infranode-dev-openapi.yaml\nsummary:\n  types:\n  - none\nschemes:\n- name: keyless\n  type: none\n  description: 'No. The API is open and keyless: every endpoint is publicly readable, no signup, no key. Calls are simply limited per IP.'\ndocs: https://infranode.dev/en/quickstart/\nnote: The OpenAPI declares no securitySchemes, which agrees with the docs; unauthenticated GETs of /api/v1/cities and /api/v1/sources answered\n  200.\n"
source_yaml_url: https://artifacts.apis.io/infranode-dev/authentication/infranode-dev-authentication.yml
summary_line: none · 1 scheme
tags:
- Company
- Open Data
- Germany
- Cities
- Public APIs
- MCP
- Weather
- Transit
---
