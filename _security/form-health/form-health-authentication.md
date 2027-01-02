---
anonymous_access: false
api_key_in: []
api_specs:
- filename: form-health-core-api-openapi.yml
  format: yaml
  label: Form Health Core API
  slug: form-health-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/form-health/openapi/form-health-core-api-openapi.yml
- filename: form-health-mcp-api-openapi.yml
  format: yaml
  label: Form Health MCP API
  slug: form-health-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/form-health/openapi/form-health-mcp-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Form Health Authentication
name_suffix: Authentication
oauth_flows: []
overview: Form Health secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Form Health
provider_slug: form-health
scheme_count: 1
schemes:
- description: Optional alternative to the session cookie where the host configures `ReactiveAdmin::Auth::Bearer`. Bearer requests skip CSRF and never fall back to cookies. With scopes, reads need `config.mcp.read_scope` and writes `write_scope`; a missing scope is 403 `insufficient_scope`.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/form-health-openapi.yaml
  type: http
slug: form-health-authentication
source_filename: form-health-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: derived\nsource: openapi/form-health-openapi.yaml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Optional alternative to the session cookie where the host configures `ReactiveAdmin::Auth::Bearer`.\n    Bearer requests skip CSRF and never fall back to cookies. With scopes, reads need `config.mcp.read_scope`\n    and writes `write_scope`; a missing scope is 403 `insufficient_scope`.\n  sources:\n  - openapi/form-health-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/form-health/authentication/form-health-authentication.yml
summary_line: http · 1 scheme
tags:
- Weight Loss
- Obesity Management
- Health Plans
- Clinical Care
---
