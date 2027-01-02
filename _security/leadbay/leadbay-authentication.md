---
anonymous_access: false
api_key_in: []
api_specs:
- filename: leadbay-openapi-generated.yml
  format: yaml
  label: Leadbay API
  slug: leadbay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadbay/openapi/_ae-authored/leadbay-openapi-generated.yml
auth_types: []
description: Leadbay uses a single OAuth 2.1 Authorization Code flow with PKCE for client authentication.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Leadbay Authentication
name_suffix: Authentication
oauth_flows: []
overview: Leadbay declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Leadbay
provider_slug: leadbay
scheme_count: 2
schemes:
- authorize_url: https://api.mazemind.ai/oauth/authorize
  evidence: 'There is one way in: **the person you act for signs in to Leadbay in their browser**, through standard OAuth 2.1 (authorization code with PKCE S256).'
  flows:
  - authorization_code
  how_to_obtain: User signs in via their browser to Leadbay (Google, Microsoft, GitHub, or email code) and is redirected back with an authorization code.
  name: OAuth 2.1 Authorization Code with PKCE
  scopes:
  - mazemind
  type: oauth2
- evidence: 'Send it on every MCP request (`initialize`, `tools/list`, `tools/call`):


    ```http

    POST /mcp

    Host: mcp.madmax.leadbay.app

    Authorization: Bearer <access_token>

    ```'
  header: Authorization
  how_to_obtain: Obtain the access token via the OAuth 2.1 Authorization Code flow with PKCE.
  location: header
  name: Bearer token in Authorization header
  scopes:
  - mazemind
  token_url: https://api.mazemind.ai/oauth/token
  type: http-bearer
slug: leadbay-authentication
source_filename: leadbay-authentication.yml
source_heading: Authentication Profile
source_url: https://mcp.madmax.leadbay.app/.well-known/oauth-protected-resource/mcp
source_yaml: "generated: '2026-12-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://mcp.madmax.leadbay.app/.well-known/oauth-protected-resource/mcp\nsources:\n- https://mcp.madmax.leadbay.app/.well-known/oauth-protected-resource/mcp\n- https://leadbay.ai/auth.md\ndescription: Leadbay uses a single OAuth 2.1 Authorization Code flow with PKCE for client authentication.\nschemes:\n- type: oauth2\n  name: OAuth 2.1 Authorization Code with PKCE\n  evidence: 'There is one way in: **the person you act for signs in to Leadbay in their browser**, through standard OAuth 2.1 (authorization code\n    with PKCE S256).'\n  flows:\n  - authorization_code\n  authorize_url: https://api.mazemind.ai/oauth/authorize\n  scopes:\n  - mazemind\n  how_to_obtain: User signs in via their browser to Leadbay (Google, Microsoft, GitHub, or email code) and is redirected back with an authorization\n    code.\n- type: http-bearer\n  name: Bearer token in Authorization header\n  evidence:\
  \ 'Send it on every MCP request (`initialize`, `tools/list`, `tools/call`):\n\n\n    ```http\n\n    POST /mcp\n\n    Host: mcp.madmax.leadbay.app\n\n    Authorization: Bearer <access_token>\n\n    ```'\n  location: header\n  header: Authorization\n  token_url: https://api.mazemind.ai/oauth/token\n  scopes:\n  - mazemind\n  how_to_obtain: Obtain the access token via the OAuth 2.1 Authorization Code flow with PKCE.\ndocs: https://mcp.madmax.leadbay.app/.well-known/oauth-protected-resource/mcp\n"
source_yaml_url: https://artifacts.apis.io/leadbay/authentication/leadbay-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Search
- Data Enrichment
- Sales
- Marketing
- Company Data
---
