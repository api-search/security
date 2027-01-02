---
anonymous_access: false
api_key_in: []
api_specs:
- filename: apex-tat-va-store-health-api-openapi.yml
  format: yaml
  label: Apex Tatva Health API
  slug: apex-tat-va-store-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apex-tat-va-store/openapi/apex-tat-va-store-health-api-openapi.yml
- filename: apex-tat-va-store-public-api-openapi.yml
  format: yaml
  label: Apex Tatva Public API
  slug: apex-tat-va-store-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apex-tat-va-store/openapi/apex-tat-va-store-public-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Apex Tatva Authentication
name_suffix: Authentication
oauth_flows: []
overview: Apex Tatva secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Apex Tatva
provider_slug: apex-tat-va-store
scheme_count: 1
schemes:
- description: Optional Pro key (atv_live_…). Without it the free limit applies.
  header: 'Authorization: Bearer atv_live_YOUR_KEY'
  key_prefix: atv_live_
  name: proKey
  obtain: Sign in on the developers page, start Pro, create up to 5 personal keys
  optional: true
  scheme: bearer
  sources:
  - openapi/apex-tat-va-store-openapi.yml
  type: http
slug: apex-tat-va-store-authentication
source_filename: apex-tat-va-store-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.apex-tat-va.store/developers\nsummary:\n  types:\n  - http\nschemes:\n- name: proKey\n  type: http\n  scheme: bearer\n  description: Optional Pro key (atv_live_…). Without it the free limit applies.\n  sources:\n  - openapi/apex-tat-va-store-openapi.yml\n  key_prefix: atv_live_\n  header: 'Authorization: Bearer atv_live_YOUR_KEY'\n  optional: true\n  obtain: Sign in on the developers page, start Pro, create up to 5 personal keys\ndocs: https://www.apex-tat-va.store/developers\nmcp:\n  auth: none\n  note: Public MCP tools require no API key.\n"
source_yaml_url: https://artifacts.apis.io/apex-tat-va-store/authentication/apex-tat-va-store-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Botanicals
- Provenance
- Traditional Medicine
- Herbal
- MCP
- AI Agents
- Knowledge Base
---
