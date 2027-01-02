---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rezora-io-agents-api-openapi.yml
  format: yaml
  label: Rezora IO Agents API
  slug: rezora-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezora-io/openapi/rezora-io-agents-api-openapi.yml
- filename: rezora-io-appointments-calls-api-openapi.yml
  format: yaml
  label: Rezora IO Appointments & Calls API
  slug: rezora-io-appointments-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezora-io/openapi/rezora-io-appointments-calls-api-openapi.yml
- filename: rezora-io-billing-credits-api-openapi.yml
  format: yaml
  label: Rezora IO Billing & Credits API
  slug: rezora-io-billing-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezora-io/openapi/rezora-io-billing-credits-api-openapi.yml
- filename: rezora-io-campaigns-api-openapi.yml
  format: yaml
  label: Rezora IO Campaigns API
  slug: rezora-io-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezora-io/openapi/rezora-io-campaigns-api-openapi.yml
- filename: rezora-io-contacts-api-openapi.yml
  format: yaml
  label: Rezora IO Contacts API
  slug: rezora-io-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezora-io/openapi/rezora-io-contacts-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Rezora IO Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rezora IO secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Rezora IO
provider_slug: rezora-io
scheme_count: 1
schemes:
- bearerFormat: JWT
  name: jwtAuth
  scheme: bearer
  sources:
  - openapi/rezora-io-openapi.yml
  type: http
slug: rezora-io-authentication
source_filename: rezora-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/rezora-io-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: jwtAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  sources:\n  - openapi/rezora-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/rezora-io/authentication/rezora-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- AI Voice Agents
- Real Estate
- Home Services
- Lead Qualification
- Appointment Scheduling
- Outbound Calling
- Y Combinator
---
