---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: cleanfetch-dev-openapi.yml
  format: yaml
  label: CleanFetch API
  slug: cleanfetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cleanfetch-dev/openapi/cleanfetch-dev-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: CleanFetch Authentication
name_suffix: Authentication
oauth_flows: []
overview: CleanFetch secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: CleanFetch
provider_slug: cleanfetch-dev
scheme_count: 1
schemes:
- description: 'A key from https://cleanfetch.dev/settings/apikeys. Authorization: Bearer is also accepted.'
  in: header
  name: apiKey
  parameter: x-api-key
  sources:
  - openapi/cleanfetch-dev-openapi.yml
  type: apiKey
slug: cleanfetch-dev-authentication
source_filename: cleanfetch-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: derived\nsource: openapi/cleanfetch-dev-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: 'A key from https://cleanfetch.dev/settings/apikeys. Authorization: Bearer is\n    also accepted.'\n  sources:\n  - openapi/cleanfetch-dev-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/cleanfetch-dev/authentication/cleanfetch-dev-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Web Scraping
- Social Data
- Public Data
- MCP
- Data Extraction
---
