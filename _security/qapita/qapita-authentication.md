---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: qapita-admin-api-openapi.yml
  format: yaml
  label: Qapita Admin API
  slug: qapita-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qapita/openapi/qapita-admin-api-openapi.yml
- filename: qapita-public-api-openapi.yml
  format: yaml
  label: Qapita Public API
  slug: qapita-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qapita/openapi/qapita-public-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Qapita Authentication
name_suffix: Authentication
oauth_flows: []
overview: Qapita secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Qapita
provider_slug: qapita
scheme_count: 1
schemes:
- in: header
  name: cloudflareAccess
  parameter: Cf-Access-Jwt-Assertion
  sources:
  - openapi/status-qapita-openapi.yml
  type: apiKey
slug: qapita-authentication
source_filename: qapita-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: derived\nsource: openapi/status-qapita-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: cloudflareAccess\n  type: apiKey\n  in: header\n  parameter: Cf-Access-Jwt-Assertion\n  sources:\n  - openapi/status-qapita-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/qapita/authentication/qapita-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Equity Management
- Cap Table
- Startup Tools
- Financial Software
---
