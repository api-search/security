---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Pushrank Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pushrank declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Pushrank
provider_slug: pushrank-io
scheme_count: 2
schemes:
- authorization_server_metadata: https://app.pushrank.io/.well-known/oauth-authorization-server
  description: MCP clients (Claude, ChatGPT...) connect through OAuth. An unauthenticated call to the endpoint returns 401 with a WWW-Authenticate header pointing at the resource metadata, which names the authorization server and the supported scopes. The client registers itself through dynamic client registration (registration_endpoint) as a public client, without a secret, then uses the authorization code flow with PKCE (S256) and the resource parameter set to the MCP endpoint.
  flows:
    authorizationCode:
      dynamic_client_registration: true
      pkce: S256
      public_client: true
  header: 'Authorization: Bearer <token>'
  name: oauth2
  resource_metadata: https://ai.pushrank.io/.well-known/oauth-protected-resource/mcp
  token_lifetimes:
    access_token: 1 h
    refresh_token: 30 days (when offline_access is requested)
  type: oauth2
- description: For a script or a client without OAuth, a bearer token created from the "API / manual" tab. A manual token carries the mcp:projects:read and mcp:actions:read scopes by default; write scopes can be ticked on the key. It never expires and can be revoked at any time; revocation is immediate.
  header: 'Authorization: Bearer <token>'
  name: manual-bearer-token
  scheme: bearer
  token_prefix_example: pushrank_mcp_
  type: http
slug: pushrank-io-authentication
source_filename: pushrank-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://app.pushrank.io/en/docs/mcp\ndocs: https://app.pushrank.io/en/docs/mcp\nnote: No REST OpenAPI is published; the only API surface is the remote MCP server at https://ai.pushrank.io/mcp. Profile read from the provider's API & MCP documentation.\nschemes:\n- name: oauth2\n  type: oauth2\n  description: MCP clients (Claude, ChatGPT...) connect through OAuth. An unauthenticated call to the endpoint returns 401 with a WWW-Authenticate header pointing at the resource metadata, which names the authorization server and the supported scopes. The client registers itself through dynamic client registration (registration_endpoint) as a public client, without a secret, then uses the authorization code flow with PKCE (S256) and the resource parameter set to the MCP endpoint.\n  flows:\n    authorizationCode:\n      pkce: S256\n      dynamic_client_registration: true\n      public_client: true\n  resource_metadata: https://ai.pushrank.io/.well-known/oauth-protected-resource/mcp\n\
  \  authorization_server_metadata: https://app.pushrank.io/.well-known/oauth-authorization-server\n  token_lifetimes:\n    access_token: 1 h\n    refresh_token: 30 days (when offline_access is requested)\n  header: 'Authorization: Bearer <token>'\n- name: manual-bearer-token\n  type: http\n  scheme: bearer\n  description: For a script or a client without OAuth, a bearer token created from the \"API / manual\" tab. A manual token carries the mcp:projects:read and mcp:actions:read scopes by default; write scopes can be ticked on the key. It never expires and can be revoked at any time; revocation is immediate.\n  token_prefix_example: pushrank_mcp_\n  header: 'Authorization: Bearer <token>'\n"
source_yaml_url: https://artifacts.apis.io/pushrank-io/authentication/pushrank-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- SEO
- AI Visibility
- Content Marketing
- Rank Tracking
- Keyword Research
- MCP
---
