---
anonymous_access: false
api_key_in: []
api_specs:
- filename: scopeai-cc-account-api-openapi.yml
  format: yaml
  label: ScopeAI Account API
  slug: scopeai-cc-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scopeai-cc/openapi/scopeai-cc-account-api-openapi.yml
- filename: scopeai-cc-agents-api-openapi.yml
  format: yaml
  label: ScopeAI Agents API
  slug: scopeai-cc-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scopeai-cc/openapi/scopeai-cc-agents-api-openapi.yml
- filename: scopeai-cc-geo-api-openapi.yml
  format: yaml
  label: ScopeAI Geo API
  slug: scopeai-cc-geo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scopeai-cc/openapi/scopeai-cc-geo-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: ScopeAI Authentication
name_suffix: Authentication
oauth_flows: []
overview: ScopeAI secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: ScopeAI
provider_slug: scopeai-cc
scheme_count: 1
schemes:
- description: 服务端保存的 ScopeAI API key
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/scopeai-cc-openapi.json
  type: http
slug: scopeai-cc-authentication
source_filename: scopeai-cc-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/scopeai-cc-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 服务端保存的 ScopeAI API key\n  sources:\n  - openapi/scopeai-cc-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/scopeai-cc/authentication/scopeai-cc-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Artificial Intelligence
- Aggregator
- Real-Time
- Analytics
- Platform
---
