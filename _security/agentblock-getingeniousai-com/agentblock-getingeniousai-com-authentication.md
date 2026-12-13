---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: agentblock-getingeniousai-com-openapi.yml
  format: yaml
  label: AgentBlock API
  slug: agentblock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentblock-getingeniousai-com/openapi/agentblock-getingeniousai-com-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: AgentBlock (Ingenious AI) Authentication
name_suffix: Authentication
oauth_flows: []
overview: AgentBlock (Ingenious AI) secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: AgentBlock (Ingenious AI)
provider_slug: agentblock-getingeniousai-com
scheme_count: 1
schemes:
- in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/agentblock-getingeniousai-com-openapi.yml
  type: apiKey
slug: agentblock-getingeniousai-com-authentication
source_filename: agentblock-getingeniousai-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: derived\nsource: openapi/agentblock-getingeniousai-com-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/agentblock-getingeniousai-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/agentblock-getingeniousai-com/authentication/agentblock-getingeniousai-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Artificial Intelligence
- Security
- Blocking
- Web
---
