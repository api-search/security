---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Spek Authentication
name_suffix: Authentication
oauth_flows: []
overview: Spek declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Spek
provider_slug: spek-app
scheme_count: 1
schemes:
- authorization_servers:
  - https://rkbzzsozbprrmclqcdsv.supabase.co/auth/v1
  bearer_methods:
  - header
  scopes:
  - openid
  surface: MCP https://spek.app/api/mcp/chatgpt
  type: oauth2
slug: spek-app-authentication
source_filename: spek-app-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Spek authentication\ngenerated: '2026-12-16'\nmethod: probed\nsource: https://spek.app/.well-known/oauth-protected-resource/api/mcp/chatgpt\nschemes:\n- type: oauth2\n  surface: MCP https://spek.app/api/mcp/chatgpt\n  authorization_servers:\n  - https://rkbzzsozbprrmclqcdsv.supabase.co/auth/v1\n  scopes:\n  - openid\n  bearer_methods:\n  - header\ndocs: https://spek.app/security\nnote: Workspaces connect App Store Connect with their own Apple API key (https://spek.app/docs/connect-app-store-connect).\n  The data API at https://spek.app/api is contact-gated; its auth is not published.\n"
source_yaml_url: https://artifacts.apis.io/spek-app/authentication/spek-app-authentication.yml
summary_line: 1 scheme
tags:
- Company
- App Store Optimization
- ASO
- Mobile App
- Keyword Research
- MCP
- App Store
- Google Play
---
