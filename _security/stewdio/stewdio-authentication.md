---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Stewdio Authentication
name_suffix: Authentication
oauth_flows: []
overview: Stewdio declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Stewdio
provider_slug: stewdio
scheme_count: 1
schemes:
- applies_to: https://mcp.stewdio.ai/mcp
  authorization_server: https://signin.stewdio.ai
  bearer_methods:
  - header
  description: Use Streamable HTTP with OAuth authentication (docs). Browser sign-in flow; dynamic client registration and PKCE advertised by the authorization server.
  flows:
  - authorization_code
  - refresh_token
  - urn:ietf:params:oauth:grant-type:device_code
  - urn:ietf:params:oauth:grant-type:token-exchange
  issuer: https://signin.stewdio.ai
  metadata:
  - https://mcp.stewdio.ai/.well-known/oauth-protected-resource/mcp
  - https://signin.stewdio.ai/.well-known/oauth-authorization-server
  - https://signin.stewdio.ai/.well-known/openid-configuration
  name: oauth2
  pkce: S256
  type: oauth2
slug: stewdio-authentication
source_filename: stewdio-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.stewdio.ai/installation.md\ndocs: https://docs.stewdio.ai/installation.md\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://mcp.stewdio.ai/mcp\n  description: Use Streamable HTTP with OAuth authentication (docs). Browser sign-in flow; dynamic client\n    registration and PKCE advertised by the authorization server.\n  authorization_server: https://signin.stewdio.ai\n  issuer: https://signin.stewdio.ai\n  metadata:\n  - https://mcp.stewdio.ai/.well-known/oauth-protected-resource/mcp\n  - https://signin.stewdio.ai/.well-known/oauth-authorization-server\n  - https://signin.stewdio.ai/.well-known/openid-configuration\n  flows:\n  - authorization_code\n  - refresh_token\n  - urn:ietf:params:oauth:grant-type:device_code\n  - urn:ietf:params:oauth:grant-type:token-exchange\n  pkce: S256\n  bearer_methods:\n  - header\nsummary: Remote MCP server authenticated with OAuth 2.0 (bearer header); no API keys documented.\n"
source_yaml_url: https://artifacts.apis.io/stewdio/authentication/stewdio-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Motion Graphics
- MCP
- AI Assistant
- Video
- Design Tools
- Animation
---
