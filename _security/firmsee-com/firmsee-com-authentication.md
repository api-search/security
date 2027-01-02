---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: firmsee-com-companies-api-openapi.yml
  format: yaml
  label: Firmsee Companies API
  slug: firmsee-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firmsee-com/openapi/firmsee-com-companies-api-openapi.yml
- filename: firmsee-com-enrichment-api-openapi.yml
  format: yaml
  label: Firmsee Enrichment API
  slug: firmsee-com-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firmsee-com/openapi/firmsee-com-enrichment-api-openapi.yml
- filename: firmsee-com-meta-api-openapi.yml
  format: yaml
  label: Firmsee Meta API
  slug: firmsee-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firmsee-com/openapi/firmsee-com-meta-api-openapi.yml
- filename: firmsee-com-tenders-api-openapi.yml
  format: yaml
  label: Firmsee Tenders API
  slug: firmsee-com-tenders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firmsee-com/openapi/firmsee-com-tenders-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Firmsee Authentication
name_suffix: Authentication
oauth_flows: []
overview: Firmsee secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Firmsee
provider_slug: firmsee-com
scheme_count: 1
schemes:
- description: Key from the Firmsee account page.
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/firmsee-com-companies-api-openapi.yml
  - openapi/firmsee-com-enrichment-api-openapi.yml
  - openapi/firmsee-com-meta-api-openapi.yml
  - openapi/firmsee-com-tenders-api-openapi.yml
  type: apiKey
slug: firmsee-com-authentication
source_filename: firmsee-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: derived\nsource: openapi/firmsee-com-companies-api-openapi.yml, openapi/firmsee-com-enrichment-api-openapi.yml,\n  openapi/firmsee-com-meta-api-openapi.yml, openapi/firmsee-com-tenders-api-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Key from the Firmsee account page.\n  sources:\n  - openapi/firmsee-com-companies-api-openapi.yml\n  - openapi/firmsee-com-enrichment-api-openapi.yml\n  - openapi/firmsee-com-meta-api-openapi.yml\n  - openapi/firmsee-com-tenders-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/firmsee-com/authentication/firmsee-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- B2B
- Lead Lists
- Financial Data
- Europe
- Company Data
- Public Tenders
- Hiring signals
- Sales Enrichment
- Procurement
- Compliance
- Market Research
---
