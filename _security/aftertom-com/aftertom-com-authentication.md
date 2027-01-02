---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: aftertom-com-openapi.yml
  format: yaml
  label: AfterTom Coordinate Converter API
  slug: aftertom-coordinate-converter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aftertom-com/openapi/aftertom-com-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: AfterTom Coordinate Converter Authentication
name_suffix: Authentication
oauth_flows: []
overview: AfterTom Coordinate Converter secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: AfterTom Coordinate Converter
provider_slug: aftertom-com
scheme_count: 1
schemes:
- in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/aftertom-com-openapi.yml
  type: apiKey
slug: aftertom-com-authentication
source_filename: aftertom-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: derived\nsource: openapi/aftertom-com-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/aftertom-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/aftertom-com/authentication/aftertom-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Geospatial
- Coordinate Conversion
- GIS
- Mapping
- Geodesy
---
