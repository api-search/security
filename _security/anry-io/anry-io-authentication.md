---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Anry Authentication
name_suffix: Authentication
oauth_flows: []
overview: Anry declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Anry
provider_slug: anry-io
scheme_count: 1
schemes:
- authorization_server: https://emcfgzexiqmhecyzikuu.supabase.co/auth/v1
  bearer_methods:
  - header
  dynamic_client_registration: true
  flows:
  - authorizationCode
  name: anry_oauth
  notes:
  - Tokens minted for the Anry dashboard cannot be replayed against the MCP server.
  - No API keys or shared secrets anywhere in the flow.
  pkce: true
  resource_metadata: https://mcp.anry.io/.well-known/oauth-protected-resource
  surface: https://mcp.anry.io/mcp
  token:
    lifetime: short-lived (duration not stated)
    signing: ES256
    subject: one user
  type: oauth2
slug: anry-io-authentication
source_filename: anry-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://anry.io/docs\ndocs: https://anry.io/docs\nsummary: MCP-only surface. OAuth 2.1 authorization code with PKCE and dynamic client registration (RFC 7591); user-scoped,\n  short-lived ES256-signed tokens; no API keys.\nschemes:\n- name: anry_oauth\n  type: oauth2\n  surface: https://mcp.anry.io/mcp\n  flows:\n  - authorizationCode\n  pkce: true\n  dynamic_client_registration: true\n  authorization_server: https://emcfgzexiqmhecyzikuu.supabase.co/auth/v1\n  resource_metadata: https://mcp.anry.io/.well-known/oauth-protected-resource\n  bearer_methods:\n  - header\n  token:\n    signing: ES256\n    lifetime: short-lived (duration not stated)\n    subject: one user\n  notes:\n  - Tokens minted for the Anry dashboard cannot be replayed against the MCP server.\n  - No API keys or shared secrets anywhere in the flow.\n"
source_yaml_url: https://artifacts.apis.io/anry-io/authentication/anry-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Marketing Analytics
- E-Commerce
- Conversion Rate Optimization
- Session Replay
- Advertising
- Generative Engine Optimization
- MCP
- AI Agents
---
