---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Flypost Authentication
name_suffix: Authentication
oauth_flows: []
overview: Flypost declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Flypost
provider_slug: flypost-io
scheme_count: 1
schemes:
- bearer:
    methods:
    - header
    scheme: Bearer
  description: Flypost's hosted Model Context Protocol (MCP) server at https://mcp.flypost.io/mcp uses OAuth 2.1. MCP clients (Claude, ChatGPT, Claude Code, Cursor, VS Code and other MCP-capable apps) open a browser window for the user to sign in to Flypost and authorize access. Dynamic Client Registration (RFC 7591) is supported, so no API key or secret is pasted anywhere. The ChatGPT connection lasts a year, after which the user is asked to sign in again.
  flows:
    authorization_code:
      authorization_url: https://mcp.flypost.io/authorize
      grant_types:
      - authorization_code
      - refresh_token
      pkce:
        code_challenge_methods:
        - S256
        required: true
      refresh_url: https://mcp.flypost.io/token
      response_modes:
      - query
      response_types:
      - code
      revocation_url: https://mcp.flypost.io/token
      scopes:
      - flypost
      token_endpoint_auth_methods:
      - client_secret_basic
      - client_secret_post
      - none
      token_url: https://mcp.flypost.io/token
  id: oauth2-mcp
  metadata:
  - standard: RFC 8414
    type: OAuthAuthorizationServerMetadata
    url: https://mcp.flypost.io/.well-known/oauth-authorization-server
  - standard: RFC 9728
    type: OAuthProtectedResourceMetadata
    url: https://mcp.flypost.io/.well-known/oauth-protected-resource
  profile: OAuth 2.1 (authorization_code + PKCE S256)
  registration:
    client_id_metadata_document_supported: false
    endpoint: https://mcp.flypost.io/register
    standard: RFC 7591 Dynamic Client Registration
  type: oauth2
slug: flypost-io-authentication
source_filename: flypost-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://mcp.flypost.io/.well-known/oauth-authorization-server\ndocs: https://www.flypost.io/help/connect-flypost-to-chatgpt-or-claude\nschemes:\n- id: oauth2-mcp\n  type: oauth2\n  profile: OAuth 2.1 (authorization_code + PKCE S256)\n  description: >-\n    Flypost's hosted Model Context Protocol (MCP) server at https://mcp.flypost.io/mcp uses\n    OAuth 2.1. MCP clients (Claude, ChatGPT, Claude Code, Cursor, VS Code and other MCP-capable\n    apps) open a browser window for the user to sign in to Flypost and authorize access.\n    Dynamic Client Registration (RFC 7591) is supported, so no API key or secret is pasted\n    anywhere. The ChatGPT connection lasts a year, after which the user is asked to sign in again.\n  flows:\n    authorization_code:\n      authorization_url: https://mcp.flypost.io/authorize\n      token_url: https://mcp.flypost.io/token\n      refresh_url: https://mcp.flypost.io/token\n      revocation_url:\
  \ https://mcp.flypost.io/token\n      pkce:\n        required: true\n        code_challenge_methods:\n        - S256\n      grant_types:\n      - authorization_code\n      - refresh_token\n      response_types:\n      - code\n      response_modes:\n      - query\n      scopes:\n      - flypost\n      token_endpoint_auth_methods:\n      - client_secret_basic\n      - client_secret_post\n      - none\n  bearer:\n    methods:\n    - header\n    scheme: Bearer\n  registration:\n    endpoint: https://mcp.flypost.io/register\n    standard: RFC 7591 Dynamic Client Registration\n    client_id_metadata_document_supported: false\n  metadata:\n  - type: OAuthAuthorizationServerMetadata\n    url: https://mcp.flypost.io/.well-known/oauth-authorization-server\n    standard: RFC 8414\n  - type: OAuthProtectedResourceMetadata\n    url: https://mcp.flypost.io/.well-known/oauth-protected-resource\n    standard: RFC 9728\nnotes:\n- The provider also offers a user-facing \"Continue with Google\" sign-in for\
  \ app.flypost.io; the Google sign-in is for the Flypost web app (end users), not for API access.\n- No static API key or long-lived token mechanism is published.\n"
source_yaml_url: https://artifacts.apis.io/flypost-io/authentication/flypost-io-authentication.yml
summary_line: 1 scheme
tags:
- LinkedIn
- Content Marketing
- Social Media Management
- AI Content Generation
- Scheduling
- Carousels
- Analytics
- Marketing
---
