---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: pixelgust-com-public-api-v1-api-openapi.yml
  format: yaml
  label: PixelGust Public API v1 API
  slug: pixelgust-com-public-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixelgust-com/openapi/pixelgust-com-public-api-v1-api-openapi.yml
- filename: pixelgust-com-soil-api-openapi.yml
  format: yaml
  label: PixelGust Soil API
  slug: pixelgust-com-soil-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixelgust-com/openapi/pixelgust-com-soil-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: PixelGust Authentication
name_suffix: Authentication
oauth_flows: []
overview: PixelGust secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: PixelGust
provider_slug: pixelgust-com
scheme_count: 1
schemes:
- in: header
  name: ApiKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/pixelgust-com-openapi.json
  type: apiKey
slug: pixelgust-com-authentication
source_filename: pixelgust-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/pixelgust-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/pixelgust-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/pixelgust-com/authentication/pixelgust-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Weather
- Climate
- Environmental Data
- MCP
---
