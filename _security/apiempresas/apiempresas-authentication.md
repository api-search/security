---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: apiempresas-openapi.yml
  format: yaml
  label: APIEmpresas API
  slug: apiempresas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiempresas/openapi/apiempresas-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: APIEmpresas Authentication
name_suffix: Authentication
oauth_flows: []
overview: APIEmpresas secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: APIEmpresas
provider_slug: apiempresas
scheme_count: 1
schemes:
- description: Introduce tu API Key privada aquí para autenticarte y poder probar los endpoints en tiempo real.
  in: header
  name: ApiKeyAuth
  parameter: X-API-KEY
  sources:
  - openapi/apiempresas-openapi.yml
  type: apiKey
slug: apiempresas-authentication
source_filename: apiempresas-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: derived\nsource: openapi/apiempresas-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-KEY\n  description: Introduce tu API Key privada aquí para autenticarte y poder probar los endpoints\n    en tiempo real.\n  sources:\n  - openapi/apiempresas-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/apiempresas/authentication/apiempresas-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Company Data
- Risk Assessment
- Spanish
- KYB
- Business Registry
- Sanctions Screening
- Public Procurement
- MCP
---
