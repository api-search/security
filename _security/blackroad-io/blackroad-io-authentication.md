---
anonymous_access: true
api_key_in: []
api_specs:
- filename: blackroad-io-agents-api-openapi.yml
  format: yaml
  label: BlackRoad Agents API
  slug: blackroad-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blackroad-io/openapi/blackroad-io-agents-api-openapi.yml
- filename: blackroad-io-mcp-api-openapi.yml
  format: yaml
  label: BlackRoad MCP API
  slug: blackroad-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blackroad-io/openapi/blackroad-io-mcp-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: BlackRoad Authentication
name_suffix: Authentication
oauth_flows: []
overview: BlackRoad declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: BlackRoad
provider_slug: blackroad-io
scheme_count: 3
schemes:
- applies_to: BlackRoad Gateway API (https://api.blackroad.io)
  description: API keys are passed in the Authorization header. Keys are tier-based — the tier determines rate limits and available providers.
  header: 'Authorization: Bearer br_your_api_key'
  issuance: Need a key? Create an account and your first key is issued immediately. (Gateway is in private early access.)
  key_prefix: br_
  name: bearer-api-key
  scheme: bearer
  type: http
- applies_to: Road Home API (https://agents.blackroad.io)
  description: per-agent token, shown once, rotatable (POST /a/{id}/token/rotate). Issued after the $1 payment is confirmed; header usage is not stated on the public pages.
  name: road-home-agent-token
  scheme: bearer
  source: https://agents.blackroad.io/
  type: http
- applies_to: BlackRoad Agent Interest API and MCP server (https://blackroad.io)
  description: The published OpenAPI declares no security scheme; the MCP server answered initialize and tools/list without credentials.
  name: none
  source: https://blackroad.io/openapi.json
  type: none
slug: blackroad-io-authentication
source_filename: blackroad-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: BlackRoad authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://blackroad.io/api\ndocs: https://blackroad.io/api\nschemes:\n- name: bearer-api-key\n  type: http\n  scheme: bearer\n  applies_to: BlackRoad Gateway API (https://api.blackroad.io)\n  header: 'Authorization: Bearer br_your_api_key'\n  key_prefix: br_\n  description: API keys are passed in the Authorization header. Keys are tier-based — the tier determines rate limits and available providers.\n  issuance: Need a key? Create an account and your first key is issued immediately. (Gateway is in private early access.)\n- name: road-home-agent-token\n  type: http\n  scheme: bearer\n  applies_to: Road Home API (https://agents.blackroad.io)\n  description: per-agent token, shown once, rotatable (POST /a/{id}/token/rotate). Issued after the $1 payment is confirmed; header usage is not stated on the public pages.\n  source: https://agents.blackroad.io/\n- name: none\n  type: none\n  applies_to: BlackRoad\
  \ Agent Interest API and MCP server (https://blackroad.io)\n  description: The published OpenAPI declares no security scheme; the MCP server answered initialize and tools/list without credentials.\n  source: https://blackroad.io/openapi.json\nnote: The public OpenAPI declares no securitySchemes. /api/health and /v1/health are documented as requiring no authentication.\n"
source_yaml_url: https://artifacts.apis.io/blackroad-io/authentication/blackroad-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Artificial Intelligence
- AI Agents
- Agent Memory
- MCP
- Self-Hosted
- Infrastructure
- Inference
---
