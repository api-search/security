---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Content Camel Authentication
name_suffix: Authentication
oauth_flows: []
overview: Content Camel declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Content Camel
provider_slug: contentcamel-io
scheme_count: 1
schemes:
- bearer_methods:
  - header
  client_id_metadata_document_supported: true
  flows:
    authorizationCode:
      authorizationUrl: https://mcp.contentcamel.io/oauth/authorize
      refreshUrl: https://mcp.contentcamel.io/oauth/token
      scopes:
        analytics:read: lets the assistant see team and content performance. Admins only.
        content:read: lets the assistant search and read your content library.
        email: Email claim scope (listed in scopes_supported; not described on the help page).
        engagement:read: lets the assistant see who opened the links you shared.
        openid: OpenID Connect sign-in scope (listed in scopes_supported; not described on the help page).
        sites:write: lets the assistant create prospect sites and share links for you.
      tokenUrl: https://mcp.contentcamel.io/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  pkce: S256
  registration_endpoint: https://mcp.contentcamel.io/oauth/register
  revocation_endpoint: https://mcp.contentcamel.io/oauth/revoke
  surface: MCP server https://mcp.contentcamel.io/mcp
  token_endpoint_auth_methods:
  - none
  token_lifetimes: An access token lasts 1 hour and a refresh token lasts 30 days.
  token_lifetimes_source: https://www.contentcamel.io/privacy/
  type: oauth2
  userinfo_endpoint: https://mcp.contentcamel.io/oauth/userinfo
slug: contentcamel-io-authentication
source_filename: contentcamel-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://mcp.contentcamel.io/.well-known/oauth-authorization-server\n- https://mcp.contentcamel.io/.well-known/oauth-protected-resource\n- https://www.contentcamel.io/help/ai-assistants/\n- https://www.contentcamel.io/privacy/\ndocs: https://www.contentcamel.io/help/ai-assistants/\nsummary: The documented machine surface is the remote MCP server, authenticated with OAuth 2.1-style authorization\n  code + PKCE against mcp.contentcamel.io; every action runs as the signed-in user with their own permissions. The\n  Enterprise REST API is listed on the pricing page but its authentication is not publicly documented.\nschemes:\n- type: oauth2\n  surface: MCP server https://mcp.contentcamel.io/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://mcp.contentcamel.io/oauth/authorize\n      tokenUrl: https://mcp.contentcamel.io/oauth/token\n      refreshUrl: https://mcp.contentcamel.io/oauth/token\n      scopes:\n\
  \        content:read: lets the assistant search and read your content library.\n        sites:write: lets the assistant create prospect sites and share links for you.\n        engagement:read: lets the assistant see who opened the links you shared.\n        analytics:read: lets the assistant see team and content performance. Admins only.\n        openid: OpenID Connect sign-in scope (listed in scopes_supported; not described on the help page).\n        email: Email claim scope (listed in scopes_supported; not described on the help page).\n  pkce: S256\n  grant_types:\n  - authorization_code\n  - refresh_token\n  token_endpoint_auth_methods:\n  - none\n  registration_endpoint: https://mcp.contentcamel.io/oauth/register\n  revocation_endpoint: https://mcp.contentcamel.io/oauth/revoke\n  userinfo_endpoint: https://mcp.contentcamel.io/oauth/userinfo\n  client_id_metadata_document_supported: true\n  bearer_methods:\n  - header\n  token_lifetimes: An access token lasts 1 hour and a refresh\
  \ token lasts 30 days.\n  token_lifetimes_source: https://www.contentcamel.io/privacy/\n"
source_yaml_url: https://artifacts.apis.io/contentcamel-io/authentication/contentcamel-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Sales Enablement
- Content Management
- Sales Content
- MCP
- Marketing
- CRM Integration
- AI Assistant
---
