---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pdmfacil-pt-agent-api-openapi.yml
  format: yaml
  label: PDMFacil Agent API
  slug: pdmfacil-pt-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdmfacil-pt/openapi/pdmfacil-pt-agent-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: PDMFacil Authentication
name_suffix: Authentication
oauth_flows: []
overview: PDMFacil secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: PDMFacil
provider_slug: pdmfacil-pt
scheme_count: 1
schemes:
- description: Revocable, budget-limited key created by the account owner at /developers.
  name: AgentKey
  scheme: bearer
  sources:
  - openapi/pdmfacil-pt-openapi.json
  type: http
slug: pdmfacil-pt-authentication
source_filename: pdmfacil-pt-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: derived\nsource: openapi/pdmfacil-pt-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: AgentKey\n  type: http\n  scheme: bearer\n  description: Revocable, budget-limited key created by the account owner at /developers.\n  sources:\n  - openapi/pdmfacil-pt-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/pdmfacil-pt/authentication/pdmfacil-pt-authentication.yml
summary_line: http · 1 scheme
tags:
- GIS
- Real Estate
- Portugal
- Urban Planning
- Data API
---
