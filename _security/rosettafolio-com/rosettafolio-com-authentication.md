---
anonymous_access: false
api_key_in:
- header
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Rosetta Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rosetta secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Rosetta
provider_slug: rosettafolio-com
scheme_count: 1
schemes:
- description: API key from Rosetta dashboard
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/rosettafolio-com-openapi.yml
  type: apiKey
slug: rosettafolio-com-authentication
source_filename: rosettafolio-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/rosettafolio-com-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: API key from Rosetta dashboard\n  sources:\n  - openapi/rosettafolio-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/rosettafolio-com/authentication/rosettafolio-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- PDF
- Artificial Intelligence
- MCP
- REST
- Content-Processing
- Company
---
