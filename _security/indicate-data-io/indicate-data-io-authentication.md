---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Indicate Data Authentication
name_suffix: Authentication
oauth_flows: []
overview: Indicate Data declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Indicate Data
provider_slug: indicate-data-io
scheme_count: 3
schemes:
- applies_to: MCP apps (Claude AI, ChatGPT presets and custom OAuth2 apps with registered redirect URIs) created under Settings -> Space -> Apps
  authorizationUrl: https://app.indicate-data.com/oauth2/authorize
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  name: oauth2
  pkce: S256
  scopes:
  - mcp
  source: https://industry.indicate-data.io/.well-known/oauth-authorization-server
  tokenUrl: https://app.indicate-data.com/api/v1/oauth2/token
  token_endpoint_auth_methods:
  - client_secret_post
  - client_secret_basic
  type: oauth2
- applies_to: MCP clients that only accept a token (VS Code, Claude Code, Claude Desktop, n8n, Langdock); assigned to one member or service account and inheriting its permissions; scope Single space or Multi-space fixed at creation
  header: Authorization
  name: agent-token
  scheme: bearer
  source: https://support.indicate-data.com/docs/settings/tokens
  type: http
- applies_to: '"API tokens are for software providers and partners who build Indicate into their own product. They are available only with the Enterprise plan, and only admins can create them."'
  name: api-token
  scheme: bearer
  source: https://support.indicate-data.com/docs/settings/tokens
  type: http
slug: indicate-data-io-authentication
source_filename: indicate-data-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://support.indicate-data.com/docs/settings/tokens\n- https://support.indicate-data.com/docs/settings/apps\n- https://industry.indicate-data.io/.well-known/oauth-authorization-server\ndocs: https://support.indicate-data.com/docs/settings/tokens\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  authorizationUrl: https://app.indicate-data.com/oauth2/authorize\n  tokenUrl: https://app.indicate-data.com/api/v1/oauth2/token\n  scopes:\n  - mcp\n  token_endpoint_auth_methods:\n  - client_secret_post\n  - client_secret_basic\n  grant_types:\n  - authorization_code\n  - refresh_token\n  applies_to: MCP apps (Claude AI, ChatGPT presets and custom OAuth2 apps with registered redirect URIs) created under Settings -> Space -> Apps\n  source: https://industry.indicate-data.io/.well-known/oauth-authorization-server\n- name: agent-token\n  type: http\n  scheme: bearer\n  header: Authorization\n \
  \ applies_to: MCP clients that only accept a token (VS Code, Claude Code, Claude Desktop, n8n, Langdock); assigned to one member or service account and inheriting its permissions; scope Single space or Multi-space fixed at creation\n  source: https://support.indicate-data.com/docs/settings/tokens\n- name: api-token\n  type: http\n  scheme: bearer\n  applies_to: '\"API tokens are for software providers and partners who build Indicate into their own product. They are available only with the Enterprise plan, and only admins can create them.\"'\n  source: https://support.indicate-data.com/docs/settings/tokens\n"
source_yaml_url: https://artifacts.apis.io/indicate-data-io/authentication/indicate-data-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Analytics
- Hospitality
- Hotels
- Business Intelligence
- Semantic Layer
- MCP
- AI Agents
- Dashboards
---
