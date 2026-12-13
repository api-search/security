---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: stormglass-astronomy-api-openapi.yml
  format: yaml
  label: Stormglass Astronomy API
  slug: stormglass-astronomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stormglass/openapi/stormglass-astronomy-api-openapi.yml
- filename: stormglass-bio-api-openapi.yml
  format: yaml
  label: Stormglass Bio API
  slug: stormglass-bio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stormglass/openapi/stormglass-bio-api-openapi.yml
- filename: stormglass-elevation-api-openapi.yml
  format: yaml
  label: Stormglass Elevation API
  slug: stormglass-elevation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stormglass/openapi/stormglass-elevation-api-openapi.yml
- filename: stormglass-marine-api-openapi.yml
  format: yaml
  label: Stormglass Marine API
  slug: stormglass-marine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stormglass/openapi/stormglass-marine-api-openapi.yml
- filename: stormglass-solar-api-openapi.yml
  format: yaml
  label: Stormglass Solar API
  slug: stormglass-solar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stormglass/openapi/stormglass-solar-api-openapi.yml
- filename: stormglass-tides-api-openapi.yml
  format: yaml
  label: Stormglass Tides API
  slug: stormglass-tides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stormglass/openapi/stormglass-tides-api-openapi.yml
- filename: stormglass-weather-api-openapi.yml
  format: yaml
  label: Stormglass Weather API
  slug: stormglass-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stormglass/openapi/stormglass-weather-api-openapi.yml
- filename: stormglass-elevation-bathymetry-api-openapi.yml
  format: yaml
  label: Stormglass Elevation & Bathymetry API
  slug: stormglass-elevation-bathymetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stormglass/openapi/stormglass-elevation-bathymetry-api-openapi.yml
- filename: stormglass-historical-weather-api-openapi.yml
  format: yaml
  label: Stormglass Historical Weather API
  slug: stormglass-historical-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stormglass/openapi/stormglass-historical-weather-api-openapi.yml
- filename: stormglass-tide-api-openapi.yml
  format: yaml
  label: Stormglass Tide API
  slug: stormglass-tide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stormglass/openapi/stormglass-tide-api-openapi.yml
- filename: stormglass-weather-forecast-api-openapi.yml
  format: yaml
  label: Stormglass Weather Forecast API
  slug: stormglass-weather-forecast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stormglass/openapi/stormglass-weather-forecast-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Stormglass Authentication
name_suffix: Authentication
oauth_flows: []
overview: Stormglass secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Stormglass
provider_slug: stormglass
scheme_count: 1
schemes:
- description: API key obtained from your Stormglass account dashboard
  in: header
  name: apiKeyAuth
  parameter: Authorization
  sources:
  - openapi/stormglass-openapi.yml
  type: apiKey
slug: stormglass-authentication
source_filename: stormglass-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/stormglass-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: apiKeyAuth\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: API key obtained from your Stormglass account dashboard\n  sources:\n  - openapi/stormglass-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/stormglass/authentication/stormglass-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Astronomy
- Bio
- Climate
- Elevation
- Forecasting
- Marine
- Ocean
- Solar
- Tides
- Weather
- Wind
---
