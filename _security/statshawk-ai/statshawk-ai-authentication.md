---
anonymous_access: false
api_key_in: []
api_specs:
- filename: statshawk-ai-account-api-openapi.yml
  format: yaml
  label: Statshawk Account API
  slug: statshawk-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statshawk-ai/openapi/statshawk-ai-account-api-openapi.yml
- filename: statshawk-ai-analysis-api-openapi.yml
  format: yaml
  label: Statshawk Analysis API
  slug: statshawk-ai-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statshawk-ai/openapi/statshawk-ai-analysis-api-openapi.yml
- filename: statshawk-ai-assets-api-openapi.yml
  format: yaml
  label: Statshawk Assets API
  slug: statshawk-ai-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statshawk-ai/openapi/statshawk-ai-assets-api-openapi.yml
- filename: statshawk-ai-competitions-api-openapi.yml
  format: yaml
  label: Statshawk Competitions API
  slug: statshawk-ai-competitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statshawk-ai/openapi/statshawk-ai-competitions-api-openapi.yml
- filename: statshawk-ai-contests-api-openapi.yml
  format: yaml
  label: Statshawk Contests API
  slug: statshawk-ai-contests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statshawk-ai/openapi/statshawk-ai-contests-api-openapi.yml
- filename: statshawk-ai-persons-api-openapi.yml
  format: yaml
  label: Statshawk Persons API
  slug: statshawk-ai-persons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statshawk-ai/openapi/statshawk-ai-persons-api-openapi.yml
- filename: statshawk-ai-teams-api-openapi.yml
  format: yaml
  label: Statshawk Teams API
  slug: statshawk-ai-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statshawk-ai/openapi/statshawk-ai-teams-api-openapi.yml
auth_types: []
description: Authentication schemes for Statshawk API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Statshawk Authentication
name_suffix: Authentication
oauth_flows: []
overview: Statshawk declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Statshawk
provider_slug: statshawk-ai
scheme_count: 2
schemes:
- evidence: 'Every request must include your API key, either in the `X-API-Key` header:'
  header: X-API-Key
  location: header
  name: X-API-Key
  type: apiKey
- evidence: 'or as a bearer token in the `Authorization` header:'
  header: Authorization
  location: header
  name: Authorization
  type: http-bearer
slug: statshawk-ai-authentication
source_filename: statshawk-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://www.statshawk.ai/docs/getting-started/auth.md
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.statshawk.ai/docs/getting-started/auth.md\nsources:\n- https://www.statshawk.ai/docs/getting-started/auth.md\n- https://www.statshawk.ai/docs/getting-started/quickstart\n- https://www.statshawk.ai/docs/mcp/quickstart\n- https://www.statshawk.ai/docs/getting-started/auth\ndescription: Authentication schemes for Statshawk API\nschemes:\n- type: apiKey\n  name: X-API-Key\n  evidence: 'Every request must include your API key, either in the `X-API-Key` header:'\n  location: header\n  header: X-API-Key\n- type: http-bearer\n  name: Authorization\n  evidence: 'or as a bearer token in the `Authorization` header:'\n  location: header\n  header: Authorization\ndocs: https://www.statshawk.ai/docs/getting-started/auth.md\n"
source_yaml_url: https://artifacts.apis.io/statshawk-ai/authentication/statshawk-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Sports
- Statistics
- MCP
- Artificial Intelligence
---
