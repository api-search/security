---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: finderlaunch-com-launches-api-openapi.yml
  format: yaml
  label: Finder Launch Launches API
  slug: finderlaunch-com-launches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finderlaunch-com/openapi/finderlaunch-com-launches-api-openapi.yml
- filename: finderlaunch-com-products-api-openapi.yml
  format: yaml
  label: Finder Launch Products API
  slug: finderlaunch-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finderlaunch-com/openapi/finderlaunch-com-products-api-openapi.yml
- filename: finderlaunch-com-reference-api-openapi.yml
  format: yaml
  label: Finder Launch Reference API
  slug: finderlaunch-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finderlaunch-com/openapi/finderlaunch-com-reference-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Finder Launch Authentication
name_suffix: Authentication
oauth_flows: []
overview: Finder Launch secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Finder Launch
provider_slug: finderlaunch-com
scheme_count: 2
schemes:
- description: Your API key as the bearer token.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/finderlaunch-com-openapi.json
  type: http
- in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/finderlaunch-com-openapi.json
  type: apiKey
slug: finderlaunch-com-authentication
source_filename: finderlaunch-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/finderlaunch-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: Your API key as the bearer token.\n  sources:\n  - openapi/finderlaunch-com-openapi.json\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/finderlaunch-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/finderlaunch-com/authentication/finderlaunch-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Platform
- Startups
- Product Launch
- Community
---
