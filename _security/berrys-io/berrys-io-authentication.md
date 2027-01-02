---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Berrys AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Berrys AI declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Berrys AI
provider_slug: berrys-io
scheme_count: 2
schemes:
- authorizationUrl: https://vlxqgusuqtsuzapfztnh.supabase.co/auth/v1/oauth/authorize
  authorization_server: https://vlxqgusuqtsuzapfztnh.supabase.co/auth/v1
  bearer_methods:
  - header
  flow: authorizationCode
  name: oauth2-authorization-code
  pkce:
  - S256
  - plain
  registration_endpoint: https://vlxqgusuqtsuzapfztnh.supabase.co/auth/v1/oauth/clients/register
  source: https://app.berrys.io/.well-known/oauth-protected-resource
  surface: MCP server https://app.berrys.io/api/mcp
  tokenUrl: https://vlxqgusuqtsuzapfztnh.supabase.co/auth/v1/oauth/token
  type: oauth2
- authorizationUrl: https://app.berrys.io/login
  flow: authorizationCode / service_auth
  grant_types:
  - authorization_code
  - client_credentials
  issuer: https://berrys.io
  name: berrys-agent-auth
  note: 'service_auth (recommended by auth.md): the account holder approves the agent connection in the Berrys app and the agent receives a scoped bearer token. Agent identity types advertised: anonymous, service_auth; credential types bearer_token, api_key.'
  revocationUrl: https://app.berrys.io/api/auth/revoke
  scopes:
  - mcp:read
  - mcp:write
  - poppy:read
  - poppy:write
  source: https://berrys.io/.well-known/oauth-authorization-server
  tokenUrl: https://app.berrys.io/api/auth/token
  token_endpoint_auth_methods:
  - client_secret_post
  - client_secret_basic
  type: oauth2
slug: berrys-io-authentication
source_filename: berrys-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://berrys.io/auth.md\n- https://berrys.io/.well-known/oauth-authorization-server\n- https://app.berrys.io/.well-known/oauth-protected-resource\ndocs: https://berrys.io/auth.md\nsummary: The Berrys MCP server (https://app.berrys.io/api/mcp) is an OAuth 2.0 protected resource. Clients discover\n  metadata via the well-known documents, register dynamically (RFC 7591) and obtain a scoped bearer token after\n  the account holder approves the connection; bearer tokens are sent in the Authorization header.\nschemes:\n- name: oauth2-authorization-code\n  type: oauth2\n  flow: authorizationCode\n  surface: MCP server https://app.berrys.io/api/mcp\n  authorization_server: https://vlxqgusuqtsuzapfztnh.supabase.co/auth/v1\n  authorizationUrl: https://vlxqgusuqtsuzapfztnh.supabase.co/auth/v1/oauth/authorize\n  tokenUrl: https://vlxqgusuqtsuzapfztnh.supabase.co/auth/v1/oauth/token\n  registration_endpoint: https://vlxqgusuqtsuzapfztnh.supabase.co/auth/v1/oauth/clients/register\n\
  \  pkce:\n  - S256\n  - plain\n  bearer_methods:\n  - header\n  source: https://app.berrys.io/.well-known/oauth-protected-resource\n- name: berrys-agent-auth\n  type: oauth2\n  flow: authorizationCode / service_auth\n  issuer: https://berrys.io\n  authorizationUrl: https://app.berrys.io/login\n  tokenUrl: https://app.berrys.io/api/auth/token\n  revocationUrl: https://app.berrys.io/api/auth/revoke\n  grant_types:\n  - authorization_code\n  - client_credentials\n  token_endpoint_auth_methods:\n  - client_secret_post\n  - client_secret_basic\n  scopes:\n  - mcp:read\n  - mcp:write\n  - poppy:read\n  - poppy:write\n  note: 'service_auth (recommended by auth.md): the account holder approves the agent connection in the Berrys app\n    and the agent receives a scoped bearer token. Agent identity types advertised: anonymous, service_auth; credential\n    types bearer_token, api_key.'\n  source: https://berrys.io/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/berrys-io/authentication/berrys-io-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Generative AI
- Image Generation
- Video Generation
- E-Commerce
- Marketing
- Creative Automation
- MCP
- Brand Management
---
