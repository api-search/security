---
anonymous_access: true
api_key_in: []
api_specs:
- filename: getintandem-io-mcp-api-openapi.yml
  format: yaml
  label: Intandem MCP API
  slug: getintandem-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getintandem-io/openapi/getintandem-io-mcp-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Intandem Authentication
name_suffix: Authentication
oauth_flows: []
overview: Intandem declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Intandem
provider_slug: getintandem-io
scheme_count: 3
schemes:
- applies_to: https://www.getintandem.io/api/mcp
  description: Public reference MCP is zero auth, 120 req/min/IP.
  name: none
  type: none
- applies_to: https://contracts.getintandem.io/mcp
  authorization_endpoint: https://contracts.getintandem.io/oauth/authorize
  flows:
  - authorization_code
  - refresh_token
  name: oauth2
  pkce: S256
  registration_endpoint: https://contracts.getintandem.io/oauth/register
  revocation_endpoint: https://contracts.getintandem.io/oauth/revoke
  scopes:
  - mcp:read
  - mcp:write
  - profile
  standards:
  - RFC 8414
  - RFC 9728
  - RFC 7591
  - RFC 7009
  - PKCE S256
  token_endpoint: https://contracts.getintandem.io/oauth/token
  type: oauth2
- applies_to: https://contracts.getintandem.io/mcp
  description: Tokens are bound to /mcp and /api/mcp and cannot authenticate against web session, REST, or Bid Workspace WebSocket routes.
  env_var: INTANDEM_API_KEY
  issued_at: Settings -> API & MCP at https://contracts.getintandem.io/settings
  name: personal-access-token
  scheme: bearer
  token_prefix: itd_pat_
  type: http
slug: getintandem-io-authentication
source_filename: getintandem-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Intandem authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://www.getintandem.io/mcp; https://contracts.getintandem.io/.well-known/oauth-authorization-server (HTTP 200);\n  https://contracts.getintandem.io/.well-known/oauth-protected-resource (HTTP 200)\ndocs: https://www.getintandem.io/mcp\nschemes:\n- name: none\n  type: none\n  applies_to: https://www.getintandem.io/api/mcp\n  description: Public reference MCP is zero auth, 120 req/min/IP.\n- name: oauth2\n  type: oauth2\n  applies_to: https://contracts.getintandem.io/mcp\n  flows:\n  - authorization_code\n  - refresh_token\n  pkce: S256\n  authorization_endpoint: https://contracts.getintandem.io/oauth/authorize\n  token_endpoint: https://contracts.getintandem.io/oauth/token\n  registration_endpoint: https://contracts.getintandem.io/oauth/register\n  revocation_endpoint: https://contracts.getintandem.io/oauth/revoke\n  scopes:\n  - mcp:read\n  - mcp:write\n  - profile\n  standards:\n  - RFC 8414\n\
  \  - RFC 9728\n  - RFC 7591\n  - RFC 7009\n  - PKCE S256\n- name: personal-access-token\n  type: http\n  scheme: bearer\n  applies_to: https://contracts.getintandem.io/mcp\n  token_prefix: itd_pat_\n  issued_at: Settings -> API & MCP at https://contracts.getintandem.io/settings\n  env_var: INTANDEM_API_KEY\n  description: Tokens are bound to /mcp and /api/mcp and cannot authenticate against web session, REST, or Bid Workspace WebSocket\n    routes.\n"
source_yaml_url: https://artifacts.apis.io/getintandem-io/authentication/getintandem-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Government Contracting
- Procurement
- Federal Acquisition Regulation
- MCP
- Small Business
- Public Sector
---
