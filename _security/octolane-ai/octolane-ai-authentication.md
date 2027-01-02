---
anonymous_access: false
api_key_in: []
api_specs:
- filename: octolane-ai-crm-api-openapi.yml
  format: yaml
  label: Octolane CRM API
  slug: octolane-ai-crm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octolane-ai/openapi/octolane-ai-crm-api-openapi.yml
auth_types: []
description: Authentication for the Octolane REST API (personal API key in x-api-key) and the Octolane MCP server (OAuth 2.0 with PKCE, or the same personal key as a Bearer token)
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Octolane Authentication
name_suffix: Authentication
oauth_flows: []
overview: Octolane declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Octolane
provider_slug: octolane-ai
scheme_count: 3
schemes:
- applies_to: MCP server https://mcp.octolane.com/mcp
  evidence: Octolane MCP supports OAuth 2.0 and API keys .
  flows:
  - authorization_code
  how_to_obtain: Create a personal API key in Settings → API keys, then use it on the Octolane authorization page to complete the authorization‑code flow with PKCE.
  name: OAuth
  scopes:
  - crm:read
  - crm:write
  type: oauth2
- applies_to: MCP server https://mcp.octolane.com/mcp
  evidence: 'For clients that accept custom headers, send: Authorization : Bearer YOUR_OCTOLANE_API_KEY'
  header: Authorization
  how_to_obtain: Create a key in Settings → API keys and use the value as a Bearer token in the Authorization header.
  location: header
  name: Personal API key
  type: apiKey
- applies_to: REST API https://api.octolane.com
  docs: https://www.octolane.com/docs/api-reference/introduction
  evidence: 'Include your API key in every request as a header: x-api-key: your-api-key'
  header: x-api-key
  how_to_obtain: Create a personal key in Settings -> API keys. Requests act as the workspace member who created the key and use that member's current access.
  location: header
  name: ApiKeyAuth
  spec_scheme: components.securitySchemes.ApiKeyAuth
  type: apiKey
slug: octolane-ai-authentication
source_filename: octolane-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://www.octolane.com/docs/mcp/authentication
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.octolane.com/docs/mcp/authentication\nsources:\n- https://www.octolane.com/docs/mcp/authentication\n- https://www.octolane.com/setup.md\n- https://www.octolane.com/docs/api-reference/introduction\n- openapi/octolane-ai-openapi.yml\ndescription: Authentication for the Octolane REST API (personal API key in x-api-key) and the Octolane MCP server (OAuth 2.0 with PKCE, or the same personal key as a Bearer token)\nschemes:\n- type: oauth2\n  name: OAuth\n  evidence: Octolane MCP supports OAuth 2.0 and API keys .\n  flows:\n  - authorization_code\n  scopes:\n  - crm:read\n  - crm:write\n  how_to_obtain: Create a personal API key in Settings → API keys, then use it on the Octolane authorization page to complete the authorization‑code flow with PKCE.\n  applies_to: MCP server https://mcp.octolane.com/mcp\n- type: apiKey\n  name: Personal API key\n  evidence: 'For clients that\
  \ accept custom headers, send: Authorization : Bearer YOUR_OCTOLANE_API_KEY'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key in Settings → API keys and use the value as a Bearer token in the Authorization header.\n  applies_to: MCP server https://mcp.octolane.com/mcp\n- type: apiKey\n  name: ApiKeyAuth\n  applies_to: REST API https://api.octolane.com\n  location: header\n  header: x-api-key\n  evidence: 'Include your API key in every request as a header: x-api-key: your-api-key'\n  how_to_obtain: Create a personal key in Settings -> API keys. Requests act as the workspace member who created the key and use that member's current access.\n  docs: https://www.octolane.com/docs/api-reference/introduction\n  spec_scheme: components.securitySchemes.ApiKeyAuth\ndocs: https://www.octolane.com/docs/mcp/authentication\nnote: 'The REST API uses x-api-key; MCP uses the Authorization bearer header. The headers are not interchangeable: an MCP request with only X-API-Key returns\
  \ 401 \"Missing Authorization header\" (confirmed\n  by anonymous probe 2026-12-23).'\n"
source_yaml_url: https://artifacts.apis.io/octolane-ai/authentication/octolane-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- CRM
- Sales
- Artificial Intelligence
- Agents
- MCP
- Pipeline Management
- Sales Automation
---
