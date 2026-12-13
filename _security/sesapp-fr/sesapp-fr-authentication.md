---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sesapp-fr-agent-api-openapi.yml
  format: yaml
  label: SesApp Agent API
  slug: sesapp-fr-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sesapp-fr/openapi/sesapp-fr-agent-api-openapi.yml
- filename: sesapp-fr-mcp-api-openapi.yml
  format: yaml
  label: SesApp MCP API
  slug: sesapp-fr-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sesapp-fr/openapi/sesapp-fr-mcp-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: SesApp Authentication
name_suffix: Authentication
oauth_flows: []
overview: SesApp secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: SesApp
provider_slug: sesapp-fr
scheme_count: 1
schemes:
- name: bearerAuth
  scheme: bearer
  sources:
  - openapi/sesapp-fr-openapi.json
  type: http
slug: sesapp-fr-authentication
source_filename: sesapp-fr-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/sesapp-fr-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/sesapp-fr-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/sesapp-fr/authentication/sesapp-fr-authentication.yml
summary_line: http · 1 scheme
tags:
- Short-Term Rental
- Identity and Access Management
- Webhook
- Software-as-a-Service
- Hospitality
---
