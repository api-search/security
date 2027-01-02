---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: AutoCEO Authentication
name_suffix: Authentication
oauth_flows: []
overview: AutoCEO declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: AutoCEO
provider_slug: autoceo-io
scheme_count: 1
schemes:
- bearer_methods:
  - header
  flows:
    authorizationCode:
      authorizationUrl: https://autoceo.io/mcp/oauth/authorize
      refreshUrl: https://autoceo.io/mcp/oauth/token
      scopes:
        autoceo.mcp: Access the AutoCEO MCP tools for the chosen workspace
        offline_access: Refresh tokens
      tokenUrl: https://autoceo.io/mcp/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://autoceo.io
  name: oauth2
  note: Scope descriptions are ours; the metadata publishes scope names only.
  pkce:
  - S256
  registration_endpoint: https://autoceo.io/mcp/oauth/register
  revocation_endpoint: https://autoceo.io/mcp/oauth/revoke
  scheme: bearer
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  type: oauth2
slug: autoceo-io-authentication
source_filename: autoceo-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: AutoCEO authentication\ngenerated: '2026-12-24'\nmethod: probed\nsource:\n- https://autoceo.io/.well-known/oauth-authorization-server\n- https://autoceo.io/.well-known/oauth-protected-resource\n- https://autoceo.io/connect\ndocs: https://autoceo.io/connect\nsummary: The AutoCEO MCP server (https://autoceo.io/mcp) is an OAuth 2.0 protected resource. Clients discover the authorization server through RFC 9728 protected-resource metadata, may register dynamically, and use the authorization-code grant with PKCE S256; tokens are sent as bearer tokens in the Authorization header. Users sign in to AutoCEO and choose the workspace during the connection flow.\nschemes:\n- name: oauth2\n  type: oauth2\n  scheme: bearer\n  bearer_methods:\n  - header\n  flows:\n    authorizationCode:\n      authorizationUrl: https://autoceo.io/mcp/oauth/authorize\n      tokenUrl: https://autoceo.io/mcp/oauth/token\n      refreshUrl: https://autoceo.io/mcp/oauth/token\n      scopes:\n        autoceo.mcp:\
  \ Access the AutoCEO MCP tools for the chosen workspace\n        offline_access: Refresh tokens\n  issuer: https://autoceo.io\n  registration_endpoint: https://autoceo.io/mcp/oauth/register\n  revocation_endpoint: https://autoceo.io/mcp/oauth/revoke\n  pkce:\n  - S256\n  grant_types:\n  - authorization_code\n  - refresh_token\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_post\n  - client_secret_basic\n  note: Scope descriptions are ours; the metadata publishes scope names only.\n"
source_yaml_url: https://artifacts.apis.io/autoceo-io/authentication/autoceo-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI Agents
- Small Business
- Business Automation
- CRM
- MCP
- Marketing
- Booking
- Invoicing
---
