---
anonymous_access: false
api_key_in: []
api_specs:
- filename: staticbox-co-billing-api-openapi.yml
  format: yaml
  label: StaticBox Billing API
  slug: staticbox-co-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staticbox-co/openapi/staticbox-co-billing-api-openapi.yml
- filename: staticbox-co-browser-api-openapi.yml
  format: yaml
  label: StaticBox Browser API
  slug: staticbox-co-browser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staticbox-co/openapi/staticbox-co-browser-api-openapi.yml
- filename: staticbox-co-start-api-openapi.yml
  format: yaml
  label: StaticBox Start API
  slug: staticbox-co-start-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staticbox-co/openapi/staticbox-co-start-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: StaticBox Authentication
name_suffix: Authentication
oauth_flows: []
overview: StaticBox secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: StaticBox
provider_slug: staticbox-co
scheme_count: 1
schemes:
- description: A StaticBox key (sb_...) from POST /api/start or GET /api/billing/topup
  name: bearer
  scheme: bearer
  sources:
  - openapi/staticbox-co-openapi.json
  type: http
slug: staticbox-co-authentication
source_filename: staticbox-co-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: derived\nsource: openapi/staticbox-co-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: A StaticBox key (sb_...) from POST /api/start or GET /api/billing/topup\n  sources:\n  - openapi/staticbox-co-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/staticbox-co/authentication/staticbox-co-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Browser
- Automation
- AI Agents
- Cloud
---
