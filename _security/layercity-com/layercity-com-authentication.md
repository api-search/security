---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: layercity-com-changes-api-openapi.yml
  format: yaml
  label: Layercity Changes API
  slug: layercity-com-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/layercity-com/openapi/layercity-com-changes-api-openapi.yml
- filename: layercity-com-filters-api-openapi.yml
  format: yaml
  label: Layercity Filters API
  slug: layercity-com-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/layercity-com/openapi/layercity-com-filters-api-openapi.yml
- filename: layercity-com-history-api-openapi.yml
  format: yaml
  label: Layercity History API
  slug: layercity-com-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/layercity-com/openapi/layercity-com-history-api-openapi.yml
- filename: layercity-com-legacy-api-openapi.yml
  format: yaml
  label: Layercity Legacy API
  slug: layercity-com-legacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/layercity-com/openapi/layercity-com-legacy-api-openapi.yml
- filename: layercity-com-listings-api-openapi.yml
  format: yaml
  label: Layercity Listings API
  slug: layercity-com-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/layercity-com/openapi/layercity-com-listings-api-openapi.yml
- filename: layercity-com-market-rents-api-openapi.yml
  format: yaml
  label: Layercity Market Rents API
  slug: layercity-com-market-rents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/layercity-com/openapi/layercity-com-market-rents-api-openapi.yml
- filename: layercity-com-properties-api-openapi.yml
  format: yaml
  label: Layercity Properties API
  slug: layercity-com-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/layercity-com/openapi/layercity-com-properties-api-openapi.yml
- filename: layercity-com-reference-api-openapi.yml
  format: yaml
  label: Layercity Reference API
  slug: layercity-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/layercity-com/openapi/layercity-com-reference-api-openapi.yml
- filename: layercity-com-rent-estimates-api-openapi.yml
  format: yaml
  label: Layercity Rent Estimates API
  slug: layercity-com-rent-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/layercity-com/openapi/layercity-com-rent-estimates-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Layercity Authentication
name_suffix: Authentication
oauth_flows: []
overview: Layercity secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Layercity
provider_slug: layercity-com
scheme_count: 2
schemes:
- in: header
  name: apiKey
  parameter: x-api-key
  sources:
  - openapi/layercity-com-cx-openapi.json
  - openapi/layercity-com-openapi.json
  - openapi/layercity-com-rc-openapi.json
  - openapi/layercity-com-rentals-openapi.json
  type: apiKey
- name: bearer
  scheme: bearer
  sources:
  - openapi/layercity-com-cx-openapi.json
  - openapi/layercity-com-openapi.json
  - openapi/layercity-com-rc-openapi.json
  - openapi/layercity-com-rentals-openapi.json
  type: http
slug: layercity-com-authentication
source_filename: layercity-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: derived\nsource: openapi/layercity-com-cx-openapi.json, openapi/layercity-com-openapi.json, openapi/layercity-com-rc-openapi.json,\n  openapi/layercity-com-rentals-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  sources:\n  - openapi/layercity-com-cx-openapi.json\n  - openapi/layercity-com-openapi.json\n  - openapi/layercity-com-rc-openapi.json\n  - openapi/layercity-com-rentals-openapi.json\n- name: bearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/layercity-com-cx-openapi.json\n  - openapi/layercity-com-openapi.json\n  - openapi/layercity-com-rc-openapi.json\n  - openapi/layercity-com-rentals-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/layercity-com/authentication/layercity-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Real Estate
- Data API
- MCP
- Datasets
- Company
---
