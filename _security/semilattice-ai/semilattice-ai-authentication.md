---
anonymous_access: false
api_key_in: []
api_specs:
- filename: semilattice-ai-context-api-openapi.yml
  format: yaml
  label: Semilattice Context API
  slug: semilattice-ai-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semilattice-ai/openapi/semilattice-ai-context-api-openapi.yml
- filename: semilattice-ai-projects-api-openapi.yml
  format: yaml
  label: Semilattice Projects API
  slug: semilattice-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semilattice-ai/openapi/semilattice-ai-projects-api-openapi.yml
- filename: semilattice-ai-rounds-api-openapi.yml
  format: yaml
  label: Semilattice Rounds API
  slug: semilattice-ai-rounds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semilattice-ai/openapi/semilattice-ai-rounds-api-openapi.yml
- filename: semilattice-ai-simulation-schema-api-openapi.yml
  format: yaml
  label: Semilattice Simulation Schema API
  slug: semilattice-ai-simulation-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semilattice-ai/openapi/semilattice-ai-simulation-schema-api-openapi.yml
- filename: semilattice-ai-simulations-api-openapi.yml
  format: yaml
  label: Semilattice Simulations API
  slug: semilattice-ai-simulations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semilattice-ai/openapi/semilattice-ai-simulations-api-openapi.yml
- filename: semilattice-ai-user-models-api-openapi.yml
  format: yaml
  label: Semilattice User Models API
  slug: semilattice-ai-user-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semilattice-ai/openapi/semilattice-ai-user-models-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Semilattice Authentication
name_suffix: Authentication
oauth_flows: []
overview: Semilattice secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Semilattice
provider_slug: semilattice-ai
scheme_count: 1
schemes:
- name: BearerAuth
  scheme: bearer
  sources:
  - openapi/semilattice-ai-openapi.json
  type: http
slug: semilattice-ai-authentication
source_filename: semilattice-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/semilattice-ai-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/semilattice-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/semilattice-ai/authentication/semilattice-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Simulation
- Agents
- User Feedback
- Platform
---
