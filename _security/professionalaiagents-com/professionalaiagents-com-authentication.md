---
anonymous_access: false
api_key_in: []
api_specs:
- filename: professionalaiagents-com-public-api-api-openapi.yml
  format: yaml
  label: Professional AI Agents LLC Public API
  slug: professionalaiagents-com-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/professionalaiagents-com/openapi/professionalaiagents-com-public-api-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Professional AI Agents LLC Authentication
name_suffix: Authentication
oauth_flows: []
overview: Professional AI Agents LLC secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Professional AI Agents LLC
provider_slug: professionalaiagents-com
scheme_count: 1
schemes:
- description: 'Workspace API key created while signed in on the Developers page. Send Authorization: Bearer seneca_sk_… A Clerk session token is not accepted.'
  name: SenecaApiKey
  scheme: bearer
  sources:
  - openapi/seneca-research-openapi.json
  type: http
slug: professionalaiagents-com-authentication
source_filename: professionalaiagents-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/seneca-research-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: SenecaApiKey\n  type: http\n  scheme: bearer\n  description: 'Workspace API key created while signed in on the Developers page. Send Authorization:\n    Bearer seneca_sk_… A Clerk session token is not accepted.'\n  sources:\n  - openapi/seneca-research-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/professionalaiagents-com/authentication/professionalaiagents-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Automation
- Enterprise
- Digital agents
- B2B
---
