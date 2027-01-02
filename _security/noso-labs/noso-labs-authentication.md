---
anonymous_access: false
api_key_in: []
api_specs:
- filename: noso-labs-noso-api-api-openapi.yml
  format: yaml
  label: Noso Labs Noso API
  slug: noso-labs-noso-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noso-labs/openapi/noso-labs-noso-api-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Noso Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Noso Labs secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Noso Labs
provider_slug: noso-labs
scheme_count: 1
schemes:
- description: 'Your Noso API key, sent as `Authorization: Bearer noso_live_...`.'
  name: ApiKey
  scheme: bearer
  sources:
  - openapi/noso-labs-openapi.json
  type: http
slug: noso-labs-authentication
source_filename: noso-labs-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/noso-labs-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: ApiKey\n  type: http\n  scheme: bearer\n  description: 'Your Noso API key, sent as `Authorization: Bearer noso_live_...`.'\n  sources:\n  - openapi/noso-labs-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/noso-labs/authentication/noso-labs-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Home Services
- HVAC
- Plumbing
- Trade
- Customer Follow-up
- Service Automation
- CRM Integration
---
