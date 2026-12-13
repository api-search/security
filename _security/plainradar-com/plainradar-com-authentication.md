---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: plainradar-com-news-api-openapi.yml
  format: yaml
  label: Plainradar News API
  slug: plainradar-com-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plainradar-com/openapi/plainradar-com-news-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Plainradar Authentication
name_suffix: Authentication
oauth_flows: []
overview: Plainradar secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Plainradar
provider_slug: plainradar-com
scheme_count: 1
schemes:
- description: Your key from https://rapidapi.com/plainradar/api/plainradar
  in: header
  name: RapidAPIKey
  parameter: X-RapidAPI-Key
  sources:
  - openapi/plainradar-com-openapi.json
  type: apiKey
slug: plainradar-com-authentication
source_filename: plainradar-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/plainradar-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: RapidAPIKey\n  type: apiKey\n  in: header\n  parameter: X-RapidAPI-Key\n  description: Your key from https://rapidapi.com/plainradar/api/plainradar\n  sources:\n  - openapi/plainradar-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/plainradar-com/authentication/plainradar-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Topic tracking
---
