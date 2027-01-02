---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Tributi Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tributi declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Tributi
provider_slug: tributi
scheme_count: 1
schemes:
- applies_to: https://mcp.tributi.com/mcp
  bearer_methods_supported:
  - header
  evidence:
  - status: 200
    url: https://mcp.tributi.com/.well-known/oauth-protected-resource
  - status: 200
    url: https://mcp.tributi.com/.well-known/oauth-authorization-server
  - status: 200
    url: https://auth.tributi.com/.well-known/openid-configuration
  flows:
    authorizationCode:
      authorizationUrl: https://mcp.tributi.com/authorize
      pkce: S256
      refresh: true
      scopes:
      - openid
      - profile
      - email
      - offline_access
  issuer: https://auth.tributi.com/
  jwks_uri: https://auth.tributi.com/.well-known/jwks.json
  name: tributi-mcp-oauth
  token_endpoint_auth_methods_supported:
  - client_secret_post
  - client_secret_basic
  - none
  type: oauth2
slug: tributi-authentication
source_filename: tributi-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://mcp.tributi.com/.well-known/oauth-authorization-server\ndocs: https://www.tributi.com/hazlo-conversando\nsummary: >-\n  Tributi publishes no REST API contract. Its one documented machine surface, the remote MCP connector\n  at https://mcp.tributi.com/mcp, is protected by OAuth 2.x bearer tokens (RFC 9728 protected-resource\n  metadata + RFC 8414 authorization-server metadata, authorization code with PKCE S256, refresh tokens,\n  dynamic client identification via client ID metadata documents). The issuer is auth.tributi.com.\n  Anonymous calls return 401 with a WWW-Authenticate resource_metadata pointer.\nschemes:\n- name: tributi-mcp-oauth\n  type: oauth2\n  applies_to: https://mcp.tributi.com/mcp\n  bearer_methods_supported:\n  - header\n  flows:\n    authorizationCode:\n      authorizationUrl: https://mcp.tributi.com/authorize\n      pkce: S256\n      refresh: true\n      scopes:\n      - openid\n      - profile\n \
  \     - email\n      - offline_access\n  issuer: https://auth.tributi.com/\n  jwks_uri: https://auth.tributi.com/.well-known/jwks.json\n  token_endpoint_auth_methods_supported:\n  - client_secret_post\n  - client_secret_basic\n  - none\n  evidence:\n  - url: https://mcp.tributi.com/.well-known/oauth-protected-resource\n    status: 200\n  - url: https://mcp.tributi.com/.well-known/oauth-authorization-server\n    status: 200\n  - url: https://auth.tributi.com/.well-known/openid-configuration\n    status: 200\n"
source_yaml_url: https://artifacts.apis.io/tributi/authentication/tributi-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Tax
- Tax Filing
- Personal Finance
- Colombia
- Fintech
- MCP
- AI Agents
---
