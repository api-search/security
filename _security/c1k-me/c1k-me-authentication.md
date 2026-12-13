---
anonymous_access: false
api_key_in: []
api_specs:
- filename: c1k-me-account-api-openapi.yml
  format: yaml
  label: c1k.me Account API
  slug: c1k-me-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/c1k-me/openapi/c1k-me-account-api-openapi.yml
- filename: c1k-me-analytics-api-openapi.yml
  format: yaml
  label: c1k.me Analytics API
  slug: c1k-me-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/c1k-me/openapi/c1k-me-analytics-api-openapi.yml
- filename: c1k-me-events-api-openapi.yml
  format: yaml
  label: c1k.me Events API
  slug: c1k-me-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/c1k-me/openapi/c1k-me-events-api-openapi.yml
- filename: c1k-me-import-and-export-api-openapi.yml
  format: yaml
  label: c1k.me Import and export API
  slug: c1k-me-import-and-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/c1k-me/openapi/c1k-me-import-and-export-api-openapi.yml
- filename: c1k-me-integrations-api-openapi.yml
  format: yaml
  label: c1k.me Integrations API
  slug: c1k-me-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/c1k-me/openapi/c1k-me-integrations-api-openapi.yml
- filename: c1k-me-links-api-openapi.yml
  format: yaml
  label: c1k.me Links API
  slug: c1k-me-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/c1k-me/openapi/c1k-me-links-api-openapi.yml
- filename: c1k-me-members-api-openapi.yml
  format: yaml
  label: c1k.me Members API
  slug: c1k-me-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/c1k-me/openapi/c1k-me-members-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: c1k.me Authentication
name_suffix: Authentication
oauth_flows: []
overview: c1k.me secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: c1k.me
provider_slug: c1k-me
scheme_count: 1
schemes:
- description: A REST key (c1k_rest_...) from the Integrations page.
  name: bearerKey
  scheme: bearer
  sources:
  - openapi/c1k-me-openapi.yml
  type: http
slug: c1k-me-authentication
source_filename: c1k-me-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/c1k-me-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerKey\n  type: http\n  scheme: bearer\n  description: A REST key (c1k_rest_...) from the Integrations page.\n  sources:\n  - openapi/c1k-me-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/c1k-me/authentication/c1k-me-authentication.yml
summary_line: http · 1 scheme
tags:
- Short Links
- Developer Tools
- Pricing
- OpenAPI
- MCP
---
