---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Terrakotta Authentication
name_suffix: Authentication
oauth_flows: []
overview: Terrakotta declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Terrakotta
provider_slug: terrakotta
scheme_count: 1
schemes:
- applies_to: https://api.terrakotta.ai/mcp
  bearer_methods:
  - header
  flows:
    authorizationCode:
      authorizationUrl: https://api.terrakotta.ai/authorize
      refreshUrl: https://api.terrakotta.ai/token
      scopes:
        mcp:read: MCP read access
        mcp:tools: MCP tool access
      tokenUrl: https://api.terrakotta.ai/token
  name: oauth2
  pkce: S256
  registration_endpoint: https://api.terrakotta.ai/register
  revocation_endpoint: https://api.terrakotta.ai/revoke
  token_endpoint_auth_methods:
  - client_secret_post
  - client_secret_basic
  type: oauth2
slug: terrakotta-authentication
source_filename: terrakotta-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://api.terrakotta.ai/.well-known/oauth-protected-resource\n- https://api.terrakotta.ai/.well-known/oauth-authorization-server\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://api.terrakotta.ai/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://api.terrakotta.ai/authorize\n      tokenUrl: https://api.terrakotta.ai/token\n      refreshUrl: https://api.terrakotta.ai/token\n      scopes:\n        mcp:tools: MCP tool access\n        mcp:read: MCP read access\n  pkce: S256\n  token_endpoint_auth_methods: [client_secret_post, client_secret_basic]\n  revocation_endpoint: https://api.terrakotta.ai/revoke\n  registration_endpoint: https://api.terrakotta.ai/register\n  bearer_methods: [header]\nsummary: The only machine surface is the MCP server, protected by OAuth 2.0 authorization code with PKCE (S256) and refresh tokens, with RFC 7591 dynamic client registration and RFC 7009 revocation advertised\
  \ in RFC 8414 metadata; RFC 9728 protected-resource metadata names the authorization server. No API-key scheme or public REST API is documented.\ndocs: https://www.terrakotta.ai/pricing\n"
source_yaml_url: https://artifacts.apis.io/terrakotta/authentication/terrakotta-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Commercial Real Estate
- Prospecting
- Skip Tracing
- Power Dialer
- Artificial Intelligence
- MCP
- Sales
---
