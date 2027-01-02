---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Video2Script Authentication
name_suffix: Authentication
oauth_flows: []
overview: Video2Script declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Video2Script
provider_slug: video2script-app
scheme_count: 1
schemes:
- bearer_methods:
  - header
  flows:
    authorizationCode:
      authorizationUrl: https://video2script.app/api/auth/mcp/authorize
      pkce: true
      refresh: true
      tokenUrl: https://video2script.app/api/auth/mcp/token
  issuer: https://video2script.app
  metadata:
  - status: 200
    url: https://video2script.app/.well-known/oauth-protected-resource
  - status: 200
    url: https://video2script.app/.well-known/oauth-authorization-server
  - status: 200
    url: https://video2script.app/.well-known/openid-configuration
  name: oauth2
  note: Endpoint URLs are read from the published authorization-server metadata; none of them were called.
  registration_endpoint: https://video2script.app/api/auth/mcp/register
  scopes:
  - openid
  - profile
  - email
  - offline_access
  type: oauth2
slug: video2script-app-authentication
source_filename: video2script-app-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://video2script.app/mcp-server\ndocs: https://video2script.app/mcp-server\nsummary: OAuth 2.x authorization code with PKCE for the MCP server; dynamic client registration and Client ID Metadata Documents supported; tokens are audience-scoped to https://video2script.app/mcp and refreshable. No API keys are offered (\"API keys are not offered yet\"; a 401 with a key starting sk_ means \"this site has no API keys\").\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://video2script.app/api/auth/mcp/authorize\n      tokenUrl: https://video2script.app/api/auth/mcp/token\n      refresh: true\n      pkce: true\n  registration_endpoint: https://video2script.app/api/auth/mcp/register\n  issuer: https://video2script.app\n  bearer_methods: [header]\n  scopes: [openid, profile, email, offline_access]\n  metadata:\n  - url: https://video2script.app/.well-known/oauth-protected-resource\n\
  \    status: 200\n  - url: https://video2script.app/.well-known/oauth-authorization-server\n    status: 200\n  - url: https://video2script.app/.well-known/openid-configuration\n    status: 200\n  note: Endpoint URLs are read from the published authorization-server metadata; none of them were called.\n"
source_yaml_url: https://artifacts.apis.io/video2script-app/authentication/video2script-app-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Video
- Artificial Intelligence
- Scripts
- Transcription
- MCP
- Content Creation
---
