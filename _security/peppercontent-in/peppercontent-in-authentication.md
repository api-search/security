---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Pepper Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pepper declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Pepper
provider_slug: peppercontent-in
scheme_count: 1
schemes:
- authorization_url: https://hub.peppercontent.io/platform/oauth/authorize
  bearer_methods:
  - header
  evidence: https://hub.peppercontent.io/.well-known/oauth-authorization-server (HTTP 200)
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://hub.peppercontent.io/platform
  jwks_uri: https://hub.peppercontent.io/platform/oauth/jwks
  name: pepper-mcp-oauth
  pkce: S256
  registration_url: https://hub.peppercontent.io/platform/oauth/register
  revocation_url: https://hub.peppercontent.io/platform/oauth/revoke
  scopes:
  - read
  - write
  token_endpoint_auth_methods:
  - none
  token_url: https://hub.peppercontent.io/platform/oauth/token
  type: oauth2
slug: peppercontent-in-authentication
source_filename: peppercontent-in-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://platform.pepper.inc/help/integrations/connect-claude-mcp\ndocs: https://platform.pepper.inc/help/integrations/connect-claude-mcp\nsummary: Pepper publishes no REST API. Its one machine surface, the remote MCP server at https://hub.peppercontent.io/mcp,\n  is protected by OAuth 2.0 (authorization code + PKCE S256, public clients, dynamic client registration) advertised\n  via RFC 9728 protected-resource metadata and RFC 8414 authorization-server metadata; end users sign in with a\n  one-time code emailed to their work address.\nschemes:\n- name: pepper-mcp-oauth\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  issuer: https://hub.peppercontent.io/platform\n  authorization_url: https://hub.peppercontent.io/platform/oauth/authorize\n  token_url: https://hub.peppercontent.io/platform/oauth/token\n  registration_url: https://hub.peppercontent.io/platform/oauth/register\n  revocation_url: https://hub.peppercontent.io/platform/oauth/revoke\n\
  \  jwks_uri: https://hub.peppercontent.io/platform/oauth/jwks\n  token_endpoint_auth_methods:\n  - none\n  grant_types:\n  - authorization_code\n  - refresh_token\n  scopes:\n  - read\n  - write\n  bearer_methods:\n  - header\n  evidence: https://hub.peppercontent.io/.well-known/oauth-authorization-server (HTTP 200)\n"
source_yaml_url: https://artifacts.apis.io/peppercontent-in/authentication/peppercontent-in-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Content Marketing
- SEO
- Generative Engine Optimization
- AI Search
- Marketing Analytics
- MCP
---
