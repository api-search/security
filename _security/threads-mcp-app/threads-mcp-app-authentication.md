---
anonymous_access: false
api_key_in: []
api_specs:
- filename: threads-mcp-app-authorization-api-openapi.yml
  format: yaml
  label: Threads MCP Authorization API
  slug: threads-mcp-app-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threads-mcp-app/openapi/threads-mcp-app-authorization-api-openapi.yml
- filename: threads-mcp-app-discovery-api-openapi.yml
  format: yaml
  label: Threads MCP Discovery API
  slug: threads-mcp-app-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threads-mcp-app/openapi/threads-mcp-app-discovery-api-openapi.yml
- filename: threads-mcp-app-mcp-api-openapi.yml
  format: yaml
  label: Threads MCP MCP API
  slug: threads-mcp-app-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threads-mcp-app/openapi/threads-mcp-app-mcp-api-openapi.yml
auth_types: []
description: OAuth 2.1 authorization code flow with PKCE
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Threads MCP Authentication
name_suffix: Authentication
oauth_flows: []
overview: Threads MCP declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Threads MCP
provider_slug: threads-mcp-app
scheme_count: 1
schemes:
- authorize_url: https://xcrbqlttioslgdggfdit.supabase.co/auth/v1/oauth/authorize
  evidence: This service uses **standard OAuth 2.1** (authorization code + PKCE, with dynamic client registration) as described by the MCP authorization spec.
  flows:
  - authorization_code
  - refresh_token
  how_to_obtain: Register dynamically at the registration_endpoint, then send the user to the authorization_endpoint with PKCE to obtain an authorization code, exchange it at the token_endpoint for an access token.
  name: OAuth 2.1
  scopes:
  - openid
  - profile
  - email
  - offline_access
  type: oauth2
slug: threads-mcp-app-authentication
source_filename: threads-mcp-app-authentication.yml
source_heading: Authentication Profile
source_url: https://threads-mcp.app/.well-known/oauth-protected-resource/mcp
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://threads-mcp.app/.well-known/oauth-protected-resource/mcp\nsources:\n- https://threads-mcp.app/.well-known/oauth-protected-resource/mcp\n- https://threads-mcp.app/auth.md\n- https://threads-mcp.app/.well-known/oauth-authorization-server\ndescription: OAuth 2.1 authorization code flow with PKCE\nschemes:\n- type: oauth2\n  name: OAuth 2.1\n  evidence: This service uses **standard OAuth 2.1** (authorization code + PKCE, with dynamic client registration) as described by the MCP authorization\n    spec.\n  flows:\n  - authorization_code\n  - refresh_token\n  authorize_url: https://xcrbqlttioslgdggfdit.supabase.co/auth/v1/oauth/authorize\n  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n  how_to_obtain: Register dynamically at the registration_endpoint, then send the user to the authorization_endpoint with PKCE to obtain an authorization\n    code, exchange it\
  \ at the token_endpoint for an access token.\nnote: Access tokens are sent as Bearer tokens in the HTTP Authorization header.\ndocs: https://threads-mcp.app/.well-known/oauth-protected-resource/mcp\n"
source_yaml_url: https://artifacts.apis.io/threads-mcp-app/authentication/threads-mcp-app-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Threads
- MCP
- Artificial Intelligence
- Connector
---
