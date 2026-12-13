---
anonymous_access: false
api_key_in: []
api_specs:
- filename: axal-account-api-openapi.yml
  format: yaml
  label: Axal Account API
  slug: axal-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axal/openapi/axal-account-api-openapi.yml
- filename: axal-boards-api-openapi.yml
  format: yaml
  label: Axal Boards API
  slug: axal-boards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axal/openapi/axal-boards-api-openapi.yml
- filename: axal-orders-api-openapi.yml
  format: yaml
  label: Axal Orders API
  slug: axal-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axal/openapi/axal-orders-api-openapi.yml
- filename: axal-quotes-api-openapi.yml
  format: yaml
  label: Axal Quotes API
  slug: axal-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axal/openapi/axal-quotes-api-openapi.yml
- filename: axal-substitutions-api-openapi.yml
  format: yaml
  label: Axal Substitutions API
  slug: axal-substitutions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axal/openapi/axal-substitutions-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Axal Authentication
name_suffix: Authentication
oauth_flows: []
overview: Axal secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Axal
provider_slug: axal
scheme_count: 1
schemes:
- bearerFormat: axal_…
  description: 'Your API key, from the portal at /login: `Authorization: Bearer axal_…`'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/axal-openapi.json
  type: http
slug: axal-authentication
source_filename: axal-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: derived\nsource: openapi/axal-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: axal_…\n  description: 'Your API key, from the portal at /login: `Authorization: Bearer axal_…`'\n  sources:\n  - openapi/axal-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/axal/authentication/axal-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- PCB
- Assembly
- Manufacturing
- Rapid-Prototype
---
