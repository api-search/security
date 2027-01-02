---
anonymous_access: false
api_key_in: []
api_specs:
- filename: solcast-forecast-api-openapi.yml
  format: yaml
  label: Solcast Forecast API
  slug: solcast-forecast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solcast/openapi/solcast-forecast-api-openapi.yml
- filename: solcast-geographic-api-openapi.yml
  format: yaml
  label: Solcast Geographic API
  slug: solcast-geographic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solcast/openapi/solcast-geographic-api-openapi.yml
- filename: solcast-grid-aggregations-api-openapi.yml
  format: yaml
  label: Solcast Grid Aggregations API
  slug: solcast-grid-aggregations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solcast/openapi/solcast-grid-aggregations-api-openapi.yml
- filename: solcast-historic-api-openapi.yml
  format: yaml
  label: Solcast Historic API
  slug: solcast-historic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solcast/openapi/solcast-historic-api-openapi.yml
- filename: solcast-live-api-openapi.yml
  format: yaml
  label: Solcast Live API
  slug: solcast-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solcast/openapi/solcast-live-api-openapi.yml
- filename: solcast-resources-api-openapi.yml
  format: yaml
  label: Solcast Resources API
  slug: solcast-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solcast/openapi/solcast-resources-api-openapi.yml
- filename: solcast-schedule-api-openapi.yml
  format: yaml
  label: Solcast Schedule API
  slug: solcast-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solcast/openapi/solcast-schedule-api-openapi.yml
- filename: solcast-soiling-losses-api-openapi.yml
  format: yaml
  label: Solcast Soiling Losses API
  slug: solcast-soiling-losses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solcast/openapi/solcast-soiling-losses-api-openapi.yml
- filename: solcast-tmy-api-openapi.yml
  format: yaml
  label: Solcast TMY API
  slug: solcast-tmy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solcast/openapi/solcast-tmy-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Solcast Authentication
name_suffix: Authentication
oauth_flows: []
overview: Solcast secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Solcast
provider_slug: solcast
scheme_count: 1
schemes:
- description: 'Authenticate using your Solcast API key as a Bearer token in the Authorization header: `Authorization: Bearer {api_key}`. Obtain an API key at https://toolkit.solcast.com.au/register.'
  name: apiKeyAuth
  scheme: bearer
  sources:
  - openapi/solcast-openapi.yml
  type: http
slug: solcast-authentication
source_filename: solcast-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/solcast-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKeyAuth\n  type: http\n  scheme: bearer\n  description: 'Authenticate using your Solcast API key as a Bearer token in the Authorization\n    header: `Authorization: Bearer {api_key}`. Obtain an API key at https://toolkit.solcast.com.au/register.'\n  sources:\n  - openapi/solcast-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/solcast/authentication/solcast-authentication.yml
summary_line: http · 1 scheme
tags:
- Solar
- Energy
- Forecasting
- Irradiance
- Weather
- Renewable Energy
- PV Power
---
