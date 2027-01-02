---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Img Editing Authentication
name_suffix: Authentication
oauth_flows: []
overview: Img Editing declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Img Editing
provider_slug: imgediting-ai
scheme_count: 2
schemes:
- authorization_server_metadata: https://imgediting.ai/.well-known/oauth-authorization-server
  description: OAuth 2.1 with PKCE and a consent screen; the MCP client receives a 401 and discovers the authorization server from the protected-resource metadata. Tokens are valid only for https://imgediting.ai/mcp and refresh on their own.
  name: oauth2
  protected_resource_metadata: https://imgediting.ai/.well-known/oauth-protected-resource
  scopes:
  - openid
  - profile
  - email
  - offline_access
  type: oauth2
- description: API keys from /settings/apikeys work as a bearer token on Stockroom, Warehouse and the team plans; a key on a plan without API access returns 403.
  name: api-key-bearer
  scheme: bearer
  type: http
slug: imgediting-ai-authentication
source_filename: imgediting-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Img Editing authentication\ngenerated: '2026-12-21'\nmethod: searched\nsource: https://imgediting.ai/mcp-server.md\ndocs: https://imgediting.ai/mcp-server\nschemes:\n- name: oauth2\n  type: oauth2\n  description: OAuth 2.1 with PKCE and a consent screen; the MCP client receives a 401 and discovers the authorization server from the protected-resource metadata. Tokens are valid only for https://imgediting.ai/mcp and refresh on their own.\n  protected_resource_metadata: https://imgediting.ai/.well-known/oauth-protected-resource\n  authorization_server_metadata: https://imgediting.ai/.well-known/oauth-authorization-server\n  scopes: [openid, profile, email, offline_access]\n- name: api-key-bearer\n  type: http\n  scheme: bearer\n  description: API keys from /settings/apikeys work as a bearer token on Stockroom, Warehouse and the team plans; a key on a plan without API access returns 403.\n"
source_yaml_url: https://artifacts.apis.io/imgediting-ai/authentication/imgediting-ai-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Image Editing
- Product Photos
- Automation
- E-Commerce
---
