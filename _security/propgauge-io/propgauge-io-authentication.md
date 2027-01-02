---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: probed
name: PropGauge Authentication
name_suffix: Authentication
oauth_flows: []
overview: PropGauge declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: PropGauge
provider_slug: propgauge-io
scheme_count: 2
schemes:
- applies_to: https://propgauge.io/mcp
  authorization_endpoint: https://propgauge.io/oauth/authorize
  bearer_methods:
  - header
  dynamic_client_registration: true
  flows:
  - authorization_code
  - refresh_token
  name: OAuth 2.0 sign-in (MCP)
  note: On sign-in the owner chooses the workspace, the permissions, an optional portfolio limit, and Apply automatically or Ask me first. Only a workspace Owner or Admin with access to the whole workspace can connect an assistant. Connections can be revoked from Settings.
  pkce: S256
  registration_endpoint: https://propgauge.io/api/oauth/register
  revocation_endpoint: https://propgauge.io/api/oauth/revoke
  token_endpoint: https://propgauge.io/api/oauth/token
  token_endpoint_auth_methods:
  - none
  type: oauth2
- applies_to: https://propgauge.io/api/agent/v1
  issued_in: Settings, AI / Agent
  name: Agent key (REST)
  note: For agents that can't sign in. The docs do not state the header name or key format.
  type: apiKey
slug: propgauge-io-authentication
source_filename: propgauge-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: PropGauge authentication\ngenerated: '2026-12-25'\nmethod: probed\nsource:\n- https://propgauge.io/.well-known/oauth-authorization-server\n- https://propgauge.io/.well-known/oauth-protected-resource/mcp\n- https://propgauge.io/docs/connect-ai-assistant\ndocs: https://propgauge.io/docs/connect-ai-assistant\nschemes:\n- name: OAuth 2.0 sign-in (MCP)\n  type: oauth2\n  applies_to: https://propgauge.io/mcp\n  flows: [authorization_code, refresh_token]\n  pkce: S256\n  authorization_endpoint: https://propgauge.io/oauth/authorize\n  token_endpoint: https://propgauge.io/api/oauth/token\n  registration_endpoint: https://propgauge.io/api/oauth/register\n  revocation_endpoint: https://propgauge.io/api/oauth/revoke\n  token_endpoint_auth_methods: [none]\n  bearer_methods: [header]\n  dynamic_client_registration: true\n  note: On sign-in the owner chooses the workspace, the permissions, an optional portfolio limit, and Apply automatically or Ask me first. Only a workspace Owner or\
  \ Admin with access to the whole workspace can connect an assistant. Connections can be revoked from Settings.\n- name: Agent key (REST)\n  type: apiKey\n  applies_to: https://propgauge.io/api/agent/v1\n  issued_in: Settings, AI / Agent\n  note: For agents that can't sign in. The docs do not state the header name or key format.\nchallenge: 'WWW-Authenticate: Bearer realm=\"PropGauge\", resource_metadata=\"https://propgauge.io/.well-known/oauth-protected-resource/mcp\" (observed on an anonymous request to /mcp, HTTP 401 application/problem+json)'\n"
source_yaml_url: https://artifacts.apis.io/propgauge-io/authentication/propgauge-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Real Estate
- Property Management
- Rental Property
- Portfolio Analytics
- MCP
- AI Agents
---
