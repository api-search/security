---
anonymous_access: false
api_key_in: []
api_specs:
- filename: promptster-dev-prompts-api-openapi.yml
  format: yaml
  label: Promptster Prompts API
  slug: promptster-dev-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptster-dev/openapi/promptster-dev-prompts-api-openapi.yml
- filename: promptster-dev-usage-api-openapi.yml
  format: yaml
  label: Promptster Usage API
  slug: promptster-dev-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptster-dev/openapi/promptster-dev-usage-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Promptster Authentication
name_suffix: Authentication
oauth_flows: []
overview: Promptster secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Promptster
provider_slug: promptster-dev
scheme_count: 1
schemes:
- description: API key (starts with pk_live_ or pk_test_)
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/promptster-dev-openapi.yaml
  type: http
slug: promptster-dev-authentication
source_filename: promptster-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/promptster-dev-openapi.yaml\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: API key (starts with pk_live_ or pk_test_)\n  sources:\n  - openapi/promptster-dev-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/promptster-dev/authentication/promptster-dev-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Monitoring
- Testing
- MCP
---
