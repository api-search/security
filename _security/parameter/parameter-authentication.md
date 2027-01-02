---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Parameter Authentication
name_suffix: Authentication
oauth_flows: []
overview: Parameter declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Parameter
provider_slug: parameter
scheme_count: 1
schemes:
- applies_to: https://app.parameter.ai/api/mcp
  bearer_methods:
  - header
  challenge: Bearer realm="parameter", resource_metadata="https://app.parameter.ai/.well-known/oauth-protected-resource"
  client_authentication: none
  dynamic_client_registration: https://app.parameter.ai/api/mcp/register
  flows:
    authorizationCode:
      authorizationUrl: https://app.parameter.ai/mcp/authorize
      refreshUrl: https://app.parameter.ai/api/mcp/token
      scopes:
      - findings:read
      - findings:write
      - scans:read
      - profile:read
      - reports:export
      tokenUrl: https://app.parameter.ai/api/mcp/token
  name: oauth2
  pkce: S256
  type: oauth2
slug: parameter-authentication
source_filename: parameter-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource:\n- https://app.parameter.ai/.well-known/oauth-protected-resource\n- https://app.parameter.ai/.well-known/oauth-authorization-server\ndocs: https://app.parameter.ai/docs\nsummary: >-\n  The Parameter MCP server (https://app.parameter.ai/api/mcp) is an OAuth 2.0 protected resource. Clients discover it through\n  RFC 9728 protected-resource metadata and RFC 8414 authorization-server metadata, register dynamically (RFC 7591) at\n  /api/mcp/register as public clients (token_endpoint_auth_methods_supported: none), and use the authorization-code grant with\n  PKCE S256 plus refresh tokens. Tokens are presented as Bearer tokens in the Authorization header. The web app itself signs in\n  with Google, Microsoft, SSO or email.\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://app.parameter.ai/api/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.parameter.ai/mcp/authorize\n      tokenUrl: https://app.parameter.ai/api/mcp/token\n\
  \      refreshUrl: https://app.parameter.ai/api/mcp/token\n      scopes:\n      - findings:read\n      - findings:write\n      - scans:read\n      - profile:read\n      - reports:export\n  pkce: S256\n  dynamic_client_registration: https://app.parameter.ai/api/mcp/register\n  client_authentication: none\n  bearer_methods:\n  - header\n  challenge: Bearer realm=\"parameter\", resource_metadata=\"https://app.parameter.ai/.well-known/oauth-protected-resource\"\n"
source_yaml_url: https://artifacts.apis.io/parameter/authentication/parameter-authentication.yml
summary_line: 1 scheme
tags:
- Pentesting
- Cloud Security
- Attack Surface Management
- Vulnerability Scanning
- API Security
- Web Application Security
- Red team as a service
- Supply Chain Security
- MCP
- Security
---
