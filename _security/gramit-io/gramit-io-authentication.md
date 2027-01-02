---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Gramit Authentication
name_suffix: Authentication
oauth_flows: []
overview: Gramit declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Gramit
provider_slug: gramit-io
scheme_count: 1
schemes:
- api: Gramit MCP Server
  bearer_methods:
  - header
  client_registration: https://mcp.gramit.io/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://mcp.gramit.io/oauth/authorize
      refreshUrl: https://mcp.gramit.io/oauth/token
      scopes:
        diagrams: Create, edit and read the boards you point the assistant to
      tokenUrl: https://mcp.gramit.io/oauth/token
  issuer: https://mcp.gramit.io
  name: oauth2
  pkce: S256
  revocation: https://mcp.gramit.io/oauth/revoke
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: gramit-io-authentication
source_filename: gramit-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://mcp.gramit.io/.well-known/oauth-authorization-server\ndocs: https://www.gramit.io/docs#mcp\nsummary: 'The only programmatic surface, the remote MCP server at https://mcp.gramit.io, uses OAuth 2.x authorization code with PKCE (S256), public clients (token_endpoint_auth_methods_supported: none), refresh tokens, dynamic client registration and token revocation, advertised via RFC 9728 protected-resource metadata and RFC 8414 authorization-server metadata. End users sign in to Gramit (email, Google or Microsoft) and choose Allow; the assistant never sees the password.'\nschemes:\n- name: oauth2\n  type: oauth2\n  api: Gramit MCP Server\n  flows:\n    authorizationCode:\n      authorizationUrl: https://mcp.gramit.io/oauth/authorize\n      tokenUrl: https://mcp.gramit.io/oauth/token\n      refreshUrl: https://mcp.gramit.io/oauth/token\n      scopes:\n        diagrams: Create, edit and read the boards you point the assistant\
  \ to\n  pkce: S256\n  client_registration: https://mcp.gramit.io/oauth/register\n  revocation: https://mcp.gramit.io/oauth/revoke\n  token_endpoint_auth_methods:\n  - none\n  bearer_methods:\n  - header\n  issuer: https://mcp.gramit.io\n"
source_yaml_url: https://artifacts.apis.io/gramit-io/authentication/gramit-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Diagramming
- Whiteboard
- MCP
- Artificial Intelligence
- Data Modeling
- Collaboration
- YAML
---
