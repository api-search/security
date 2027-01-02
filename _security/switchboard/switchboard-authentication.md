---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: switchboard-drivers-api-openapi.yml
  format: yaml
  label: Switchboard Drivers API
  slug: switchboard-drivers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switchboard/openapi/switchboard-drivers-api-openapi.yml
- filename: switchboard-eld-events-api-openapi.yml
  format: yaml
  label: Switchboard ELD Events API
  slug: switchboard-eld-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switchboard/openapi/switchboard-eld-events-api-openapi.yml
- filename: switchboard-hos-summary-api-openapi.yml
  format: yaml
  label: Switchboard HOS Summary API
  slug: switchboard-hos-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switchboard/openapi/switchboard-hos-summary-api-openapi.yml
- filename: switchboard-locations-api-openapi.yml
  format: yaml
  label: Switchboard Locations API
  slug: switchboard-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switchboard/openapi/switchboard-locations-api-openapi.yml
- filename: switchboard-trailers-api-openapi.yml
  format: yaml
  label: Switchboard Trailers API
  slug: switchboard-trailers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switchboard/openapi/switchboard-trailers-api-openapi.yml
- filename: switchboard-trip-inspection-api-openapi.yml
  format: yaml
  label: Switchboard Trip Inspection API
  slug: switchboard-trip-inspection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switchboard/openapi/switchboard-trip-inspection-api-openapi.yml
- filename: switchboard-vehicles-api-openapi.yml
  format: yaml
  label: Switchboard Vehicles API
  slug: switchboard-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switchboard/openapi/switchboard-vehicles-api-openapi.yml
- filename: switchboard-vision-api-openapi.yml
  format: yaml
  label: Switchboard Vision API
  slug: switchboard-vision-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switchboard/openapi/switchboard-vision-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Switchboard Authentication
name_suffix: Authentication
oauth_flows: []
overview: Switchboard secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Switchboard
provider_slug: switchboard
scheme_count: 2
schemes:
- in: header
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/switchboard-api-v1-openapi.yml
  - openapi/switchboard-api-v2-openapi.yml
  type: apiKey
- in: header
  name: ApiIdAuth
  parameter: x-api-id
  sources:
  - openapi/switchboard-api-v1-openapi.yml
  - openapi/switchboard-api-v2-openapi.yml
  type: apiKey
slug: switchboard-authentication
source_filename: switchboard-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/switchboard-api-v1-openapi.yml, openapi/switchboard-api-v2-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  sources:\n  - openapi/switchboard-api-v1-openapi.yml\n  - openapi/switchboard-api-v2-openapi.yml\n- name: ApiIdAuth\n  type: apiKey\n  in: header\n  parameter: x-api-id\n  sources:\n  - openapi/switchboard-api-v1-openapi.yml\n  - openapi/switchboard-api-v2-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/switchboard/authentication/switchboard-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Company
- Fleet Management
- Telematics
- ELD
- Transportation
- Trucking
- GPS Tracking
- Logistics
---
