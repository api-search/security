---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: logostream-dev-3d-airport-map-beta-api-openapi.yml
  format: yaml
  label: Logostream 3D Airport Map (Beta) API
  slug: logostream-dev-3d-airport-map-beta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logostream-dev/openapi/logostream-dev-3d-airport-map-beta-api-openapi.yml
- filename: logostream-dev-airlines-api-openapi.yml
  format: yaml
  label: Logostream Airlines API
  slug: logostream-dev-airlines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logostream-dev/openapi/logostream-dev-airlines-api-openapi.yml
- filename: logostream-dev-airport-diagrams-api-openapi.yml
  format: yaml
  label: Logostream Airport Diagrams API
  slug: logostream-dev-airport-diagrams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logostream-dev/openapi/logostream-dev-airport-diagrams-api-openapi.yml
- filename: logostream-dev-aviation-data-api-api-openapi.yml
  format: yaml
  label: Logostream Aviation Data API
  slug: logostream-dev-aviation-data-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logostream-dev/openapi/logostream-dev-aviation-data-api-api-openapi.yml
- filename: logostream-dev-livery-api-api-openapi.yml
  format: yaml
  label: Logostream Livery API
  slug: logostream-dev-livery-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logostream-dev/openapi/logostream-dev-livery-api-api-openapi.yml
- filename: logostream-dev-logo-api-api-openapi.yml
  format: yaml
  label: Logostream Logo API
  slug: logostream-dev-logo-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logostream-dev/openapi/logostream-dev-logo-api-api-openapi.yml
- filename: logostream-dev-map-api-api-openapi.yml
  format: yaml
  label: Logostream Map API
  slug: logostream-dev-map-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logostream-dev/openapi/logostream-dev-map-api-api-openapi.yml
- filename: logostream-dev-mcp-server-api-openapi.yml
  format: yaml
  label: Logostream MCP Server API
  slug: logostream-dev-mcp-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logostream-dev/openapi/logostream-dev-mcp-server-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Logostream Authentication
name_suffix: Authentication
oauth_flows: []
overview: Logostream secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Logostream
provider_slug: logostream-dev
scheme_count: 1
schemes:
- in: header
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/logostream-dev-openapi.yaml
  type: apiKey
slug: logostream-dev-authentication
source_filename: logostream-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: derived\nsource: openapi/logostream-dev-openapi.yaml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  sources:\n  - openapi/logostream-dev-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/logostream-dev/authentication/logostream-dev-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Fintech
- Logo
- Travel
---
