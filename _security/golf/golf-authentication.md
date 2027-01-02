---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Golf Authentication
name_suffix: Authentication
oauth_flows: []
overview: Golf declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Golf
provider_slug: golf
scheme_count: 4
schemes:
- applies_to: Golf Gateway -> Golf Control Plane
  description: '"`GOLF_GATEWAY_API_KEY` | string | **Yes** | Gateway API key for authentication", used together with GOLF_GATEWAY_ID (gateway UUID) and GOLF_GATEWAY_CONTROL_PLANE_URL. The key is shown once when the gateway is created in the Control Plane and can be regenerated there.'
  in: undocumented
  name: gateway-api-key
  type: apiKey
- applies_to: Control Plane MCP server
  description: 'Changelog 5.0.0: the member-facing MCP server on the Control Plane "Uses the Control Plane''s own OAuth Authorization Server".'
  name: control-plane-oauth
  type: oauth2
- applies_to: golf-local CLI setup
  description: 'Changelog 5.0.0: "Device Authorization Grant (RFC 8628): CLI-based setup with user-facing verification codes and browser-based authentication".'
  flow: urn:ietf:params:oauth:grant-type:device_code
  name: device-authorization-grant
  type: oauth2
- applies_to: MCP servers built with the GolfMCP framework (customer-hosted)
  bearerFormat: JWT
  description: GolfMCP servers can be configured for JWT authentication (JWKS or PEM key, RFC 7519 validation), development bearer tokens, API key pass-through, or an OAuth 2.0 authorization server.
  name: golfmcp-server-auth
  scheme: bearer
  type: http
slug: golf-authentication
source_filename: golf-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource:\n- https://docs.golf.dev/gateway/reference/environment-variables.md\n- https://docs.golf.dev/gateway/overview/control-plane.md\n- https://docs.golf.dev/gateway/support/changelog.md\n- https://docs.golf.dev/golf-mcp-framework/authentication.md\ndocs: https://docs.golf.dev/gateway/reference/environment-variables\nnote: No public HTTP API reference or OpenAPI exists; schemes below are what the docs describe. The header or parameter that carries the gateway API key is not documented.\nschemes:\n- name: gateway-api-key\n  type: apiKey\n  in: undocumented\n  applies_to: Golf Gateway -> Golf Control Plane\n  description: '\"`GOLF_GATEWAY_API_KEY` | string | **Yes** | Gateway API key for authentication\", used together with GOLF_GATEWAY_ID (gateway UUID) and GOLF_GATEWAY_CONTROL_PLANE_URL. The key is shown once when the gateway is created in the Control Plane and can be regenerated there.'\n- name: control-plane-oauth\n  type: oauth2\n\
  \  applies_to: Control Plane MCP server\n  description: 'Changelog 5.0.0: the member-facing MCP server on the Control Plane \"Uses the Control Plane''s own OAuth Authorization Server\".'\n- name: device-authorization-grant\n  type: oauth2\n  flow: urn:ietf:params:oauth:grant-type:device_code\n  applies_to: golf-local CLI setup\n  description: 'Changelog 5.0.0: \"Device Authorization Grant (RFC 8628): CLI-based setup with user-facing verification codes and browser-based authentication\".'\n- name: golfmcp-server-auth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  applies_to: MCP servers built with the GolfMCP framework (customer-hosted)\n  description: GolfMCP servers can be configured for JWT authentication (JWKS or PEM key, RFC 7519 validation), development bearer tokens, API key pass-through, or an OAuth 2.0 authorization server.\n"
source_yaml_url: https://artifacts.apis.io/golf/authentication/golf-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Artificial Intelligence
- AI Agents
- MCP
- Security
- Governance
- Gateways
- Developer Tools
---
