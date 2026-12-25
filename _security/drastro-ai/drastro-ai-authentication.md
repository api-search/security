---
anonymous_access: true
api_key_in: []
api_specs:
- filename: drastro-ai-public-api-openapi.yml
  format: yaml
  label: DrAstro Public API
  slug: drastro-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drastro-ai/openapi/drastro-ai-public-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: DrAstro Authentication
name_suffix: Authentication
oauth_flows: []
overview: DrAstro declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: DrAstro
provider_slug: drastro-ai
scheme_count: 2
schemes:
- applies_to:
  - https://api.drastro.ai/api/v1/public/astro/
  - https://api.drastro.ai/mcp/calc
  evidence: A second endpoint gives assistants free Vedic astrology calculations with no account, no OAuth and no API key. It is read-only.
  name: none
  type: none
- applies_to:
  - https://api.drastro.ai/mcp
  authorization_server_metadata: https://api.drastro.ai/.well-known/oauth-authorization-server
  evidence: 'Authentication: OAuth authorization code with PKCE S256 and dynamic client registration. Sign in to DrAstro and explicitly approve access. No API key or client secret is required for public clients.'
  flows:
    authorizationCode:
      dynamic_client_registration: true
      pkce: S256
  grant_types_supported:
  - authorization_code
  - refresh_token
  name: drastro-oauth
  note: grant types and token auth methods read by GET from the published RFC 8414 metadata document (HTTP 200, 2026-12-24). Only hosted Claude and ChatGPT callbacks are pre-approved; other clients need their callback URL approved by DrAstro.
  protected_resource_metadata: https://api.drastro.ai/.well-known/oauth-protected-resource/mcp
  token_endpoint_auth_methods_supported:
  - none
  type: oauth2
slug: drastro-ai-authentication
source_filename: drastro-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://drastro.ai/mcp.md\ndocs: https://drastro.ai/mcp.md\nsummary: The calculation API (REST at https://api.drastro.ai/api/v1/public/astro/ and MCP at https://api.drastro.ai/mcp/calc) needs no authentication -- \"no account, no OAuth and no API key\". The separate account connector MCP server at https://api.drastro.ai/mcp uses OAuth 2.0 authorization code with PKCE S256 and dynamic client registration. The OpenAPI contract declares no securitySchemes, which matches the documented no-auth calculator.\nschemes:\n- name: none\n  type: none\n  applies_to:\n  - https://api.drastro.ai/api/v1/public/astro/\n  - https://api.drastro.ai/mcp/calc\n  evidence: 'A second endpoint gives assistants free Vedic astrology calculations with no account, no OAuth and no API key. It is read-only.'\n- name: drastro-oauth\n  type: oauth2\n  applies_to:\n  - https://api.drastro.ai/mcp\n  flows:\n    authorizationCode:\n      pkce: S256\n      dynamic_client_registration:\
  \ true\n  grant_types_supported: [authorization_code, refresh_token]\n  token_endpoint_auth_methods_supported: [none]\n  authorization_server_metadata: https://api.drastro.ai/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://api.drastro.ai/.well-known/oauth-protected-resource/mcp\n  evidence: 'Authentication: OAuth authorization code with PKCE S256 and dynamic client registration. Sign in to DrAstro and explicitly approve access. No API key or client secret is required for public clients.'\n  note: grant types and token auth methods read by GET from the published RFC 8414 metadata document (HTTP 200, 2026-12-24). Only hosted Claude and ChatGPT callbacks are pre-approved; other clients need their callback URL approved by DrAstro.\n"
source_yaml_url: https://artifacts.apis.io/drastro-ai/authentication/drastro-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Astrology
- Vedic Astrology
- Horoscopes
- Birth Charts
- MCP
- AI Agents
---
