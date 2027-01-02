---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: myfooddata-com-foods-api-openapi.yml
  format: yaml
  label: MyFoodData Nutrition API Foods API
  slug: myfooddata-com-foods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myfooddata-com/openapi/myfooddata-com-foods-api-openapi.yml
- filename: myfooddata-com-health-api-openapi.yml
  format: yaml
  label: MyFoodData Nutrition API Health API
  slug: myfooddata-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myfooddata-com/openapi/myfooddata-com-health-api-openapi.yml
- filename: myfooddata-com-mcp-api-openapi.yml
  format: yaml
  label: MyFoodData Nutrition API MCP API
  slug: myfooddata-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myfooddata-com/openapi/myfooddata-com-mcp-api-openapi.yml
- filename: myfooddata-com-plans-api-openapi.yml
  format: yaml
  label: MyFoodData Nutrition API Plans API
  slug: myfooddata-com-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myfooddata-com/openapi/myfooddata-com-plans-api-openapi.yml
- filename: myfooddata-com-recipes-api-openapi.yml
  format: yaml
  label: MyFoodData Nutrition API Recipes API
  slug: myfooddata-com-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myfooddata-com/openapi/myfooddata-com-recipes-api-openapi.yml
- filename: myfooddata-com-search-api-openapi.yml
  format: yaml
  label: MyFoodData Nutrition API Search API
  slug: myfooddata-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myfooddata-com/openapi/myfooddata-com-search-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: MyFoodData Nutrition API Authentication
name_suffix: Authentication
oauth_flows: []
overview: MyFoodData Nutrition API secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: MyFoodData Nutrition API
provider_slug: myfooddata-com
scheme_count: 2
schemes:
- bearerFormat: mfd_live_...
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/myfooddata-com-openapi.yaml
  type: http
- in: header
  name: apiKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/myfooddata-com-openapi.yaml
  type: apiKey
slug: myfooddata-com-authentication
source_filename: myfooddata-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: derived\nsource: openapi/myfooddata-com-openapi.yaml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: mfd_live_...\n  sources:\n  - openapi/myfooddata-com-openapi.yaml\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/myfooddata-com-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/myfooddata-com/authentication/myfooddata-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Nutrition
- Food Data
- Free
- Database
---
