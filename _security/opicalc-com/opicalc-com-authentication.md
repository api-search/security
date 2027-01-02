---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: opicalc-com-openapi.yml
  format: yaml
  label: OpiCalc Clinical & Drug API
  slug: opicalc-clinical-drug-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opicalc-com/openapi/opicalc-com-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: OpiCalc Authentication
name_suffix: Authentication
oauth_flows: []
overview: OpiCalc secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: OpiCalc
provider_slug: opicalc-com
scheme_count: 2
schemes:
- description: 'API key passed as Authorization: Bearer opc_live_...'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/opicalc-com-openapi.yml
  type: http
- description: API key passed in the X-API-Key header.
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/opicalc-com-openapi.yml
  type: apiKey
slug: opicalc-com-authentication
source_filename: opicalc-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: derived\nsource: openapi/opicalc-com-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: 'API key passed as Authorization: Bearer opc_live_...'\n  sources:\n  - openapi/opicalc-com-openapi.yml\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: API key passed in the X-API-Key header.\n  sources:\n  - openapi/opicalc-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/opicalc-com/authentication/opicalc-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Healthcare
- Clinical Decision Support
- Drugs
- Drug Interactions
- Medical Calculators
- Clinical Guidelines
---
