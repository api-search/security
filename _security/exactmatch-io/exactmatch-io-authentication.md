---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Exact Match Authentication
name_suffix: Authentication
oauth_flows: []
overview: Exact Match declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Exact Match
provider_slug: exactmatch-io
scheme_count: 2
schemes:
- authorization_endpoint: https://mcp.exactmatch.io/authorize
  dynamic_client_registration: true
  flows:
  - authorization_code
  - refresh_token
  name: oauth2
  pkce: S256 only (plain PKCE is disabled)
  registration_endpoint: https://mcp.exactmatch.io/oauth/register
  scopes:
  - mcp
  token_endpoint: https://mcp.exactmatch.io/oauth/token
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  token_lifetime: 7 days (access), 90 days (refresh); each refresh starts a new 90 days
  type: oauth2
- header: X-API-Key
  in: header
  key_prefixes:
    live: em_
    sandbox: emdev_
  name: X-API-Key
  note: Each endpoint accepts only its own environment keys; a mismatch returns 401 environment_mismatch. Keys are hashed with SHA-256 before storage. API keys need the Enterprise plan (otherwise 403 api_access_disabled, reason plan_required).
  type: apiKey
slug: exactmatch-io-authentication
source_filename: exactmatch-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://mcp.exactmatch.io/docs/v2/authentication\n- https://mcp.exactmatch.io/.well-known/oauth-authorization-server\n- https://mcp.exactmatch.io/.well-known/oauth-protected-resource\ndocs: https://mcp.exactmatch.io/docs/v2/authentication\nsummary: 'Two methods on the same MCP JSON-RPC endpoint: OAuth 2.0 with PKCE for MCP clients (Claude Desktop, Claude Code, Claude.ai, ChatGPT, Cursor, VS Code) and an X-API-Key header for scripts and pipelines. API keys require the Enterprise plan.'\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - authorization_code\n  - refresh_token\n  authorization_endpoint: https://mcp.exactmatch.io/authorize\n  token_endpoint: https://mcp.exactmatch.io/oauth/token\n  registration_endpoint: https://mcp.exactmatch.io/oauth/register\n  pkce: S256 only (plain PKCE is disabled)\n  scopes:\n  - mcp\n  token_lifetime: 7 days (access), 90 days (refresh); each refresh starts a new 90 days\n  token_endpoint_auth_methods:\n\
  \  - client_secret_basic\n  - client_secret_post\n  - none\n  dynamic_client_registration: true\n- name: X-API-Key\n  type: apiKey\n  in: header\n  header: X-API-Key\n  key_prefixes:\n    live: em_\n    sandbox: emdev_\n  note: Each endpoint accepts only its own environment keys; a mismatch returns 401 environment_mismatch. Keys are hashed with SHA-256 before storage. API keys need the Enterprise plan (otherwise 403 api_access_disabled, reason plan_required).\n"
source_yaml_url: https://artifacts.apis.io/exactmatch-io/authentication/exactmatch-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Consumer Data
- Identity Resolution
- Data Enrichment
- Audience Intelligence
- Marketing
- MCP
- B2B Data
---
