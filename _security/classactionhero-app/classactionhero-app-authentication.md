---
anonymous_access: false
api_key_in:
- query
api_specs:
- filename: classactionhero-app-openapi.yml
  format: yaml
  label: Class Action Hero Settlements API
  slug: settlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/classactionhero-app/openapi/classactionhero-app-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Class Action Hero Authentication
name_suffix: Authentication
oauth_flows: []
overview: Class Action Hero secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Class Action Hero
provider_slug: classactionhero-app
scheme_count: 2
schemes:
- description: Class Action Hero API key.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/classactionhero-app-openapi.yml
  type: http
- description: Class Action Hero API key supplied as a GET query parameter.
  in: query
  name: apiKeyQuery
  parameter: key
  sources:
  - openapi/classactionhero-app-openapi.yml
  type: apiKey
slug: classactionhero-app-authentication
source_filename: classactionhero-app-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: derived\nsource: openapi/classactionhero-app-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - query\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Class Action Hero API key.\n  sources:\n  - openapi/classactionhero-app-openapi.yml\n- name: apiKeyQuery\n  type: apiKey\n  in: query\n  parameter: key\n  description: Class Action Hero API key supplied as a GET query parameter.\n  sources:\n  - openapi/classactionhero-app-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/classactionhero-app/authentication/classactionhero-app-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Class Actions
- Legal
- Settlement
- Consumer Protection
- Open Data
- MCP
---
