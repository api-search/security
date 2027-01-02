---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: MotionGraphics.tv Authentication
name_suffix: Authentication
oauth_flows: []
overview: MotionGraphics.tv declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: MotionGraphics.tv
provider_slug: motiongraphics-tv
scheme_count: 1
schemes:
- applies_to: MCP server
  authorization_url: https://motiongraphics.tv/api/auth/mcp/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  flows:
  - authorization_code
  grant_types:
  - authorization_code
  - refresh_token
  name: oauth2
  pkce: S256
  registration: https://motiongraphics.tv/api/auth/mcp/register
  resource: https://motiongraphics.tv/mcp
  revocation_url: https://motiongraphics.tv/api/auth/mcp/revoke
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  token_url: https://motiongraphics.tv/api/auth/mcp/token
  type: oauth2
slug: motiongraphics-tv-authentication
source_filename: motiongraphics-tv-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://motiongraphics.tv/mcp-server\n- https://motiongraphics.tv/.well-known/oauth-authorization-server\ndocs: https://motiongraphics.tv/mcp-server\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - authorization_code\n  pkce: S256\n  authorization_url: https://motiongraphics.tv/api/auth/mcp/authorize\n  token_url: https://motiongraphics.tv/api/auth/mcp/token\n  revocation_url: https://motiongraphics.tv/api/auth/mcp/revoke\n  registration: https://motiongraphics.tv/api/auth/mcp/register\n  client_id_metadata_document_supported: true\n  grant_types:\n  - authorization_code\n  - refresh_token\n  token_endpoint_auth_methods:\n  - client_secret_basic\n  - client_secret_post\n  - none\n  bearer_methods:\n  - header\n  resource: https://motiongraphics.tv/mcp\n  applies_to: MCP server\nsummary: 'OAuth 2.1 with PKCE is the only way in: the token is issued for https://motiongraphics.tv/mcp only, refreshed\n  automatically\
  \ and revocable. The site states there are no API keys yet, and a key starting sk_ gets a 401.'\n"
source_yaml_url: https://artifacts.apis.io/motiongraphics-tv/authentication/motiongraphics-tv-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Motion Graphics
- Video
- Generative AI
- MCP
- Animation
- Video Editing
---
