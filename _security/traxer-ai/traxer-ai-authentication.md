---
anonymous_access: false
api_key_in: []
api_specs:
- filename: traxer-ai-diagnostics-api-openapi.yml
  format: yaml
  label: Traxer Diagnostics API
  slug: traxer-ai-diagnostics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traxer-ai/openapi/traxer-ai-diagnostics-api-openapi.yml
- filename: traxer-ai-fitment-api-openapi.yml
  format: yaml
  label: Traxer Fitment API
  slug: traxer-ai-fitment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traxer-ai/openapi/traxer-ai-fitment-api-openapi.yml
- filename: traxer-ai-identity-api-openapi.yml
  format: yaml
  label: Traxer Identity API
  slug: traxer-ai-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traxer-ai/openapi/traxer-ai-identity-api-openapi.yml
- filename: traxer-ai-machines-api-openapi.yml
  format: yaml
  label: Traxer Machines API
  slug: traxer-ai-machines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traxer-ai/openapi/traxer-ai-machines-api-openapi.yml
- filename: traxer-ai-manuals-api-openapi.yml
  format: yaml
  label: Traxer Manuals API
  slug: traxer-ai-manuals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traxer-ai/openapi/traxer-ai-manuals-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Traxer Authentication
name_suffix: Authentication
oauth_flows: []
overview: Traxer secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Traxer
provider_slug: traxer-ai
scheme_count: 1
schemes:
- bearerFormat: trx_live_* | trx_test_*
  description: Scoped Bearer key minted free at https://www.traxer.ai/developers. All 8 tool scopes + provenance:urls are unlocked on $0 Sandbox (1,000 calls/mo, 15 req/min). One key works across both REST (/api/v1/*) and Hosted Remote MCP (/api/v1/mcp).
  header: 'Authorization: Bearer <KEY>'
  key_prefixes:
    live: trx_live_
    test: trx_test_
  key_ttl: Non-expiring
  name: TraxerScopedBearerKey
  scheme: bearer
  self_serve: Email or Google sign-in at https://www.traxer.ai/developers mints an instant Sandbox key
  sources:
  - openapi/traxer-ai-openapi.yml
  type: http
  unauthenticated:
  - MCP discovery (initialize, ping, tools/list, resources/list) on POST /api/v1/mcp
  - GET /api/v1/diagnostics/reason
  - zero-auth public MCP at https://www.traxer.ai/api/public/mcp
slug: traxer-ai-authentication
source_filename: traxer-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.traxer.ai/llms-full.txt (section 3) + openapi/traxer-ai-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: TraxerScopedBearerKey\n  type: http\n  scheme: bearer\n  bearerFormat: trx_live_* | trx_test_*\n  description: Scoped Bearer key minted free at https://www.traxer.ai/developers. All 8 tool scopes + provenance:urls are unlocked on $0 Sandbox (1,000 calls/mo, 15 req/min). One key works across both REST\n    (/api/v1/*) and Hosted Remote MCP (/api/v1/mcp).\n  sources:\n  - openapi/traxer-ai-openapi.yml\n  header: 'Authorization: Bearer <KEY>'\n  key_prefixes:\n    test: trx_test_\n    live: trx_live_\n  self_serve: Email or Google sign-in at https://www.traxer.ai/developers mints an instant Sandbox key\n  key_ttl: Non-expiring\n  unauthenticated:\n  - MCP discovery (initialize, ping, tools/list, resources/list) on POST /api/v1/mcp\n  - GET /api/v1/diagnostics/reason\n  - zero-auth public MCP at https://www.traxer.ai/api/public/mcp\n\
  docs: https://www.traxer.ai/developers\nprotected_resource_metadata: https://www.traxer.ai/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/traxer-ai/authentication/traxer-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Power-Sports
- Automotive
- Vehicle Data
- Diagnostics
- Recalls
- MCP
- AI Agents
---
