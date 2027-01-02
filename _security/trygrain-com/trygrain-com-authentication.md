---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: trygrain-com-resources-api-openapi.yml
  format: yaml
  label: Grain Resources API
  slug: trygrain-com-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trygrain-com/openapi/trygrain-com-resources-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Grain Authentication
name_suffix: Authentication
oauth_flows: []
overview: Grain secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Grain
provider_slug: trygrain-com
scheme_count: 1
schemes:
- description: Server-side generated API keys; add an `api_key` header with either your sandbox or production token. Protected routes are /score and /models.
  environments:
  - sandbox
  - production
  in: header
  key_issuance: Keys are provided by Velex in a per-organization document; rotation or reset is by contacting help@velex.com.
  name: api_key
  parameter: api_key
  sources:
  - openapi/trygrain-com-velex-openapi.yml
  - https://developer.velexscore.com/reference/authentication
  type: apiKey
slug: trygrain-com-authentication
source_filename: trygrain-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://developer.velexscore.com/reference/authentication\ndocs: https://developer.velexscore.com/reference/authentication\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: api_key\n  type: apiKey\n  in: header\n  parameter: api_key\n  description: Server-side generated API keys; add an `api_key` header with either your sandbox or production token. Protected routes are /score and /models.\n  environments:\n  - sandbox\n  - production\n  key_issuance: Keys are provided by Velex in a per-organization document; rotation or reset is by contacting help@velex.com.\n  sources:\n  - openapi/trygrain-com-velex-openapi.yml\n  - https://developer.velexscore.com/reference/authentication\n"
source_yaml_url: https://artifacts.apis.io/trygrain-com/authentication/trygrain-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Fintech
- Credit Scoring
- Cash Flow Underwriting
- Lending
- Loan Management
- Consumer Credit
---
