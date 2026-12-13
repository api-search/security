---
anonymous_access: false
api_key_in: []
api_specs:
- filename: 1lookup-openapi.yml
  format: yaml
  label: 1lookup.dev API
  slug: 1lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1lookup/openapi/1lookup-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: 1lookup.dev Authentication
name_suffix: Authentication
oauth_flows: []
overview: 1lookup.dev secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: 1lookup.dev
provider_slug: 1lookup
scheme_count: 1
schemes:
- description: An API key from the dashboard (1lk_live_... live, 1lk_test_... test).
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/1lookup-openapi.yml
  type: http
slug: 1lookup-authentication
source_filename: 1lookup-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: searched\nsource: https://1lookup.dev/docs/authentication\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: An API key from the dashboard (1lk_live_... live, 1lk_test_... test).\n  sources:\n  - openapi/1lookup-openapi.yml\ndocs: https://1lookup.dev/docs/authentication\nkey_prefixes:\n  live: 1lk_live_\n  test: 1lk_test_\nmcp_oauth: OAuth sign-in for MCP clients (Claude, ChatGPT, Grok); protected-resource\n  metadata at https://1lookup.dev/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/1lookup/authentication/1lookup-authentication.yml
summary_line: http · 1 scheme
tags:
- Phone Validation
- Email Verification
- IP Intelligence
- Data Enrichment
- Company Data
- Fraud and Risk
- Public Registries
- MCP / agent-native
- REST API
---
