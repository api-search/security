---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Evenworth Authentication
name_suffix: Authentication
oauth_flows: []
overview: Evenworth declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Evenworth
provider_slug: evenworth-io
scheme_count: 1
schemes:
- applies_to: https://app.evenworth.io/mcp
  authorization_server_metadata: https://app.evenworth.io/.well-known/oauth-authorization-server
  bearer_methods:
  - header
  description: The MCP client opens the Evenworth consent page; the user signs in over OAuth and chooses which entities the assistant may read. Credentials are never pasted into a client config.
  dynamic_client_registration: https://app.evenworth.io/register
  flows:
    authorizationCode:
      authorizationUrl: https://app.evenworth.io/authorize
      pkce: S256
      refresh: true
      scopes:
        mcp: Access to the Evenworth MCP server
      tokenUrl: https://app.evenworth.io/token
  issuer: https://app.evenworth.io
  name: mcpOAuth
  protected_resource_metadata: https://app.evenworth.io/.well-known/oauth-protected-resource
  revocation: Each assistant connection is revocable anytime under Entity -> Connected assistants (README says Workspace -> AI assistants); tokens are hashed.
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  type: oauth2
slug: evenworth-io-authentication
source_filename: evenworth-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://app.evenworth.io/.well-known/oauth-protected-resource\ndocs: https://evenworth.io/mcp\nschemes:\n- name: mcpOAuth\n  type: oauth2\n  applies_to: https://app.evenworth.io/mcp\n  description: The MCP client opens the Evenworth consent page; the user signs in over OAuth and chooses which entities the assistant may read. Credentials are never pasted into a client config.\n  protected_resource_metadata: https://app.evenworth.io/.well-known/oauth-protected-resource\n  authorization_server_metadata: https://app.evenworth.io/.well-known/oauth-authorization-server\n  issuer: https://app.evenworth.io\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.evenworth.io/authorize\n      tokenUrl: https://app.evenworth.io/token\n      pkce: S256\n      refresh: true\n      scopes:\n        mcp: Access to the Evenworth MCP server\n  dynamic_client_registration: https://app.evenworth.io/register\n  token_endpoint_auth_methods:\
  \ [none, client_secret_post]\n  bearer_methods: [header]\n  revocation: Each assistant connection is revocable anytime under Entity -> Connected assistants (README says Workspace -> AI assistants); tokens are hashed.\nprobe_status:\n  https://app.evenworth.io/.well-known/oauth-protected-resource: 200\n  https://app.evenworth.io/.well-known/oauth-authorization-server: 200\nnote: Authorization, token and registration endpoints are recorded from the published metadata only; they were not called.\n"
source_yaml_url: https://artifacts.apis.io/evenworth-io/authentication/evenworth-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Personal Finance
- Net Worth
- Wealth Tracking
- Fintech
- MCP
- AI Agents
- Read Only
---
