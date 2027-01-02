---
anonymous_access: false
api_key_in: []
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Nixo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Nixo secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Nixo
provider_slug: nixo
scheme_count: 1
schemes:
- authorization_servers:
  - https://ferzkabwvnktpyvfjvmb.supabase.co/auth/v1
  bearerFormat: jwt
  bearer_methods_supported:
  - header
  description: 'OAuth 2.0 Bearer token issued by the Supabase authorization server declared on the resource (`https://ferzkabwvnktpyvfjvmb.supabase.co/auth/v1`), presented in the `Authorization: Bearer <token>` request header against the MCP resource `https://dev.withnixo.com/mcp`. Flow and scopes are not publicly documented; the provider is in Limited Early Access with no self-serve onboarding.'
  name: mcpOAuth2Bearer
  resource: https://dev.withnixo.com/mcp
  source: https://dev.withnixo.com/.well-known/oauth-protected-resource
  type: oauth2
slug: nixo-authentication
source_filename: nixo-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "# Authentication profile transcribed from the provider's own OAuth Protected Resource\n# metadata (RFC 9728), fetched from dev.withnixo.com/.well-known/oauth-protected-resource.\n# Nixo publishes no developer documentation; this well-known document is the sole\n# machine-readable statement of how the advertised API surface is secured.\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://dev.withnixo.com/.well-known/oauth-protected-resource\ndocs: https://dev.withnixo.com/.well-known/oauth-protected-resource\nsummary:\n  types:\n  - oauth2\n  mcp_resource: https://dev.withnixo.com/mcp\n  authorization_servers:\n  - https://ferzkabwvnktpyvfjvmb.supabase.co/auth/v1\n  bearer_methods_supported:\n  - header\n  note: The /mcp resource returned HTTP 401 to an unauthenticated JSON-RPC request,\n    which is consistent with the Supabase-issued bearer token requirement declared here.\nschemes:\n- name: mcpOAuth2Bearer\n  type: oauth2\n  description: 'OAuth 2.0 Bearer token issued\
  \ by the Supabase authorization server\n    declared on the resource (`https://ferzkabwvnktpyvfjvmb.supabase.co/auth/v1`),\n    presented in the `Authorization: Bearer <token>` request header against the MCP\n    resource `https://dev.withnixo.com/mcp`. Flow and scopes are not publicly\n    documented; the provider is in Limited Early Access with no self-serve onboarding.'\n  bearerFormat: jwt\n  authorization_servers:\n  - https://ferzkabwvnktpyvfjvmb.supabase.co/auth/v1\n  bearer_methods_supported:\n  - header\n  resource: https://dev.withnixo.com/mcp\n  source: https://dev.withnixo.com/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/nixo/authentication/nixo-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Forward Deployed Engineering
- Customer Context
- AI Agents
- Integration
- Workload Management
- Y Combinator
---
