---
anonymous_access: false
api_key_in: []
api_specs:
- filename: aivideocheck-net-account-api-openapi.yml
  format: yaml
  label: AI Video Check Account API
  slug: aivideocheck-net-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aivideocheck-net/openapi/aivideocheck-net-account-api-openapi.yml
- filename: aivideocheck-net-checks-api-openapi.yml
  format: yaml
  label: AI Video Check Checks API
  slug: aivideocheck-net-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aivideocheck-net/openapi/aivideocheck-net-checks-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: AI Video Check Authentication
name_suffix: Authentication
oauth_flows: []
overview: AI Video Check declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: AI Video Check
provider_slug: aivideocheck-net
scheme_count: 1
schemes:
- bearerFormat: avc_live_...
  description: Bearer token passed in Authorization header.
  scheme: bearer
  type: http
slug: aivideocheck-net-authentication
source_filename: aivideocheck-net-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-01'\nmethod: searched\nsource: https://www.aivideocheck.net/en/developers\nschemes:\n  - type: http\n    scheme: bearer\n    bearerFormat: avc_live_...  # per published openapi.json securitySchemes.apiKey\n    description: Bearer token passed in Authorization header.\n"
source_yaml_url: https://artifacts.apis.io/aivideocheck-net/authentication/aivideocheck-net-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Video
- Detection
- Ukrainian
- Services
---
