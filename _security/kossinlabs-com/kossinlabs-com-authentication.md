---
anonymous_access: false
api_key_in:
- header
- query
api_specs:
- filename: kossinlabs-com-auctions-api-openapi.yml
  format: yaml
  label: Kossin Labs Auctions API
  slug: kossinlabs-com-auctions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kossinlabs-com/openapi/kossinlabs-com-auctions-api-openapi.yml
- filename: kossinlabs-com-health-api-openapi.yml
  format: yaml
  label: Kossin Labs Health API
  slug: kossinlabs-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kossinlabs-com/openapi/kossinlabs-com-health-api-openapi.yml
- filename: kossinlabs-com-keys-api-openapi.yml
  format: yaml
  label: Kossin Labs Keys API
  slug: kossinlabs-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kossinlabs-com/openapi/kossinlabs-com-keys-api-openapi.yml
- filename: kossinlabs-com-latest-api-openapi.yml
  format: yaml
  label: Kossin Labs Latest API
  slug: kossinlabs-com-latest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kossinlabs-com/openapi/kossinlabs-com-latest-api-openapi.yml
- filename: kossinlabs-com-prices-api-openapi.yml
  format: yaml
  label: Kossin Labs Prices API
  slug: kossinlabs-com-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kossinlabs-com/openapi/kossinlabs-com-prices-api-openapi.yml
- filename: kossinlabs-com-reports-api-openapi.yml
  format: yaml
  label: Kossin Labs Reports API
  slug: kossinlabs-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kossinlabs-com/openapi/kossinlabs-com-reports-api-openapi.yml
- filename: kossinlabs-com-sample-api-openapi.yml
  format: yaml
  label: Kossin Labs Sample API
  slug: kossinlabs-com-sample-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kossinlabs-com/openapi/kossinlabs-com-sample-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Kossin Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Kossin Labs secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Kossin Labs
provider_slug: kossinlabs-com
scheme_count: 2
schemes:
- in: header
  name: ApiKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/kossinlabs-com-openapi.json
  type: apiKey
- in: query
  name: ApiKeyQuery
  parameter: api_key
  sources:
  - openapi/kossinlabs-com-openapi.json
  type: apiKey
slug: kossinlabs-com-authentication
source_filename: kossinlabs-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/kossinlabs-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\n  - query\nschemes:\n- name: ApiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/kossinlabs-com-openapi.json\n- name: ApiKeyQuery\n  type: apiKey\n  in: query\n  parameter: api_key\n  sources:\n  - openapi/kossinlabs-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/kossinlabs-com/authentication/kossinlabs-com-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Cattle
- Livestock
- Agriculture
- USDA
- auction prices
---
