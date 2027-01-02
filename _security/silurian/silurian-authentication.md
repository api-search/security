---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: silurian-cyclones-api-openapi.yml
  format: yaml
  label: Silurian AI Cyclones API
  slug: silurian-cyclones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/silurian/openapi/silurian-cyclones-api-openapi.yml
- filename: silurian-forecast-api-openapi.yml
  format: yaml
  label: Silurian AI Forecast API
  slug: silurian-forecast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/silurian/openapi/silurian-forecast-api-openapi.yml
- filename: silurian-health-api-openapi.yml
  format: yaml
  label: Silurian AI Health API
  slug: silurian-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/silurian/openapi/silurian-health-api-openapi.yml
- filename: silurian-past-api-openapi.yml
  format: yaml
  label: Silurian AI Past API
  slug: silurian-past-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/silurian/openapi/silurian-past-api-openapi.yml
- filename: silurian-portfolios-api-openapi.yml
  format: yaml
  label: Silurian AI Portfolios API
  slug: silurian-portfolios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/silurian/openapi/silurian-portfolios-api-openapi.yml
- filename: silurian-silurian-api-api-openapi.yml
  format: yaml
  label: Silurian AI Silurian API² API
  slug: silurian-silurian-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/silurian/openapi/silurian-silurian-api-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Silurian AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Silurian AI secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Silurian AI
provider_slug: silurian
scheme_count: 2
schemes:
- in: header
  name: APIKeyHeader
  parameter: X-API-KEY
  sources:
  - openapi/silurian-openapi.yml
  type: apiKey
- name: CustomHTTPBearerOptional
  scheme: bearer
  sources:
  - openapi/silurian-openapi.yml
  type: http
slug: silurian-authentication
source_filename: silurian-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: openapi/silurian-openapi.yml ; https://silurian.docs.buildwithfern.com/get-started/welcome\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: APIKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-KEY\n  sources:\n  - openapi/silurian-openapi.yml\n- name: CustomHTTPBearerOptional\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/silurian-openapi.yml\ndocs: https://silurian.docs.buildwithfern.com/get-started/welcome\nonboarding:\n- Create an account at auth.silurian.ai\n- Generate an API key at earth.weather.silurian.ai\n- Call the API with the X-API-KEY header or the Python/TypeScript SDKs (EarthClient({ apiKey }))\n"
source_yaml_url: https://artifacts.apis.io/silurian/authentication/silurian-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Weather
- Forecasting
- Artificial Intelligence
- Foundation Models
- Climate
- Energy
- Tropical Cyclones
---
