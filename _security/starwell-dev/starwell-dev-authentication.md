---
anonymous_access: false
api_key_in: []
api_specs:
- filename: starwell-dev-answer-api-openapi.yml
  format: yaml
  label: Starwell Answer API
  slug: starwell-dev-answer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starwell-dev/openapi/starwell-dev-answer-api-openapi.yml
- filename: starwell-dev-catalog-api-openapi.yml
  format: yaml
  label: Starwell Catalog API
  slug: starwell-dev-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starwell-dev/openapi/starwell-dev-catalog-api-openapi.yml
- filename: starwell-dev-mcp-api-openapi.yml
  format: yaml
  label: Starwell MCP API
  slug: starwell-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starwell-dev/openapi/starwell-dev-mcp-api-openapi.yml
- filename: starwell-dev-monitors-api-openapi.yml
  format: yaml
  label: Starwell Monitors API
  slug: starwell-dev-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starwell-dev/openapi/starwell-dev-monitors-api-openapi.yml
- filename: starwell-dev-sources-api-openapi.yml
  format: yaml
  label: Starwell Sources API
  slug: starwell-dev-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starwell-dev/openapi/starwell-dev-sources-api-openapi.yml
- filename: starwell-dev-starwell-api-api-openapi.yml
  format: yaml
  label: Starwell Starwell API
  slug: starwell-dev-starwell-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starwell-dev/openapi/starwell-dev-starwell-api-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Starwell Authentication
name_suffix: Authentication
oauth_flows: []
overview: Starwell secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Starwell
provider_slug: starwell-dev
scheme_count: 1
schemes:
- description: 'Optional: anonymous callers get per-IP preview limits; keys (dlk_live_...) get daily tier quotas with usage metering. Also accepted as X-API-Key. Free keys come with an account at /account.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/starwell-dev-openapi.yml
  type: http
slug: starwell-dev-authentication
source_filename: starwell-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/starwell-dev-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: 'Optional: anonymous callers get per-IP preview limits; keys (dlk_live_...) get\n    daily tier quotas with usage metering. Also accepted as X-API-Key. Free keys come with an\n    account at /account.'\n  sources:\n  - openapi/starwell-dev-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/starwell-dev/authentication/starwell-dev-authentication.yml
summary_line: http · 1 scheme
tags:
- Data
- Artificial Intelligence
- Statistics
- Open Data
---
