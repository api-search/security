---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: MagiVideo.co Authentication
name_suffix: Authentication
oauth_flows: []
overview: MagiVideo.co declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: MagiVideo.co
provider_slug: magivideo-co
scheme_count: 1
schemes:
- applies_to: https://magivideo.co/mcp
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  evidence:
  - https://magivideo.co/.well-known/oauth-authorization-server
  - https://magivideo.co/.well-known/oauth-protected-resource
  flows:
    authorizationCode:
      authorizationUrl: https://magivideo.co/api/auth/mcp/authorize
      pkce: S256
      tokenUrl: https://magivideo.co/api/auth/mcp/token
  name: oauth2
  registration_endpoint: https://magivideo.co/api/auth/mcp/register
  scopes:
  - openid
  - profile
  - email
  - offline_access
  type: oauth2
slug: magivideo-co-authentication
source_filename: magivideo-co-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: searched\nsource: https://magivideo.co/mcp-server\ndocs: https://magivideo.co/mcp-server\nname: MagiVideo.co authentication\nnote: The only programmatic surface is the MCP server. \"API keys are not offered. Every client uses OAuth.\" Authorization-server metadata probed anonymously (GET, 200).\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://magivideo.co/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://magivideo.co/api/auth/mcp/authorize\n      tokenUrl: https://magivideo.co/api/auth/mcp/token\n      pkce: S256\n  registration_endpoint: https://magivideo.co/api/auth/mcp/register\n  client_id_metadata_document_supported: true\n  bearer_methods: [header]\n  scopes: [openid, profile, email, offline_access]\n  evidence:\n  - https://magivideo.co/.well-known/oauth-authorization-server\n  - https://magivideo.co/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/magivideo-co/authentication/magivideo-co-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Video
- Generation
- Media
---
