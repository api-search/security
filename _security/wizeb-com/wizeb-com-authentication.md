---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: wizeb-com-index-api-openapi.yml
  format: yaml
  label: WizeB Index API
  slug: wizeb-com-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wizeb-com/openapi/wizeb-com-index-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: WizeB Authentication
name_suffix: Authentication
oauth_flows: []
overview: WizeB secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: WizeB
provider_slug: wizeb-com
scheme_count: 1
schemes:
- description: x402 v2 payment payload (base64). See https://x402.org
  in: header
  name: x402
  parameter: PAYMENT-SIGNATURE
  sources:
  - openapi/wizeb-com-openapi.json
  type: apiKey
slug: wizeb-com-authentication
source_filename: wizeb-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/wizeb-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: x402\n  type: apiKey\n  in: header\n  parameter: PAYMENT-SIGNATURE\n  description: x402 v2 payment payload (base64). See https://x402.org\n  sources:\n  - openapi/wizeb-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/wizeb-com/authentication/wizeb-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Artificial Intelligence
- Automation
- Business
- CRM
- Voice
---
