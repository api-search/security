---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: CDNLive Authentication
name_suffix: Authentication
oauth_flows: []
overview: CDNLive declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: CDNLive
provider_slug: cdnlive-io
scheme_count: 2
schemes:
- applies_to: https://cdnlive.io/mcp
  description: Claude, ChatGPT, Cursor and other clients connect with an OAuth 2.1 sign-in
  dynamic_client_registration: https://cdnlive.io/oauth/register
  evidence:
  - status: 200
    url: https://cdnlive.io/.well-known/oauth-authorization-server
  - status: 200
    url: https://cdnlive.io/.well-known/oauth-protected-resource/mcp
  flows:
    authorizationCode:
      authorizationUrl: https://cdnlive.io/oauth/authorize
      pkce: S256
      refresh: true
      scopes:
      - mcp:use
      - offline_access
      tokenUrl: https://cdnlive.io/oauth/token
  name: oauth2
  token_endpoint_auth_methods:
  - none
  type: oauth2
- applies_to: https://cdnlive.io/mcp
  description: tools that need a Bearer token use a personal access token from Settings → AI assistants
  evidence:
  - status: 200
    url: https://cdnlive.io/llms-full.txt
  name: personalAccessToken
  scheme: bearer
  type: http
slug: cdnlive-io-authentication
source_filename: cdnlive-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://cdnlive.io/llms-full.txt\ndocs: https://cdnlive.io/ai-assistants\nname: CDNLive authentication\nnote: CDNLive's only programmatic surface is the remote MCP server at https://cdnlive.io/mcp. No REST API or OpenAPI is published. The OAuth metadata below was read from the provider's published well-known discovery documents (GET only); the token, registration and authorize endpoints were NOT called.\nschemes:\n- name: oauth2\n  type: oauth2\n  description: \"Claude, ChatGPT, Cursor and other clients connect with an OAuth 2.1 sign-in\"\n  applies_to: https://cdnlive.io/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://cdnlive.io/oauth/authorize\n      tokenUrl: https://cdnlive.io/oauth/token\n      pkce: S256\n      refresh: true\n      scopes:\n      - mcp:use\n      - offline_access\n  dynamic_client_registration: https://cdnlive.io/oauth/register\n  token_endpoint_auth_methods: [none]\n  evidence:\n\
  \  - url: https://cdnlive.io/.well-known/oauth-authorization-server\n    status: 200\n  - url: https://cdnlive.io/.well-known/oauth-protected-resource/mcp\n    status: 200\n- name: personalAccessToken\n  type: http\n  scheme: bearer\n  description: \"tools that need a Bearer token use a personal access token from Settings → AI assistants\"\n  applies_to: https://cdnlive.io/mcp\n  evidence:\n  - url: https://cdnlive.io/llms-full.txt\n    status: 200\nunauthenticated_probe:\n  url: https://cdnlive.io/mcp\n  status: 401\n  note: Recorded in apis.yml x-coverage; tools/list is not readable anonymously.\n"
source_yaml_url: https://artifacts.apis.io/cdnlive-io/authentication/cdnlive-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Live Streaming
- CDN
- Video Delivery
- HLS
- MPEG-DASH
- Media
- MCP
---
