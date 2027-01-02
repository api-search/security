---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: FluxTime Authentication
name_suffix: Authentication
oauth_flows: []
overview: FluxTime declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: FluxTime
provider_slug: fluxtime-io
scheme_count: 2
schemes:
- authorization_servers:
  - https://jzkyqznijjbckjkrncaj.supabase.co/auth/v1
  bearer_methods_supported:
  - header
  description: The MCP endpoint at https://mcp.fluxtime.io/mcp is an OAuth 2.0 protected resource. Its RFC 9728 Protected Resource Metadata delegates authorization to Supabase Auth at https://jzkyqznijjbckjkrncaj.supabase.co/auth/v1, accepts a bearer token in the Authorization header, and supports the scopes `email` and `offline_access`. User sign-in on the FluxTime web app offers Continue with Apple, Continue with Google, or email + 6-digit code.
  evidence_urls:
  - https://mcp.fluxtime.io/.well-known/oauth-protected-resource
  - https://www.fluxtime.io/docs/mcp/
  - https://www.fluxtime.io/docs/cloud-sync/
  - https://www.fluxtime.io/docs/web-app/
  flows:
  - authorization_code
  identity_providers:
  - Apple (Sign in with Apple)
  - Google
  - Email + 6-digit code
  name: FluxTime MCP OAuth
  scopes:
  - email
  - offline_access
  token_location: header
  type: oauth2
- description: FluxTime does not issue API keys. The only programmatic surface is the MCP server, which is authorised through the OAuth flow above; there is no key-based alternative documented.
  evidence_urls:
  - https://www.fluxtime.io/docs/mcp/
  name: No public API keys
  type: no-api-key
slug: fluxtime-io-authentication
source_filename: fluxtime-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://mcp.fluxtime.io/.well-known/oauth-protected-resource\ndocs: https://www.fluxtime.io/docs/mcp/\nschemes:\n  - type: oauth2\n    name: FluxTime MCP OAuth\n    description: >-\n      The MCP endpoint at https://mcp.fluxtime.io/mcp is an OAuth 2.0 protected\n      resource. Its RFC 9728 Protected Resource Metadata delegates\n      authorization to Supabase Auth at\n      https://jzkyqznijjbckjkrncaj.supabase.co/auth/v1, accepts a bearer token\n      in the Authorization header, and supports the scopes `email` and\n      `offline_access`. User sign-in on the FluxTime web app offers Continue\n      with Apple, Continue with Google, or email + 6-digit code.\n    flows:\n      - authorization_code\n    token_location: header\n    bearer_methods_supported:\n      - header\n    authorization_servers:\n      - https://jzkyqznijjbckjkrncaj.supabase.co/auth/v1\n    scopes:\n      - email\n      - offline_access\n    identity_providers:\n\
  \      - Apple (Sign in with Apple)\n      - Google\n      - Email + 6-digit code\n    evidence_urls:\n      - https://mcp.fluxtime.io/.well-known/oauth-protected-resource\n      - https://www.fluxtime.io/docs/mcp/\n      - https://www.fluxtime.io/docs/cloud-sync/\n      - https://www.fluxtime.io/docs/web-app/\n  - type: no-api-key\n    name: No public API keys\n    description: >-\n      FluxTime does not issue API keys. The only programmatic surface is the\n      MCP server, which is authorised through the OAuth flow above; there is\n      no key-based alternative documented.\n    evidence_urls:\n      - https://www.fluxtime.io/docs/mcp/\n"
source_yaml_url: https://artifacts.apis.io/fluxtime-io/authentication/fluxtime-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Productivity
- Daily Planner
- Time Blocking
- Time Tracking
- Journaling
- Goals
- AI Planner
- Calendar
- Apple
- MCP
---
