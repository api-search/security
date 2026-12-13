---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: airroi-calculator-api-openapi.yml
  format: yaml
  label: AirROI Calculator API
  slug: airroi-calculator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airroi/openapi/airroi-calculator-api-openapi.yml
- filename: airroi-listings-api-openapi.yml
  format: yaml
  label: AirROI Listings API
  slug: airroi-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airroi/openapi/airroi-listings-api-openapi.yml
- filename: airroi-markets-api-openapi.yml
  format: yaml
  label: AirROI Markets API
  slug: airroi-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airroi/openapi/airroi-markets-api-openapi.yml
- filename: airroi-price-recommendation-api-openapi.yml
  format: yaml
  label: AirROI Price Recommendation API
  slug: airroi-price-recommendation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airroi/openapi/airroi-price-recommendation-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: AirROI Authentication
name_suffix: Authentication
oauth_flows: []
overview: AirROI secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: AirROI
provider_slug: airroi
scheme_count: 1
schemes:
- description: API key required for all endpoints. Include in header as 'x-api-key'.
  in: header
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/airroi-openapi.json
  type: apiKey
slug: airroi-authentication
source_filename: airroi-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/airroi-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: API key required for all endpoints. Include in header as 'x-api-key'.\n  sources:\n  - openapi/airroi-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/airroi/authentication/airroi-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Data
- Analytics
- Real Estate
---
