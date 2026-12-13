---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: orbisearch-com-public-api-v1-api-openapi.yml
  format: yaml
  label: OrbiSearch Public API v1 API
  slug: orbisearch-com-public-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orbisearch-com/openapi/orbisearch-com-public-api-v1-api-openapi.yml
- filename: orbisearch-com-unlimited-plans-api-openapi.yml
  format: yaml
  label: OrbiSearch Unlimited Plans API
  slug: orbisearch-com-unlimited-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orbisearch-com/openapi/orbisearch-com-unlimited-plans-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: OrbiSearch Authentication
name_suffix: Authentication
oauth_flows: []
overview: OrbiSearch secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: OrbiSearch
provider_slug: orbisearch-com
scheme_count: 1
schemes:
- description: API key for authentication
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/orbisearch-com-openapi.json
  type: apiKey
slug: orbisearch-com-authentication
source_filename: orbisearch-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/orbisearch-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: API key for authentication\n  sources:\n  - openapi/orbisearch-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/orbisearch-com/authentication/orbisearch-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Email Verification
- Email Enrichment
- B2B Data
- Data Platforms
---
