---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pando1ade-authentication-api-openapi.yml
  format: yaml
  label: Pando Authentication API
  slug: pando1ade-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pando1ade/openapi/pando1ade-authentication-api-openapi.yml
- filename: pando1ade-inbound-apis-api-openapi.yml
  format: yaml
  label: Pando Inbound APIs API
  slug: pando1ade-inbound-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pando1ade/openapi/pando1ade-inbound-apis-api-openapi.yml
- filename: pando1ade-outbound-apis-api-openapi.yml
  format: yaml
  label: Pando Outbound APIs API
  slug: pando1ade-outbound-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pando1ade/openapi/pando1ade-outbound-apis-api-openapi.yml
auth_types:
- authorization
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Pando Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pando secures its APIs with authorization across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Pando
provider_slug: pando1ade
scheme_count: 1
schemes:
- name: bearer_token
  sources:
  - openapi/pando1ade-openapi.yml
  type: authorization
slug: pando1ade-authentication
source_filename: pando1ade-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: derived\nsource: openapi/pando1ade-openapi.yml\nsummary:\n  types:\n  - authorization\nschemes:\n- name: bearer_token\n  type: authorization\n  sources:\n  - openapi/pando1ade-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/pando1ade/authentication/pando1ade-authentication.yml
summary_line: authorization · 1 scheme
tags:
- Transportation
- Artificial Intelligence
- Logistics
- Enterprise
- TMS
---
