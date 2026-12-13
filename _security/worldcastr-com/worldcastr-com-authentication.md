---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: worldcastr-com-auth-api-openapi.yml
  format: yaml
  label: Worldcastr Auth API
  slug: worldcastr-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldcastr-com/openapi/worldcastr-com-auth-api-openapi.yml
- filename: worldcastr-com-benchmarks-api-openapi.yml
  format: yaml
  label: Worldcastr Benchmarks API
  slug: worldcastr-com-benchmarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldcastr-com/openapi/worldcastr-com-benchmarks-api-openapi.yml
- filename: worldcastr-com-data-api-openapi.yml
  format: yaml
  label: Worldcastr Data API
  slug: worldcastr-com-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldcastr-com/openapi/worldcastr-com-data-api-openapi.yml
- filename: worldcastr-com-data-readiness-api-openapi.yml
  format: yaml
  label: Worldcastr Data Readiness API
  slug: worldcastr-com-data-readiness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldcastr-com/openapi/worldcastr-com-data-readiness-api-openapi.yml
- filename: worldcastr-com-forecasts-api-openapi.yml
  format: yaml
  label: Worldcastr Forecasts API
  slug: worldcastr-com-forecasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldcastr-com/openapi/worldcastr-com-forecasts-api-openapi.yml
- filename: worldcastr-com-internal-api-openapi.yml
  format: yaml
  label: Worldcastr Internal API
  slug: worldcastr-com-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldcastr-com/openapi/worldcastr-com-internal-api-openapi.yml
- filename: worldcastr-com-meta-api-openapi.yml
  format: yaml
  label: Worldcastr Meta API
  slug: worldcastr-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldcastr-com/openapi/worldcastr-com-meta-api-openapi.yml
- filename: worldcastr-com-permit-and-zoning-data-api-openapi.yml
  format: yaml
  label: Worldcastr Permit and zoning data API
  slug: worldcastr-com-permit-and-zoning-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldcastr-com/openapi/worldcastr-com-permit-and-zoning-data-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Worldcastr Authentication
name_suffix: Authentication
oauth_flows: []
overview: Worldcastr secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Worldcastr
provider_slug: worldcastr-com
scheme_count: 1
schemes:
- description: Include your Worldcastr API key. Omit (or use `hc_demo_public_readonly`) for the free demo tier (50 req/hr per IP). Get a free key and integration docs at https://worldcastr.com/docs
  in: header
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/openapi.json
  - openapi/worldcastr-com-openapi.json
  type: apiKey
slug: worldcastr-com-authentication
source_filename: worldcastr-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/openapi.json, openapi/worldcastr-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: Include your Worldcastr API key. Omit (or use `hc_demo_public_readonly`) for\n    the free demo tier (50 req/hr per IP). Get a free key and integration docs at https://worldcastr.com/docs\n  sources:\n  - openapi/openapi.json\n  - openapi/worldcastr-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/worldcastr-com/authentication/worldcastr-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Real Estate
- Spatial Data
- Forecasting
---
