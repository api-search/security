---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: overads-io-public-api-mcp-api-openapi.yml
  format: yaml
  label: overads Public API MCP API
  slug: overads-io-public-api-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overads-io/openapi/overads-io-public-api-mcp-api-openapi.yml
- filename: overads-io-public-api-v1-api-openapi.yml
  format: yaml
  label: overads Public API V1 API
  slug: overads-io-public-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overads-io/openapi/overads-io-public-api-v1-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: overads Authentication
name_suffix: Authentication
oauth_flows: []
overview: overads secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: overads
provider_slug: overads-io
scheme_count: 2
schemes:
- description: Every request carries the key as a bearer token. There is no other way to authenticate on `/public/v1`. Keys are created in Settings > API and bound to the workspace they were created in.
  expiry: A key may carry an `expiresAt`; past that instant it answers 401. Revocation in the app has the same effect immediately. There is no refresh flow.
  format: Bearer sk_live_...
  in: header
  key_prefix: sk_live_
  name: apiKey
  parameter: Authorization
  scoped: true
  scopes_ref: scopes/overads-io-scopes.yml
  sources:
  - openapi/overads-io-openapi.yml
  - https://overads.io/docs/authentication.md
  type: apiKey
- declared_in_openapi: false
  description: ChatGPT, Claude and Claude Code connect by signing in to overads (OAuth 2.1) and approving one workspace that has an active plan; every other client sends the same API key as bearer auth.
  name: mcp-oauth
  sources:
  - https://overads.io/llms.txt
  surface: MCP server https://api.overads.io/public/v1/mcp
  type: oauth2
slug: overads-io-authentication
source_filename: overads-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://overads.io/docs/authentication.md\ndocs: https://overads.io/docs/authentication\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\n  note: >-\n    The OpenAPI declares the bearer key as an apiKey scheme on the Authorization header; the docs describe it as `Authorization: Bearer sk_live_...`. The MCP server additionally accepts OAuth 2.1 sign-in for ChatGPT, Claude and Claude Code (per https://overads.io/llms.txt); that flow is not declared in the OpenAPI.\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: Authorization\n  format: 'Bearer sk_live_...'\n  description: Every request carries the key as a bearer token. There is no other way to authenticate on `/public/v1`. Keys are created in Settings > API and bound to the workspace they were created in.\n  key_prefix: sk_live_\n  scoped: true\n  scopes_ref: scopes/overads-io-scopes.yml\n  expiry: A key may carry an `expiresAt`; past that instant\
  \ it answers 401. Revocation in the app has the same effect immediately. There is no refresh flow.\n  sources:\n  - openapi/overads-io-openapi.yml\n  - https://overads.io/docs/authentication.md\n- name: mcp-oauth\n  type: oauth2\n  surface: MCP server https://api.overads.io/public/v1/mcp\n  description: ChatGPT, Claude and Claude Code connect by signing in to overads (OAuth 2.1) and approving one workspace that has an active plan; every other client sends the same API key as bearer auth.\n  declared_in_openapi: false\n  sources:\n  - https://overads.io/llms.txt\nheaders:\n- name: x-overads-workspace\n  description: An agency key may act for a client workspace it created over POST /workspaces by sending this header with the workspace id; only a direct child counts.\nstatus_codes:\n- {status: 401, meaning: 'Missing API key / Invalid API key (unknown, revoked or expired key)'}\n- {status: 402, meaning: 'workspace_locked (workspace paused) or plan_feature_unavailable (plan does not include\
  \ API access)'}\n- {status: 403, meaning: SCOPE_MISSING}\n- {status: 429, meaning: Rate limit, flat body with retryAfterSeconds}\n"
source_yaml_url: https://artifacts.apis.io/overads-io/authentication/overads-io-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Company
- Marketing Automation
- Social Media
- Advertising
- AI Agents
- Sales Outreach
- MCP
---
