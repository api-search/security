---
anonymous_access: false
api_key_in:
- header
- query
api_specs:
- filename: realdatahq-com-openapi.yml
  format: yaml
  label: Real Data Tech Stack API
  slug: tech-stack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realdatahq-com/openapi/realdatahq-com-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: Real Data Tech Stack API Authentication
name_suffix: Authentication
oauth_flows: []
overview: Real Data Tech Stack API secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Real Data Tech Stack API
provider_slug: realdatahq-com
scheme_count: 3
schemes:
- in: header
  name: apiKey
  parameter: x-api-key
  sources:
  - openapi/realdatahq-com-openapi.yml
  type: apiKey
- name: bearer
  scheme: bearer
  sources:
  - openapi/realdatahq-com-openapi.yml
  type: http
- in: query
  name: builtwithKey
  parameter: KEY
  sources:
  - openapi/realdatahq-com-openapi.yml
  type: apiKey
slug: realdatahq-com-authentication
source_filename: realdatahq-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: derived\nsource: openapi/realdatahq-com-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\n  - query\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  sources:\n  - openapi/realdatahq-com-openapi.yml\n- name: bearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/realdatahq-com-openapi.yml\n- name: builtwithKey\n  type: apiKey\n  in: query\n  parameter: KEY\n  sources:\n  - openapi/realdatahq-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/realdatahq-com/authentication/realdatahq-com-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Company
- Techstack
- Technographics
- Web Data
- Domains
- DNS
- MCP
---
