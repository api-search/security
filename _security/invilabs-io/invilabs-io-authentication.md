---
anonymous_access: false
api_key_in:
- cookie
api_specs:
- filename: invilabs-io-auth-api-openapi.yml
  format: yaml
  label: Invi Labs Auth API
  slug: invilabs-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invilabs-io/openapi/invilabs-io-auth-api-openapi.yml
- filename: invilabs-io-billing-api-openapi.yml
  format: yaml
  label: Invi Labs Billing API
  slug: invilabs-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invilabs-io/openapi/invilabs-io-billing-api-openapi.yml
- filename: invilabs-io-system-api-openapi.yml
  format: yaml
  label: Invi Labs System API
  slug: invilabs-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invilabs-io/openapi/invilabs-io-system-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Invi Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Invi Labs secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Invi Labs
provider_slug: invilabs-io
scheme_count: 3
schemes:
- in: cookie
  name: CookieAuth
  parameter: iosframe_session
  sources:
  - openapi/invilabs-io-openapi.yml
  type: apiKey
- description: 'MCP server and Python SDK: Authorization: Bearer <API key>; keys created in the panel (Resources -> AI agents (MCP)) with permissions such as device.control. SDK reads INVILABS_API_KEY.'
  name: BearerApiKey
  scheme: bearer
  sources:
  - https://sdk.invilabs.io/guides/iphone-ai-agent-mcp/
  - https://invilabs.io/developers.md
  type: http
- description: MCP clients that can sign in add https://api.invilabs.io/mcp, sign in and click Allow; this creates an API key named after the app. Protected resource metadata is served at https://api.invilabs.io/.well-known/oauth-protected-resource (authorization server https://api.invilabs.io). A sign-in request lasts 15 minutes.
  flows:
    authorizationCode:
      authorizationUrl: https://api.invilabs.io/oauth/authorize
      dynamic_registration: https://api.invilabs.io/oauth/register
      pkce: S256
      scopes:
      - device.control
      - device.edit_proxy
      tokenUrl: https://api.invilabs.io/oauth/token
  name: MCPOAuthSignIn
  sources:
  - https://sdk.invilabs.io/guides/iphone-ai-agent-mcp/
  - https://api.invilabs.io/.well-known/oauth-protected-resource
  - https://api.invilabs.io/.well-known/oauth-authorization-server
  type: oauth2
slug: invilabs-io-authentication
source_filename: invilabs-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- openapi/invilabs-io-openapi.yml\n- https://sdk.invilabs.io/guides/iphone-ai-agent-mcp/\n- https://sdk.invilabs.io/quickstart/\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - cookie\nschemes:\n- name: CookieAuth\n  type: apiKey\n  in: cookie\n  parameter: iosframe_session\n  sources:\n  - openapi/invilabs-io-openapi.yml\n- name: BearerApiKey\n  type: http\n  scheme: bearer\n  description: 'MCP server and Python SDK: Authorization: Bearer <API key>; keys created in the panel (Resources -> AI agents (MCP)) with permissions such as device.control. SDK reads INVILABS_API_KEY.'\n  sources:\n  - https://sdk.invilabs.io/guides/iphone-ai-agent-mcp/\n  - https://invilabs.io/developers.md\n- name: MCPOAuthSignIn\n  type: oauth2\n  description: MCP clients that can sign in add https://api.invilabs.io/mcp, sign in and click Allow; this creates an API key named after the app. Protected resource metadata is served\
  \ at https://api.invilabs.io/.well-known/oauth-protected-resource (authorization server https://api.invilabs.io). A sign-in request lasts 15 minutes.\n  sources:\n  - https://sdk.invilabs.io/guides/iphone-ai-agent-mcp/\n  - https://api.invilabs.io/.well-known/oauth-protected-resource\n  - https://api.invilabs.io/.well-known/oauth-authorization-server\n  flows:\n    authorizationCode:\n      authorizationUrl: https://api.invilabs.io/oauth/authorize\n      tokenUrl: https://api.invilabs.io/oauth/token\n      pkce: S256\n      dynamic_registration: https://api.invilabs.io/oauth/register\n      scopes:\n      - device.control\n      - device.edit_proxy\ndocs: https://sdk.invilabs.io/guides/iphone-ai-agent-mcp/\n"
source_yaml_url: https://artifacts.apis.io/invilabs-io/authentication/invilabs-io-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- Company
- I Phone
- Mobile Devices
- Device Automation
- MCP
- AI Agents
- Remote Access
- Python SDK
---
