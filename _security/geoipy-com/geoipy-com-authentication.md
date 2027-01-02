---
anonymous_access: false
api_key_in:
- header
- query
api_specs:
- filename: geoipy-com-ipsinfo-api-openapi.yml
  format: yaml
  label: GeoIPy API IPs Info API
  slug: geoipy-com-ipsinfo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoipy-com/openapi/geoipy-com-ipsinfo-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: GeoIPy API Authentication
name_suffix: Authentication
oauth_flows: []
overview: GeoIPy API secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: GeoIPy API
provider_slug: geoipy-com
scheme_count: 2
schemes:
- in: header
  name: ApiKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/geoipy-com-openapi.json
  type: apiKey
- description: Compatibility only. Avoid credentials in URLs and access logs.
  in: query
  name: LegacyQueryKey
  parameter: key
  sources:
  - openapi/geoipy-com-openapi.json
  type: apiKey
slug: geoipy-com-authentication
source_filename: geoipy-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: derived\nsource: openapi/geoipy-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\n  - query\nschemes:\n- name: ApiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/geoipy-com-openapi.json\n- name: LegacyQueryKey\n  type: apiKey\n  in: query\n  parameter: key\n  description: Compatibility only. Avoid credentials in URLs and access logs.\n  sources:\n  - openapi/geoipy-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/geoipy-com/authentication/geoipy-com-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Geolocation
- IP
- Developer Tools
- Free Tier
---
