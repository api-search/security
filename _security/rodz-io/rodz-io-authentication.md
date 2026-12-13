---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rodz-io-account-management-api-openapi.yml
  format: yaml
  label: Rodz Account Management API
  slug: rodz-io-account-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rodz-io/openapi/rodz-io-account-management-api-openapi.yml
- filename: rodz-io-enrichment-api-openapi.yml
  format: yaml
  label: Rodz Enrichment API
  slug: rodz-io-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rodz-io/openapi/rodz-io-enrichment-api-openapi.yml
- filename: rodz-io-feedback-api-openapi.yml
  format: yaml
  label: Rodz Feedback API
  slug: rodz-io-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rodz-io/openapi/rodz-io-feedback-api-openapi.yml
- filename: rodz-io-signals-api-openapi.yml
  format: yaml
  label: Rodz Signals API
  slug: rodz-io-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rodz-io/openapi/rodz-io-signals-api-openapi.yml
- filename: rodz-io-watchlists-api-openapi.yml
  format: yaml
  label: Rodz Watchlists API
  slug: rodz-io-watchlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rodz-io/openapi/rodz-io-watchlists-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Rodz Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rodz secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Rodz
provider_slug: rodz-io
scheme_count: 1
schemes:
- description: API key from Integrations → API in the dashboard (e.g. USR_xxxxxxxxxxxxx)
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/rodz-io-openapi.json
  type: http
slug: rodz-io-authentication
source_filename: rodz-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/rodz-io-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: API key from Integrations → API in the dashboard (e.g. USR_xxxxxxxxxxxxx)\n  sources:\n  - openapi/rodz-io-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/rodz-io/authentication/rodz-io-authentication.yml
summary_line: http · 1 scheme
tags:
- B2B
- Sales
- Intent Data
- Lead Enrichment
---
