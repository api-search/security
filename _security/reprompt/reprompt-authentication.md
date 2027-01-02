---
anonymous_access: false
api_key_in: []
api_specs:
- filename: reprompt-attributes-api-openapi.yml
  format: yaml
  label: Reprompt Attributes API
  slug: reprompt-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reprompt/openapi/reprompt-attributes-api-openapi.yml
- filename: reprompt-batches-api-openapi.yml
  format: yaml
  label: Reprompt Batches API
  slug: reprompt-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reprompt/openapi/reprompt-batches-api-openapi.yml
- filename: reprompt-enrichments-api-openapi.yml
  format: yaml
  label: Reprompt Enrichments API
  slug: reprompt-enrichments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reprompt/openapi/reprompt-enrichments-api-openapi.yml
- filename: reprompt-exports-api-openapi.yml
  format: yaml
  label: Reprompt Exports API
  slug: reprompt-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reprompt/openapi/reprompt-exports-api-openapi.yml
- filename: reprompt-jobs-api-openapi.yml
  format: yaml
  label: Reprompt Jobs API
  slug: reprompt-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reprompt/openapi/reprompt-jobs-api-openapi.yml
- filename: reprompt-place-enrichment-api-openapi.yml
  format: yaml
  label: Reprompt Place Enrichment API
  slug: reprompt-place-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reprompt/openapi/reprompt-place-enrichment-api-openapi.yml
- filename: reprompt-search-answers-api-openapi.yml
  format: yaml
  label: Reprompt Search & Answers API
  slug: reprompt-search-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reprompt/openapi/reprompt-search-answers-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Reprompt Authentication
name_suffix: Authentication
oauth_flows: []
overview: Reprompt secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Reprompt
provider_slug: reprompt
scheme_count: 1
schemes:
- description: 'Bearer token in the format: Bearer YOUR_API_KEY'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/reprompt-enrichment-v2-openapi.yml
  - openapi/reprompt-place-enrichment-openapi.yml
  - openapi/reprompt-search-ask-openapi.yml
  type: http
slug: reprompt-authentication
source_filename: reprompt-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/reprompt-enrichment-v2-openapi.yml, openapi/reprompt-place-enrichment-openapi.yml,\n  openapi/reprompt-search-ask-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'Bearer token in the format: Bearer YOUR_API_KEY'\n  sources:\n  - openapi/reprompt-enrichment-v2-openapi.yml\n  - openapi/reprompt-place-enrichment-openapi.yml\n  - openapi/reprompt-search-ask-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/reprompt/authentication/reprompt-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Place Data
- Data Enrichment
- Business Data
- Location Data
- KYB
- Web Search
- AI Agents
- Geospatial
---
