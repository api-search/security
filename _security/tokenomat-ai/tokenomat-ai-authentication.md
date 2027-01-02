---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tokenomat-ai-openapi-generated.yml
  format: yaml
  label: Tokenomat Gateway
  slug: tokenomat-gateway
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokenomat-ai/openapi/_ae-authored/tokenomat-ai-openapi-generated.yml
- filename: tokenomat-ai-openapi-generated.yml
  format: yaml
  label: Tokenomat REST API
  slug: tokenomat-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokenomat-ai/openapi/_ae-authored/tokenomat-ai-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Tokenomat Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tokenomat declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Tokenomat
provider_slug: tokenomat-ai
scheme_count: 3
schemes:
- applies_to:
  - gateway https://api.tokenomat.ai
  - REST API https://tokenomat.ai/api
  - MCP servers
  format: tm_live_ followed by 40 hexadecimal characters
  name: bearer-api-key
  note: Claude Code sends it as ANTHROPIC_AUTH_TOKEN; keys are created at https://tokenomat.ai/profile/keys, shown once, stored as SHA-256 hashes.
  scheme: bearer
  type: http
- applies_to:
  - REST API
  header: x-api-key
  in: header
  name: x-api-key
  note: 'llms.txt: the same tm_live_ key as Authorization: Bearer or x-api-key.'
  type: apiKey
- applies_to:
  - MCP servers
  dynamic_client_registration: https://tokenomat.ai/api/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://tokenomat.ai/oauth/authorize
      refreshUrl: https://tokenomat.ai/api/oauth/token
      scopes:
        mcp: tool access on behalf of the signed-in user
        offline_access: receive a refresh token
      tokenUrl: https://tokenomat.ai/api/oauth/token
  name: oauth2
  note: No client_credentials grant; each MCP server is a separate audience-bound resource.
  pkce: S256 only
  resource_indicators: true
  revocation: https://tokenomat.ai/api/oauth/revoke
  token_lifetimes:
    access: one hour
    refresh: 90 days
  type: oauth2
slug: tokenomat-ai-authentication
source_filename: tokenomat-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://raw.githubusercontent.com/Tokenomat-ai/mcp/HEAD/docs/authentication.md\n- https://tokenomat.ai/llms.txt\n- https://tokenomat.ai/.well-known/oauth-authorization-server\ndocs: https://github.com/Tokenomat-ai/mcp/blob/HEAD/docs/authentication.md\nschemes:\n- name: bearer-api-key\n  type: http\n  scheme: bearer\n  format: tm_live_ followed by 40 hexadecimal characters\n  applies_to:\n  - gateway https://api.tokenomat.ai\n  - REST API https://tokenomat.ai/api\n  - MCP servers\n  note: Claude Code sends it as ANTHROPIC_AUTH_TOKEN; keys are created at https://tokenomat.ai/profile/keys, shown once, stored\n    as SHA-256 hashes.\n- name: x-api-key\n  type: apiKey\n  in: header\n  header: x-api-key\n  applies_to:\n  - REST API\n  note: 'llms.txt: the same tm_live_ key as Authorization: Bearer or x-api-key.'\n- name: oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://tokenomat.ai/oauth/authorize\n\
  \      tokenUrl: https://tokenomat.ai/api/oauth/token\n      refreshUrl: https://tokenomat.ai/api/oauth/token\n      scopes:\n        mcp: tool access on behalf of the signed-in user\n        offline_access: receive a refresh token\n  pkce: S256 only\n  dynamic_client_registration: https://tokenomat.ai/api/oauth/register\n  revocation: https://tokenomat.ai/api/oauth/revoke\n  resource_indicators: true\n  token_lifetimes:\n    access: one hour\n    refresh: 90 days\n  applies_to:\n  - MCP servers\n  note: No client_credentials grant; each MCP server is a separate audience-bound resource.\nsummary:\n  key_scopes:\n    mcp: read endpoints and MCP tool access\n    gateway: spending the balance (gateway, media, second opinion)\n  insufficient_scope: HTTP 403 with error=\"insufficient_scope\"\n"
source_yaml_url: https://artifacts.apis.io/tokenomat-ai/authentication/tokenomat-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- AI Gateway
- LLM
- MCP
- Coding Agents
- Media Generation
- Text-to-Speech
---
