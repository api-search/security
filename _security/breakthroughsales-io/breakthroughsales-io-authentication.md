---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Breakthrough Authentication
name_suffix: Authentication
oauth_flows: []
overview: Breakthrough declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Breakthrough
provider_slug: breakthroughsales-io
scheme_count: 1
schemes:
- applies_to: https://mcp.breakthroughsales.io/mcp
  bearer_methods:
  - header
  client_id: breakthrough-mcp
  evidence: https://mcp.breakthroughsales.io/.well-known/oauth-authorization-server (HTTP 200)
  flows:
    authorizationCode:
      authorizationUrl: https://auth.breakthroughsales.io/realms/breakthrough/protocol/openid-connect/auth
      scopes:
        email: Email address
        offline_access: Refresh tokens
        openid: OpenID Connect sign-in
        profile: Basic profile
      tokenUrl: https://auth.breakthroughsales.io/realms/breakthrough/protocol/openid-connect/token
  grant_types:
  - authorization_code
  - refresh_token
  name: BreakthroughOAuth
  pkce: S256
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: breakthroughsales-io-authentication
source_filename: breakthroughsales-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://www.breakthroughsales.io/mcp\n- https://mcp.breakthroughsales.io/.well-known/oauth-protected-resource/mcp\n- https://mcp.breakthroughsales.io/.well-known/oauth-authorization-server\ndocs: https://www.breakthroughsales.io/mcp\nsummary: The only public machine surface is the remote MCP connector, secured with OAuth 2.0 authorization code\n  + PKCE against a Keycloak realm. Each person signs in with their own Breakthrough account; access is scoped to\n  the company account.\nschemes:\n- name: BreakthroughOAuth\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://auth.breakthroughsales.io/realms/breakthrough/protocol/openid-connect/auth\n      tokenUrl: https://auth.breakthroughsales.io/realms/breakthrough/protocol/openid-connect/token\n      scopes:\n        openid: OpenID Connect sign-in\n        profile: Basic profile\n        email: Email address\n        offline_access: Refresh tokens\n\
  \  pkce: S256\n  grant_types:\n  - authorization_code\n  - refresh_token\n  token_endpoint_auth_methods:\n  - none\n  client_id: breakthrough-mcp\n  bearer_methods:\n  - header\n  applies_to: https://mcp.breakthroughsales.io/mcp\n  evidence: https://mcp.breakthroughsales.io/.well-known/oauth-authorization-server (HTTP 200)\n"
source_yaml_url: https://artifacts.apis.io/breakthroughsales-io/authentication/breakthroughsales-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Sales
- Sales Enablement
- Sales Playbooks
- Conversation Intelligence
- MCP
- Artificial Intelligence
- Revenue Operations
---
