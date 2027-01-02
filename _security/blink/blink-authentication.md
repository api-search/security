---
anonymous_access: false
api_key_in:
- query
api_specs:
- filename: blink-locations-api-openapi.yml
  format: yaml
  label: Blink Charging Locations API
  slug: blink-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blink/openapi/blink-locations-api-openapi.yml
- filename: blink-search-api-openapi.yml
  format: yaml
  label: Blink Charging Search API
  slug: blink-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blink/openapi/blink-search-api-openapi.yml
- filename: blink-status-api-openapi.yml
  format: yaml
  label: Blink Charging Status API
  slug: blink-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blink/openapi/blink-status-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Blink Charging Authentication
name_suffix: Authentication
oauth_flows: []
overview: Blink Charging secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Blink Charging
provider_slug: blink
scheme_count: 1
schemes:
- description: Historical. The BlinkMap API took an api_key issued by Blink after sign-up to its third-party integrator program. As checked on 2026-12-24 the service answers HTTP 503 and directs integrators to Blink support for OCPI access, so there is no self-serve key to obtain. Exact transport (query parameter vs. header) was never independently verified.
  in: query
  name: apiKeyAuth
  parameter: api_key
  sources:
  - openapi/_original/blink-charging-locations-status-openapi.yml
  status: historical
  type: apiKey
slug: blink-authentication
source_filename: blink-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://api.blinknetwork.com/map/v1/locations\n- https://blinkcharging.com/en-gb/getintouch/blink-open-data-request\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - query\n  status: historical\n  self_serve: false\n  access: 'By arrangement: contact Blink support for OCPI access, or submit the Blink Charging UK open data request form.'\nschemes:\n- name: apiKeyAuth\n  type: apiKey\n  in: query\n  parameter: api_key\n  status: historical\n  description: Historical. The BlinkMap API took an api_key issued by Blink after sign-up to its third-party integrator program. As checked on 2026-12-24 the service answers HTTP 503 and directs integrators to Blink support for OCPI access, so there is no self-serve key to obtain. Exact transport (query parameter vs. header) was never independently verified.\n  sources:\n  - openapi/_original/blink-charging-locations-status-openapi.yml\nevidence:\n- url: https://api.blinknetwork.com/map/v1/locations\n\
  \  status: 503\n  message: This service is currently unavailable. Please contact support if you need access to OCPI.\n- url: https://blinkcharging.com/en-gb/getintouch/blink-open-data-request\n  status: 200\n"
source_yaml_url: https://artifacts.apis.io/blink/authentication/blink-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- EV Charging
- Electric Vehicles
- Charging Stations
- OCPI
- OCPP
- Fleet Management
- Roaming
- DC Fast Charging
---
