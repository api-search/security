---
anonymous_access: false
api_key_in: []
api_specs:
- filename: touchstone-cv-agent-api-openapi.yml
  format: yaml
  label: Touchstone Agent API
  slug: touchstone-cv-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/touchstone-cv/openapi/touchstone-cv-agent-api-openapi.yml
- filename: touchstone-cv-auth-api-openapi.yml
  format: yaml
  label: Touchstone Auth API
  slug: touchstone-cv-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/touchstone-cv/openapi/touchstone-cv-auth-api-openapi.yml
- filename: touchstone-cv-checkpoint-api-openapi.yml
  format: yaml
  label: Touchstone Checkpoint API
  slug: touchstone-cv-checkpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/touchstone-cv/openapi/touchstone-cv-checkpoint-api-openapi.yml
- filename: touchstone-cv-cosign-api-openapi.yml
  format: yaml
  label: Touchstone Cosign API
  slug: touchstone-cv-cosign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/touchstone-cv/openapi/touchstone-cv-cosign-api-openapi.yml
- filename: touchstone-cv-d-api-openapi.yml
  format: yaml
  label: Touchstone D API
  slug: touchstone-cv-d-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/touchstone-cv/openapi/touchstone-cv-d-api-openapi.yml
- filename: touchstone-cv-mcp-api-openapi.yml
  format: yaml
  label: Touchstone MCP API
  slug: touchstone-cv-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/touchstone-cv/openapi/touchstone-cv-mcp-api-openapi.yml
- filename: touchstone-cv-recorders-api-openapi.yml
  format: yaml
  label: Touchstone Recorders API
  slug: touchstone-cv-recorders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/touchstone-cv/openapi/touchstone-cv-recorders-api-openapi.yml
- filename: touchstone-cv-well-known-api-openapi.yml
  format: yaml
  label: Touchstone .well Known API
  slug: touchstone-cv-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/touchstone-cv/openapi/touchstone-cv-well-known-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Touchstone Authentication
name_suffix: Authentication
oauth_flows: []
overview: Touchstone secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Touchstone
provider_slug: touchstone-cv
scheme_count: 1
schemes:
- bearerFormat: tsk_
  description: A Touchstone API key (tsk_...), minted on a recorder.
  name: apiKey
  scheme: bearer
  sources:
  - openapi/touchstone-cv-openapi.yml
  type: http
slug: touchstone-cv-authentication
source_filename: touchstone-cv-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/touchstone-cv-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: tsk_\n  description: A Touchstone API key (tsk_...), minted on a recorder.\n  sources:\n  - openapi/touchstone-cv-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/touchstone-cv/authentication/touchstone-cv-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Security
- Data Integrity
- Audit Trail
- Black Box
---
