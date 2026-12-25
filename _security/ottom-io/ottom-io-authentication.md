---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ottom-io-ci-api-openapi.yml
  format: yaml
  label: Ottom CI API
  slug: ottom-io-ci-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ottom-io/openapi/ottom-io-ci-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Ottom Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ottom secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Ottom
provider_slug: ottom-io
scheme_count: 2
schemes:
- applies_to: Ottom HTTP API (POST /api/ci/runs, GET /api/ci/runs/{runId})
  description: A CI token for one store, minted on the store’s workspace page and shown once.
  docs_text: 'Send the store''s CI token as `Authorization: Bearer <token>`. Base URL: https://ottom.io'
  format: 'Authorization: Bearer <token>'
  header: Authorization
  issuance: An owner or admin mints a CI token for the store on its workspace page. It is shown once.
  name: ciToken
  scheme: bearer
  scope_note: A token reaches one store and that store’s staging origin, nothing else.
  sources:
  - openapi/ottom-io-openapi.yml
  - https://ottom.io/developers/api
  type: http
- applies_to: Ottom MCP server (https://ottom.io/mcp)
  description: MCP server key sent as a bearer token in the Authorization header. Keys come with every paid Ottom plan and start with ottom_mcp_; shown once. Listing the tools, initialize and ping need no key.
  key_prefix: ottom_mcp_
  name: mcpKey
  scheme: bearer
  sources:
  - https://ottom.io/developers/mcp
  type: http
slug: ottom-io-authentication
source_filename: ottom-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://ottom.io/developers/api\ndocs: https://ottom.io/developers/api#authentication\nsummary:\n  types:\n  - http\nschemes:\n- name: ciToken\n  type: http\n  scheme: bearer\n  description: A CI token for one store, minted on the store’s workspace page and shown once.\n  header: Authorization\n  format: 'Authorization: Bearer <token>'\n  docs_text: \"Send the store's CI token as `Authorization: Bearer <token>`. Base URL: https://ottom.io\"\n  scope_note: A token reaches one store and that store’s staging origin, nothing else.\n  issuance: An owner or admin mints a CI token for the store on its workspace page. It is shown once.\n  applies_to: Ottom HTTP API (POST /api/ci/runs, GET /api/ci/runs/{runId})\n  sources:\n  - openapi/ottom-io-openapi.yml\n  - https://ottom.io/developers/api\n- name: mcpKey\n  type: http\n  scheme: bearer\n  description: MCP server key sent as a bearer token in the Authorization header. Keys come with\
  \ every paid Ottom plan and start with ottom_mcp_; shown once. Listing the tools, initialize and ping need no key.\n  key_prefix: ottom_mcp_\n  applies_to: Ottom MCP server (https://ottom.io/mcp)\n  sources:\n  - https://ottom.io/developers/mcp\n"
source_yaml_url: https://artifacts.apis.io/ottom-io/authentication/ottom-io-authentication.yml
summary_line: http · 2 schemes
tags:
- Company
- Agentic Commerce
- AI Agents
- E-Commerce
- MCP
- Synthetic Monitoring
- Testing
---
