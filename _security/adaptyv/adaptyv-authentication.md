---
anonymous_access: false
api_key_in: []
api_specs:
- filename: adaptyv-experiments-api-openapi.yml
  format: yaml
  label: Adaptyv Experiments API
  slug: adaptyv-experiments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptyv/openapi/adaptyv-experiments-api-openapi.yml
- filename: adaptyv-feedback-api-openapi.yml
  format: yaml
  label: Adaptyv Feedback API
  slug: adaptyv-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptyv/openapi/adaptyv-feedback-api-openapi.yml
- filename: adaptyv-info-api-openapi.yml
  format: yaml
  label: Adaptyv Info API
  slug: adaptyv-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptyv/openapi/adaptyv-info-api-openapi.yml
- filename: adaptyv-invoices-api-openapi.yml
  format: yaml
  label: Adaptyv Invoices API
  slug: adaptyv-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptyv/openapi/adaptyv-invoices-api-openapi.yml
- filename: adaptyv-quotes-api-openapi.yml
  format: yaml
  label: Adaptyv Quotes API
  slug: adaptyv-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptyv/openapi/adaptyv-quotes-api-openapi.yml
- filename: adaptyv-results-api-openapi.yml
  format: yaml
  label: Adaptyv Results API
  slug: adaptyv-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptyv/openapi/adaptyv-results-api-openapi.yml
- filename: adaptyv-sequences-api-openapi.yml
  format: yaml
  label: Adaptyv Sequences API
  slug: adaptyv-sequences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptyv/openapi/adaptyv-sequences-api-openapi.yml
- filename: adaptyv-targets-api-openapi.yml
  format: yaml
  label: Adaptyv Targets API
  slug: adaptyv-targets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptyv/openapi/adaptyv-targets-api-openapi.yml
- filename: adaptyv-tokens-api-openapi.yml
  format: yaml
  label: Adaptyv Tokens API
  slug: adaptyv-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptyv/openapi/adaptyv-tokens-api-openapi.yml
- filename: adaptyv-updates-api-openapi.yml
  format: yaml
  label: Adaptyv Updates API
  slug: adaptyv-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptyv/openapi/adaptyv-updates-api-openapi.yml
- filename: adaptyv-webhooks-api-openapi.yml
  format: yaml
  label: Adaptyv Webhooks API
  slug: adaptyv-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptyv/openapi/adaptyv-webhooks-api-openapi.yml
- filename: adaptyv-whoami-api-openapi.yml
  format: yaml
  label: Adaptyv Whoami API
  slug: adaptyv-whoami-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptyv/openapi/adaptyv-whoami-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Adaptyv Authentication
name_suffix: Authentication
oauth_flows: []
overview: Adaptyv secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Adaptyv
provider_slug: adaptyv
scheme_count: 1
schemes:
- bearerFormat: Adaptyv Biscuits v0
  description: Biscuit-based bearer token. Obtain tokens from the Adaptyv Portal or via the `/tokens` endpoint. Tokens encode organization membership and role-based capabilities; the API verifies the token's cryptographic signature and authorization claims before processing requests. Use `/tokens/attenuate` to create restricted tokens for delegation.
  name: adaptyv_biscuits_v0
  scheme: bearer
  sources:
  - openapi/adaptyv-openapi.json
  type: http
slug: adaptyv-authentication
source_filename: adaptyv-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: derived\nsource: openapi/adaptyv-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: adaptyv_biscuits_v0\n  type: http\n  scheme: bearer\n  bearerFormat: Adaptyv Biscuits v0\n  description: Biscuit-based bearer token. Obtain tokens from the Adaptyv Portal or via the\n    `/tokens` endpoint. Tokens encode organization membership and role-based capabilities; the\n    API verifies the token's cryptographic signature and authorization claims before processing\n    requests. Use `/tokens/attenuate` to create restricted tokens for delegation.\n  sources:\n  - openapi/adaptyv-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/adaptyv/authentication/adaptyv-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Biotechnology
- Artificial Intelligence
- Protein Design
- Automation
---
