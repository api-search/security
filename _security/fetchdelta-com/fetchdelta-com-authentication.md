---
anonymous_access: false
api_key_in: []
api_specs:
- filename: fetchdelta-com-data-qa-api-openapi.yml
  format: yaml
  label: FetchDelta Data Qa API
  slug: fetchdelta-com-data-qa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchdelta-com/openapi/fetchdelta-com-data-qa-api-openapi.yml
- filename: fetchdelta-com-gpu-api-openapi.yml
  format: yaml
  label: FetchDelta Gpu API
  slug: fetchdelta-com-gpu-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchdelta-com/openapi/fetchdelta-com-gpu-api-openapi.yml
- filename: fetchdelta-com-meta-api-openapi.yml
  format: yaml
  label: FetchDelta Meta API
  slug: fetchdelta-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchdelta-com/openapi/fetchdelta-com-meta-api-openapi.yml
- filename: fetchdelta-com-monitoring-api-openapi.yml
  format: yaml
  label: FetchDelta Monitoring API
  slug: fetchdelta-com-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchdelta-com/openapi/fetchdelta-com-monitoring-api-openapi.yml
- filename: fetchdelta-com-preview-api-openapi.yml
  format: yaml
  label: FetchDelta Preview API
  slug: fetchdelta-com-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchdelta-com/openapi/fetchdelta-com-preview-api-openapi.yml
- filename: fetchdelta-com-pricing-api-openapi.yml
  format: yaml
  label: FetchDelta Pricing API
  slug: fetchdelta-com-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchdelta-com/openapi/fetchdelta-com-pricing-api-openapi.yml
- filename: fetchdelta-com-url-fetch-api-openapi.yml
  format: yaml
  label: FetchDelta URL Fetch API
  slug: fetchdelta-com-url-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchdelta-com/openapi/fetchdelta-com-url-fetch-api-openapi.yml
- filename: fetchdelta-com-weather-api-openapi.yml
  format: yaml
  label: FetchDelta Weather API
  slug: fetchdelta-com-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchdelta-com/openapi/fetchdelta-com-weather-api-openapi.yml
- filename: fetchdelta-com-web-api-openapi.yml
  format: yaml
  label: FetchDelta Web API
  slug: fetchdelta-com-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchdelta-com/openapi/fetchdelta-com-web-api-openapi.yml
- filename: fetchdelta-com-x402-api-openapi.yml
  format: yaml
  label: FetchDelta X402 API
  slug: fetchdelta-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchdelta-com/openapi/fetchdelta-com-x402-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: FetchDelta Authentication
name_suffix: Authentication
oauth_flows: []
overview: FetchDelta secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: FetchDelta
provider_slug: fetchdelta-com
scheme_count: 1
schemes:
- bearerFormat: 64 hexadecimal characters
  description: Private token from the activation response for this watch only. No new payment is required.
  name: watchToken
  scheme: bearer
  sources:
  - openapi/fetchdelta-com-openapi.yml
  type: http
slug: fetchdelta-com-authentication
source_filename: fetchdelta-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: derived\nsource: openapi/fetchdelta-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: watchToken\n  type: http\n  scheme: bearer\n  bearerFormat: 64 hexadecimal characters\n  description: Private token from the activation response for this watch only. No new payment\n    is required.\n  sources:\n  - openapi/fetchdelta-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/fetchdelta-com/authentication/fetchdelta-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Artificial Intelligence
- Data
- Pricing
- GPU
- MCP
- Web Scraping
- x402
---
