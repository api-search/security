---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Second Brain Authentication
name_suffix: Authentication
oauth_flows: []
overview: Second Brain declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Second Brain
provider_slug: getsecondbrain-io
scheme_count: 1
schemes:
- authorization_url: https://app.getsecondbrain.io/authorize
  bearer_methods:
  - header
  evidence: https://app.getsecondbrain.io/.well-known/oauth-authorization-server
  flow: authorizationCode
  issuer: https://app.getsecondbrain.io
  name: oauth2
  note: Endpoints are read from the published metadata document; none were called.
  pkce:
  - S256
  registration_url: https://app.getsecondbrain.io/oauth/register
  scopes:
  - notes:read
  - notes:write
  - offline_access
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  - private_key_jwt
  token_url: https://app.getsecondbrain.io/oauth/token
  type: oauth2
slug: getsecondbrain-io-authentication
source_filename: getsecondbrain-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://mcp.getsecondbrain.io/.well-known/oauth-protected-resource/mcp\n- https://app.getsecondbrain.io/.well-known/oauth-authorization-server\n- https://mcp.getsecondbrain.io/mcp\nsummary: The public surface is a remote MCP server at https://mcp.getsecondbrain.io/mcp protected by OAuth 2.0 (Bearer\n  tokens in the Authorization header). The authorization server is app.getsecondbrain.io, which supports the authorization-code\n  grant with PKCE S256, refresh tokens, dynamic client registration and client ID metadata documents. End users\n  sign in with Google and choose a workspace and read or read-and-write access on a consent page.\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  issuer: https://app.getsecondbrain.io\n  authorization_url: https://app.getsecondbrain.io/authorize\n  token_url: https://app.getsecondbrain.io/oauth/token\n  registration_url: https://app.getsecondbrain.io/oauth/register\n\
  \  pkce:\n  - S256\n  token_endpoint_auth_methods:\n  - client_secret_basic\n  - client_secret_post\n  - none\n  - private_key_jwt\n  bearer_methods:\n  - header\n  scopes:\n  - notes:read\n  - notes:write\n  - offline_access\n  evidence: https://app.getsecondbrain.io/.well-known/oauth-authorization-server\n  note: Endpoints are read from the published metadata document; none were called.\ndocs: https://getsecondbrain.io/llms.txt\n"
source_yaml_url: https://artifacts.apis.io/getsecondbrain-io/authentication/getsecondbrain-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- MCP
- AI Memory
- Notes
- Knowledge Management
- Open Source
---
