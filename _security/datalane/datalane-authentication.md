---
anonymous_access: false
api_key_in: []
api_specs:
- filename: datalane-campaigns-api-openapi.yml
  format: yaml
  label: DataLane Campaigns API
  slug: datalane-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datalane/openapi/datalane-campaigns-api-openapi.yml
- filename: datalane-organization-api-openapi.yml
  format: yaml
  label: DataLane Organization API
  slug: datalane-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datalane/openapi/datalane-organization-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: DataLane Authentication
name_suffix: Authentication
oauth_flows: []
overview: DataLane declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: DataLane
provider_slug: datalane
scheme_count: 1
schemes:
- description: Bearer token API key, format "Bearer {API_KEY}"
  in: header
  name: Authorization
  type: apiKey
slug: datalane-authentication
source_filename: datalane-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: searched\nsource: https://docs.datalane.com/guides/authentication.md\nschemes:\n  - type: apiKey\n    name: Authorization\n    in: header\n    description: Bearer token API key, format \"Bearer {API_KEY}\""
source_yaml_url: https://artifacts.apis.io/datalane/authentication/datalane-authentication.yml
summary_line: 1 scheme
tags:
- Data
- Marketing
- Small Business
- Analytics
- Data-Graph
---
