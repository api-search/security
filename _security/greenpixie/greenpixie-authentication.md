---
anonymous_access: false
api_key_in: []
api_specs:
- filename: greenpixie-rate-cards-api-openapi.yml
  format: yaml
  label: Greenpixie Rate cards API
  slug: greenpixie-rate-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greenpixie/openapi/greenpixie-rate-cards-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Greenpixie Authentication
name_suffix: Authentication
oauth_flows: []
overview: Greenpixie declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Greenpixie
provider_slug: greenpixie
scheme_count: 1
schemes:
- description: 'Send your Greenpixie-issued API key as a bearer token (Authorization: Bearer YOUR_KEY). To provision or rotate a key, contact your Greenpixie account manager or support@greenpixie.com.'
  scheme: bearer
  scopes:
  - ratecard:read
  type: http
slug: greenpixie-authentication
source_filename: greenpixie-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: 'generated: ''2026-11-24''

  method: searched

  source: https://api.greenpixie.com/v1/openapi.json (info.description, "Authentication" section)

  docs: https://greenpixie.com/docs/reference/api

  note: The published OpenAPI declares no securitySchemes; the scheme below is stated in its description prose.

  schemes:

  - {type: http, scheme: bearer, description: "Send your Greenpixie-issued API key as a bearer token (Authorization: Bearer YOUR_KEY). To provision or rotate a key, contact your Greenpixie account manager or support@greenpixie.com.", scopes: [''ratecard:read'']}

  '
source_yaml_url: https://artifacts.apis.io/greenpixie/authentication/greenpixie-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Sustainability
- Green Ops
- FinOps
- Carbon Emissions
- Cloud Computing
- Artificial Intelligence
---
