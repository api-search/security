---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: balticfirms-eu-auth-api-openapi.yml
  format: yaml
  label: Baltic Firms Auth API
  slug: balticfirms-eu-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balticfirms-eu/openapi/balticfirms-eu-auth-api-openapi.yml
- filename: balticfirms-eu-companies-api-openapi.yml
  format: yaml
  label: Baltic Firms Companies API
  slug: balticfirms-eu-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balticfirms-eu/openapi/balticfirms-eu-companies-api-openapi.yml
- filename: balticfirms-eu-datasets-api-openapi.yml
  format: yaml
  label: Baltic Firms Datasets API
  slug: balticfirms-eu-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balticfirms-eu/openapi/balticfirms-eu-datasets-api-openapi.yml
- filename: balticfirms-eu-feeds-api-openapi.yml
  format: yaml
  label: Baltic Firms Feeds API
  slug: balticfirms-eu-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balticfirms-eu/openapi/balticfirms-eu-feeds-api-openapi.yml
- filename: balticfirms-eu-reviews-api-openapi.yml
  format: yaml
  label: Baltic Firms Reviews API
  slug: balticfirms-eu-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balticfirms-eu/openapi/balticfirms-eu-reviews-api-openapi.yml
- filename: balticfirms-eu-stats-api-openapi.yml
  format: yaml
  label: Baltic Firms Stats API
  slug: balticfirms-eu-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balticfirms-eu/openapi/balticfirms-eu-stats-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Baltic Firms Authentication
name_suffix: Authentication
oauth_flows: []
overview: Baltic Firms secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Baltic Firms
provider_slug: balticfirms-eu
scheme_count: 1
schemes:
- in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/balticfirms-eu-openapi.json
  type: apiKey
slug: balticfirms-eu-authentication
source_filename: balticfirms-eu-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: derived\nsource: openapi/balticfirms-eu-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/balticfirms-eu-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/balticfirms-eu/authentication/balticfirms-eu-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Data
- Baltic
- Registries
---
