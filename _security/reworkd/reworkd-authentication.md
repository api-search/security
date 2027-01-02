---
anonymous_access: false
api_key_in: []
api_specs:
- filename: reworkd-public-api-openapi.yml
  format: yaml
  label: Reworkd Public API
  slug: reworkd-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reworkd/openapi/reworkd-public-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Reworkd Authentication
name_suffix: Authentication
oauth_flows: []
overview: Reworkd secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Reworkd
provider_slug: reworkd
scheme_count: 1
schemes:
- name: HTTPBearer
  scheme: bearer
  sources:
  - openapi/reworkd-openapi.yml
  type: http
slug: reworkd-authentication
source_filename: reworkd-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/reworkd-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: HTTPBearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/reworkd-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/reworkd/authentication/reworkd-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Web Scraping
- Data Extraction
- Artificial Intelligence
- AI Agents
- Y Combinator
- Defunct
---
