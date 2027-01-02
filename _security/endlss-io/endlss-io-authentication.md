---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Endlss Authentication
name_suffix: Authentication
oauth_flows: []
overview: Endlss declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Endlss
provider_slug: endlss-io
scheme_count: 1
schemes:
- bearer_methods:
  - header
  flows:
    authorizationCode:
      authorizationUrl: https://api.endlss.io/oauth/authorize/
      pkce: S256
      refreshUrl: https://api.endlss.io/oauth/token/
      tokenUrl: https://api.endlss.io/oauth/token/
  introspection_endpoint: https://api.endlss.io/oauth/introspect/
  name: oauth2
  registration_endpoint: https://api.endlss.io/oauth/register/
  revocation_endpoint: https://api.endlss.io/oauth/revoke/
  scopes_ref: scopes/endlss-io-scopes.yml
  surface: https://mcp.endlss.io/mcp
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
slug: endlss-io-authentication
source_filename: endlss-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://mcp.endlss.io/.well-known/oauth-protected-resource\n- https://api.endlss.io/.well-known/oauth-authorization-server\n- https://help.brand.endlss.io/en/articles/15525198-how-to-connect-an-ai-assistant-to-endlss\ndocs: https://help.brand.endlss.io/en/articles/15525198-how-to-connect-an-ai-assistant-to-endlss\nschemes:\n- name: oauth2\n  type: oauth2\n  surface: https://mcp.endlss.io/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://api.endlss.io/oauth/authorize/\n      tokenUrl: https://api.endlss.io/oauth/token/\n      refreshUrl: https://api.endlss.io/oauth/token/\n      pkce: S256\n  introspection_endpoint: https://api.endlss.io/oauth/introspect/\n  revocation_endpoint: https://api.endlss.io/oauth/revoke/\n  registration_endpoint: https://api.endlss.io/oauth/register/\n  token_endpoint_auth_methods:\n  - client_secret_basic\n  - client_secret_post\n  - none\n  bearer_methods:\n  - header\n  scopes_ref:\
  \ scopes/endlss-io-scopes.yml\nsummary: The Endlss MCP server is protected by OAuth 2.0 (authorization code + PKCE S256, refresh tokens, RFC 7591 dynamic client registration) with api.endlss.io as the authorization server, advertised through RFC 9728 protected-resource metadata and RFC 8414 server metadata. Unauthenticated calls get 401 with a WWW-Authenticate Bearer challenge pointing at the resource metadata. Users revoke access under Connected Apps in Endlss.\n"
source_yaml_url: https://artifacts.apis.io/endlss-io/authentication/endlss-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Influencer Marketing
- Affiliate Marketing
- Creator Economy
- Shopify
- E-Commerce
- MCP
- OAuth
---
