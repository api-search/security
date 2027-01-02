---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: EngKit.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: EngKit.io declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: EngKit.io
provider_slug: engkit-io
scheme_count: 3
schemes:
- applies_to:
  - MCP server
  authorization_endpoint: https://engkit.io/oauth/authorize
  evidence: https://engkit.io/.well-known/oauth-authorization-server
  flows:
  - authorization_code
  - refresh_token
  name: OAuth 2.1
  pkce: S256
  registration_endpoint: https://mcp.engkit.io/oauth/register
  revocation_endpoint: https://mcp.engkit.io/oauth/revoke
  scopes:
  - mcp:tools
  token_endpoint: https://mcp.engkit.io/oauth/token
  type: oauth2
- applies_to:
  - MCP server
  - REST API v1
  evidence: 'https://engkit.io/api/v1/tools (401 body: "Missing API key. Pass Authorization: Bearer ek_live_... or X-API-Key header.")'
  key_prefix: ek_live_
  name: API key (Bearer)
  scheme: bearer
  type: http
- applies_to:
  - REST API v1
  evidence: https://engkit.io/api/v1/tools (401 body)
  header: X-API-Key
  in: header
  name: API key (header)
  type: apiKey
slug: engkit-io-authentication
source_filename: engkit-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://engkit.io/mcp; https://engkit.io/.well-known/oauth-authorization-server; https://github.com/BenDNKennedy/engkit.io-mcp/blob/HEAD/README.md\ndocs: https://engkit.io/mcp\nschemes:\n- name: OAuth 2.1\n  type: oauth2\n  flows:\n  - authorization_code\n  - refresh_token\n  pkce: S256\n  authorization_endpoint: https://engkit.io/oauth/authorize\n  token_endpoint: https://mcp.engkit.io/oauth/token\n  registration_endpoint: https://mcp.engkit.io/oauth/register\n  revocation_endpoint: https://mcp.engkit.io/oauth/revoke\n  scopes:\n  - mcp:tools\n  applies_to:\n  - MCP server\n  evidence: https://engkit.io/.well-known/oauth-authorization-server\n- name: API key (Bearer)\n  type: http\n  scheme: bearer\n  key_prefix: ek_live_\n  applies_to:\n  - MCP server\n  - REST API v1\n  evidence: 'https://engkit.io/api/v1/tools (401 body: \"Missing API key. Pass Authorization: Bearer ek_live_... or X-API-Key header.\")'\n- name: API key\
  \ (header)\n  type: apiKey\n  in: header\n  header: X-API-Key\n  applies_to:\n  - REST API v1\n  evidence: https://engkit.io/api/v1/tools (401 body)\nanonymous:\n- search_tools\n- get_tool_schema\n- search_constants\n- convert_units\nnote: API keys are generated at https://engkit.io/mcp. Dynamic client registration is advertised (registration_endpoint).\n"
source_yaml_url: https://artifacts.apis.io/engkit-io/authentication/engkit-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Engineering
- Calculators
- MCP
- Physical Constants
- Unit Conversion
- Structural Engineering
- STEM Education
---
