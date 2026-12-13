---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: modelpricewatch-com-openapi.yml
  format: yaml
  label: Model Price Watch API
  slug: model-price-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelpricewatch-com/openapi/modelpricewatch-com-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Model Price Watch Authentication
name_suffix: Authentication
oauth_flows: []
overview: Model Price Watch secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Model Price Watch
provider_slug: modelpricewatch-com
scheme_count: 1
schemes:
- description: Optional. Omit for the free tier; a key raises the daily request limit. See https://modelpricewatch.com/api-pricing/
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/modelpricewatch-com-openapi.yml
  type: apiKey
slug: modelpricewatch-com-authentication
source_filename: modelpricewatch-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: derived\nsource: openapi/modelpricewatch-com-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Optional. Omit for the free tier; a key raises the daily request limit. See https://modelpricewatch.com/api-pricing/\n  sources:\n  - openapi/modelpricewatch-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/modelpricewatch-com/authentication/modelpricewatch-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- LLM
- Pricing
- Data
- Artificial Intelligence
---
