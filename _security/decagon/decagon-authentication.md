---
anonymous_access: false
api_key_in: []
api_specs:
- filename: decagon-agent-versioning-api-openapi.yml
  format: yaml
  label: Decagon Agent Versioning API
  slug: decagon-agent-versioning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decagon/openapi/decagon-agent-versioning-api-openapi.yml
- filename: decagon-simulation-api-openapi.yml
  format: yaml
  label: Decagon Simulation API
  slug: decagon-simulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decagon/openapi/decagon-simulation-api-openapi.yml
- filename: decagon-simulations-api-openapi.yml
  format: yaml
  label: Decagon Simulations API
  slug: decagon-simulations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decagon/openapi/decagon-simulations-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Decagon Authentication
name_suffix: Authentication
oauth_flows: []
overview: Decagon secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Decagon
provider_slug: decagon
scheme_count: 1
schemes:
- name: HTTPBearer
  scheme: bearer
  sources:
  - openapi/decagon-openapi.json
  type: http
slug: decagon-authentication
source_filename: decagon-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: derived\nsource: openapi/decagon-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: HTTPBearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/decagon-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/decagon/authentication/decagon-authentication.yml
summary_line: http · 1 scheme
tags:
- Agents
- Artificial Intelligence
- Chat
- Conversational AI
- Customer Experience
- Customer Service
- Enterprise
- Voice
---
