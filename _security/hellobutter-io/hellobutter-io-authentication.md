---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Butter Authentication
name_suffix: Authentication
oauth_flows: []
overview: Butter declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Butter
provider_slug: hellobutter-io
scheme_count: 1
schemes:
- applies_to: https://mcp.hellobutter.io/mcp
  authorization_endpoint: https://mcp.hellobutter.io/authorize
  bearer_methods:
  - header
  dynamic_client_registration: true
  flows:
  - authorization_code
  - refresh_token
  issuer: https://mcp.hellobutter.io
  metadata: https://mcp.hellobutter.io/.well-known/oauth-authorization-server
  name: Butter OAuth
  pkce:
  - S256
  protected_resource_metadata: https://mcp.hellobutter.io/.well-known/oauth-protected-resource
  registration_endpoint: https://mcp.hellobutter.io/register
  scopes:
  - mcp:read
  - mcp:write
  token_endpoint: https://mcp.hellobutter.io/token
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
slug: hellobutter-io-authentication
source_filename: hellobutter-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://help.hellobutter.io/integrations/connect-ai-tools/index.md\ndocs: https://help.hellobutter.io/integrations/connect-ai-tools/index.md\nsummary: The hosted MCP server uses OAuth 2.1 (authorization code + PKCE S256) with dynamic client registration; users sign in with their normal Butter login. \"No API key.\" Tools that only accept an API key or fixed token cannot connect.\nschemes:\n- name: Butter OAuth\n  type: oauth2\n  flows: [authorization_code, refresh_token]\n  issuer: https://mcp.hellobutter.io\n  authorization_endpoint: https://mcp.hellobutter.io/authorize\n  token_endpoint: https://mcp.hellobutter.io/token\n  registration_endpoint: https://mcp.hellobutter.io/register\n  dynamic_client_registration: true\n  pkce: [S256]\n  token_endpoint_auth_methods: [client_secret_basic, client_secret_post, none]\n  bearer_methods: [header]\n  scopes: [mcp:read, mcp:write]\n  metadata: https://mcp.hellobutter.io/.well-known/oauth-authorization-server\n\
  \  protected_resource_metadata: https://mcp.hellobutter.io/.well-known/oauth-protected-resource\n  applies_to: https://mcp.hellobutter.io/mcp\n"
source_yaml_url: https://artifacts.apis.io/hellobutter-io/authentication/hellobutter-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Social Media
- Video
- Content Automation
- Short-Form Video
- MCP
- Marketing
---
