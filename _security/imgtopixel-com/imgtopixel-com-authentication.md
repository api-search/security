---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Img to Pixel Authentication
name_suffix: Authentication
oauth_flows: []
overview: Img to Pixel declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Img to Pixel
provider_slug: imgtopixel-com
scheme_count: 1
schemes:
- applies_to: https://imgtopixel.com/mcp
  authorization_server: https://imgtopixel.com
  bearer_methods:
  - header
  description: OAuth 2.1 with PKCE and a consent screen; bearer token sent in the Authorization header (per the provider's MCP server card and protected-resource metadata).
  metadata: https://imgtopixel.com/.well-known/oauth-authorization-server
  name: oauth2
  scopes:
  - openid
  - profile
  - email
  - offline_access
  type: oauth2
slug: imgtopixel-com-authentication
source_filename: imgtopixel-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Img to Pixel authentication\ngenerated: '2026-12-21'\nmethod: searched\nsource: https://imgtopixel.com/.well-known/oauth-protected-resource\ndocs: https://imgtopixel.com/mcp-server\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://imgtopixel.com/mcp\n  description: OAuth 2.1 with PKCE and a consent screen; bearer token sent in the Authorization header (per the provider's MCP server card and protected-resource metadata).\n  authorization_server: https://imgtopixel.com\n  metadata: https://imgtopixel.com/.well-known/oauth-authorization-server\n  scopes: [openid, profile, email, offline_access]\n  bearer_methods: [header]\n"
source_yaml_url: https://artifacts.apis.io/imgtopixel-com/authentication/imgtopixel-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Pixel Art
- Image Generation
- Sprites
- MCP
- Artificial Intelligence
---
