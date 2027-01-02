---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vinluma-com-openapi-generated.yml
  format: yaml
  label: VinLuma Vehicle Reports API
  slug: vinluma-vehicle-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vinluma-com/openapi/_ae-authored/vinluma-com-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: VinLuma Authentication
name_suffix: Authentication
oauth_flows: []
overview: VinLuma declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: VinLuma
provider_slug: vinluma-com
scheme_count: 1
schemes:
- format: 'Authorization: Bearer YOUR_API_KEY'
  header: Authorization
  name: bearerAuth
  obtain: '"Get API key" on the developer page (account sign-in)'
  scheme: bearer
  type: http
slug: vinluma-com-authentication
source_filename: vinluma-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: VinLuma authentication\ngenerated: '2026-12-17'\nmethod: searched\nsource: https://vinluma.com/en/developers\ndocs: https://vinluma.com/en/developers\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  header: Authorization\n  format: 'Authorization: Bearer YOUR_API_KEY'\n  obtain: '\"Get API key\" on the developer page (account sign-in)'\nnotes: 'Documented failures: 401 INVALID_API_KEY, 403 IP_NOT_ALLOWED (IP allow-listing), 403 API_ACCESS_DISABLED.'\n"
source_yaml_url: https://artifacts.apis.io/vinluma-com/authentication/vinluma-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Vehicle History
- VIN Decoding
- Automotive
- Vehicle Valuation
- Electric Vehicles
- China
---
