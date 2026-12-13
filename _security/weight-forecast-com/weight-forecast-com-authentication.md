---
anonymous_access: false
api_key_in: []
api_specs:
- filename: weight-forecast-com-auth-api-openapi.yml
  format: yaml
  label: Weight Forecast Auth API
  slug: weight-forecast-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weight-forecast-com/openapi/weight-forecast-com-auth-api-openapi.yml
- filename: weight-forecast-com-food-items-api-openapi.yml
  format: yaml
  label: Weight Forecast Food Items API
  slug: weight-forecast-com-food-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weight-forecast-com/openapi/weight-forecast-com-food-items-api-openapi.yml
- filename: weight-forecast-com-health-api-openapi.yml
  format: yaml
  label: Weight Forecast Health API
  slug: weight-forecast-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weight-forecast-com/openapi/weight-forecast-com-health-api-openapi.yml
- filename: weight-forecast-com-mcp-api-openapi.yml
  format: yaml
  label: Weight Forecast MCP API
  slug: weight-forecast-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weight-forecast-com/openapi/weight-forecast-com-mcp-api-openapi.yml
- filename: weight-forecast-com-weight-entries-api-openapi.yml
  format: yaml
  label: Weight Forecast Weight Entries API
  slug: weight-forecast-com-weight-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weight-forecast-com/openapi/weight-forecast-com-weight-entries-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Weight Forecast Authentication
name_suffix: Authentication
oauth_flows: []
overview: Weight Forecast secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Weight Forecast
provider_slug: weight-forecast-com
scheme_count: 1
schemes:
- bearerFormat: JWT
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/weight-forecast-com-openapi.yaml
  type: http
slug: weight-forecast-com-authentication
source_filename: weight-forecast-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/weight-forecast-com-openapi.yaml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  sources:\n  - openapi/weight-forecast-com-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/weight-forecast-com/authentication/weight-forecast-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Health
- Fitness
- Data
- Forecast
---
