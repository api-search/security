---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Bunzy Authentication
name_suffix: Authentication
oauth_flows: []
overview: Bunzy declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Bunzy
provider_slug: bunzy-io
scheme_count: 1
schemes:
- authorization_endpoint: https://mcp.bunzy.io/authorize
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://mcp.bunzy.io/
  metadata: https://mcp.bunzy.io/.well-known/oauth-authorization-server
  name: bunzyOAuth
  note: For ChatGPT, the docs say a client ID and secret can be created in the Bunzy app under Developer -> MCP -> ChatGPT -> Advanced.
  pkce:
  - S256
  registration_endpoint: https://mcp.bunzy.io/register
  revocation_endpoint: https://mcp.bunzy.io/revoke
  scopes:
  - articles:read
  - articles:write
  - articles:publish
  - seo:read
  - seo:write
  - keywords:read
  - keywords:write
  surface: https://mcp.bunzy.io/mcp
  token_endpoint: https://mcp.bunzy.io/token
  token_endpoint_auth_methods:
  - client_secret_post
  - none
  type: oauth2
slug: bunzy-io-authentication
source_filename: bunzy-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://bunzy.io/docs/mcp\ndocs: https://bunzy.io/docs/mcp\nsummary: The Bunzy MCP server uses OAuth 2.x authorization code with PKCE (S256), dynamic client registration, refresh tokens and token revocation; users sign in with their Bunzy account and there is no API key. Access renews automatically; after 90 days without use the user signs in again.\nschemes:\n- name: bunzyOAuth\n  type: oauth2\n  surface: https://mcp.bunzy.io/mcp\n  issuer: https://mcp.bunzy.io/\n  authorization_endpoint: https://mcp.bunzy.io/authorize\n  token_endpoint: https://mcp.bunzy.io/token\n  revocation_endpoint: https://mcp.bunzy.io/revoke\n  registration_endpoint: https://mcp.bunzy.io/register\n  grant_types:\n  - authorization_code\n  - refresh_token\n  pkce:\n  - S256\n  token_endpoint_auth_methods:\n  - client_secret_post\n  - none\n  scopes:\n  - articles:read\n  - articles:write\n  - articles:publish\n  - seo:read\n  - seo:write\n  - keywords:read\n\
  \  - keywords:write\n  metadata: https://mcp.bunzy.io/.well-known/oauth-authorization-server\n  note: For ChatGPT, the docs say a client ID and secret can be created in the Bunzy app under Developer -> MCP -> ChatGPT -> Advanced.\n"
source_yaml_url: https://artifacts.apis.io/bunzy-io/authentication/bunzy-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- SEO
- Content Marketing
- Artificial Intelligence
- MCP
- Blogging
- Keyword Research
- Publishing
---
