---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: BIGHUB Authentication
name_suffix: Authentication
oauth_flows: []
overview: BIGHUB declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: BIGHUB
provider_slug: bighub-io
scheme_count: 2
schemes:
- evidence: BIGHUB API key for authenticating requests (X-API-Key header).
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  type: apiKey
- bearerFormat: JWT
  evidence: Alternative authentication via Bearer token. Use this or BIGHUB_API_KEY.; Management tools (API keys, webhooks, auth) require user JWT auth via BIGHUB_BEARER_TOKEN.
  name: BearerAuth
  scheme: bearer
  type: http
slug: bighub-io-authentication
source_filename: bighub-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: README of npm package @bighub/bighub-mcp 0.2.1 (https://registry.npmjs.org/@bighub%2fbighub-mcp), Environment Variables table and MCP registry entry io.bighub/mcp\nsummary: BIGHUB API requests authenticate with an API key sent in the X-API-Key header, or alternatively a Bearer token; management operations (API keys, webhooks, auth) require a user JWT bearer token.\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  evidence: BIGHUB API key for authenticating requests (X-API-Key header).\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  evidence: Alternative authentication via Bearer token. Use this or BIGHUB_API_KEY.; Management tools (API keys, webhooks, auth) require user JWT auth via BIGHUB_BEARER_TOKEN.\ndocs: https://pypi.org/project/bighub/\n"
source_yaml_url: https://artifacts.apis.io/bighub-io/authentication/bighub-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Agents
- Agent Governance
- Decision Intelligence
- MCP
- SDK
---
