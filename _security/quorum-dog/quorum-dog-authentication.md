---
anonymous_access: false
api_key_in: []
api_specs:
- filename: quorum-dog-deliberation-api-openapi.yml
  format: yaml
  label: Quorum Deliberation API
  slug: quorum-dog-deliberation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quorum-dog/openapi/quorum-dog-deliberation-api-openapi.yml
- filename: quorum-dog-discovery-api-openapi.yml
  format: yaml
  label: Quorum Discovery API
  slug: quorum-dog-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quorum-dog/openapi/quorum-dog-discovery-api-openapi.yml
- filename: quorum-dog-modes-api-openapi.yml
  format: yaml
  label: Quorum Modes API
  slug: quorum-dog-modes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quorum-dog/openapi/quorum-dog-modes-api-openapi.yml
- filename: quorum-dog-receipts-api-openapi.yml
  format: yaml
  label: Quorum Receipts API
  slug: quorum-dog-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quorum-dog/openapi/quorum-dog-receipts-api-openapi.yml
- filename: quorum-dog-testing-api-openapi.yml
  format: yaml
  label: Quorum Testing API
  slug: quorum-dog-testing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quorum-dog/openapi/quorum-dog-testing-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Quorum Authentication
name_suffix: Authentication
oauth_flows: []
overview: Quorum secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Quorum
provider_slug: quorum-dog
scheme_count: 1
schemes:
- description: '`Authorization: Bearer qk_live_…` (or `qk_test_…`). Server-to-server only — a request carrying a browser `Origin` header is rejected with 403 `browser_origin_not_allowed`, because a real key sent from a browser is a leaked key.'
  name: ApiKeyAuth
  scheme: bearer
  sources:
  - openapi/quorum-dog-openapi.json
  type: http
slug: quorum-dog-authentication
source_filename: quorum-dog-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/quorum-dog-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: ApiKeyAuth\n  type: http\n  scheme: bearer\n  description: '`Authorization: Bearer qk_live_…` (or `qk_test_…`). Server-to-server only —\n    a request carrying a browser `Origin` header is rejected with 403 `browser_origin_not_allowed`,\n    because a real key sent from a browser is a leaked key.'\n  sources:\n  - openapi/quorum-dog-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/quorum-dog/authentication/quorum-dog-authentication.yml
summary_line: http · 1 scheme
tags:
- AI Deliberation
- Multi‑model AI
- Developer Tools
---
