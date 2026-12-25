---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Foxstep Authentication
name_suffix: Authentication
oauth_flows: []
overview: Foxstep declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Foxstep
provider_slug: foxstep-io
scheme_count: 1
schemes:
- applies_to: https://app.foxstep.io/api/mcp
  bearer_methods:
  - header
  client_authentication: none
  dynamic_client_registration: https://app.foxstep.io/api/oauth/register
  evidence:
  - status: 200
    url: https://app.foxstep.io/.well-known/oauth-protected-resource
  - status: 200
    url: https://app.foxstep.io/.well-known/oauth-authorization-server
  flows:
    authorizationCode:
      authorizationUrl: https://app.foxstep.io/api/oauth/authorize
      refreshUrl: https://app.foxstep.io/api/oauth/token
      scopes:
      - guides:read
      - tasks:read
      - tasks:write
      - processes:read
      - processes:propose
      tokenUrl: https://app.foxstep.io/api/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  name: foxstep-oauth
  note: Endpoint URLs are read from the published discovery documents; none of the OAuth endpoints were called.
  pkce: S256
  revocation_endpoint: https://app.foxstep.io/api/oauth/revoke
  type: oauth2
slug: foxstep-io-authentication
source_filename: foxstep-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://foxstep.io/docs/use-in-claude-and-chatgpt\ndocs: https://foxstep.io/docs/use-in-claude-and-chatgpt\nsummary: Foxstep publishes no REST API. Its only network API surface is the Remote Cloud MCP server at https://app.foxstep.io/api/mcp, documented as \"Streamable HTTP ... with OAuth 2.1 (PKCE)\". The OAuth discovery documents (RFC 9728 protected-resource metadata and RFC 8414 authorization-server metadata on app.foxstep.io) confirm an authorization-code + refresh-token flow, PKCE S256, public clients (token_endpoint_auth_methods_supported none), dynamic client registration, and bearer tokens in the Authorization header. The local MCP servers (~/.foxstep/bin/foxstep-mcp, Rust foxstep-mcp) are stdio with no network listener and no network auth.\nschemes:\n- name: foxstep-oauth\n  type: oauth2\n  applies_to: https://app.foxstep.io/api/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.foxstep.io/api/oauth/authorize\n\
  \      tokenUrl: https://app.foxstep.io/api/oauth/token\n      refreshUrl: https://app.foxstep.io/api/oauth/token\n      scopes: [guides:read, tasks:read, tasks:write, processes:read, processes:propose]\n  pkce: S256\n  grant_types: [authorization_code, refresh_token]\n  client_authentication: none\n  dynamic_client_registration: https://app.foxstep.io/api/oauth/register\n  revocation_endpoint: https://app.foxstep.io/api/oauth/revoke\n  bearer_methods: [header]\n  evidence:\n  - url: https://app.foxstep.io/.well-known/oauth-protected-resource\n    status: 200\n  - url: https://app.foxstep.io/.well-known/oauth-authorization-server\n    status: 200\n  note: Endpoint URLs are read from the published discovery documents; none of the OAuth endpoints were called.\n"
source_yaml_url: https://artifacts.apis.io/foxstep-io/authentication/foxstep-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- SOPs
- Step-by-Step Guides
- Documentation
- Process Documentation
- AI Agents
- MCP
- macOS
- Knowledge Management
---
