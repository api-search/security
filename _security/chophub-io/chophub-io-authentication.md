---
anonymous_access: false
api_key_in: []
api_specs:
- filename: chophub-io-public-api-api-openapi.yml
  format: yaml
  label: ChopHub Public API
  slug: chophub-io-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chophub-io/openapi/chophub-io-public-api-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: ChopHub Authentication
name_suffix: Authentication
oauth_flows: []
overview: ChopHub declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: ChopHub
provider_slug: chophub-io
scheme_count: 3
schemes:
- applies_to: ChopHub Public API
  description: 'send your API key on every request as either `Authorization: Bearer chk_...` or `X-API-Key: chk_...`. Create and manage keys on your Account page (Developer / API).'
  header: Authorization
  id: bearerApiKey
  key_prefix: chk_
  scheme: bearer
  type: http
- applies_to: ChopHub Public API
  id: xApiKey
  in: header
  key_prefix: chk_
  name: X-API-Key
  type: apiKey
- applies_to: ChopHub MCP Server
  flows:
    authorizationCode:
      authorizationUrl: https://app.chophub.io/oauth/mcp/authorize
      scopes:
        chophub: Access to the ChopHub account
      tokenUrl: https://app.chophub.io/oauth/mcp/token
  id: mcpOAuth
  pkce: S256
  registration_endpoint: https://app.chophub.io/oauth/mcp/register
  source: https://app.chophub.io/.well-known/oauth-authorization-server
  type: oauth2
slug: chophub-io-authentication
source_filename: chophub-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: ChopHub authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://app.chophub.io/api/v1/openapi.json\ndocs: https://app.chophub.io/api/v1/docs\nschemes:\n- id: bearerApiKey\n  type: http\n  scheme: bearer\n  applies_to: ChopHub Public API\n  key_prefix: chk_\n  header: Authorization\n  description: 'send your API key on every request as either `Authorization: Bearer chk_...` or `X-API-Key: chk_...`. Create and manage keys on your Account page (Developer / API).'\n- id: xApiKey\n  type: apiKey\n  in: header\n  name: X-API-Key\n  applies_to: ChopHub Public API\n  key_prefix: chk_\n- id: mcpOAuth\n  type: oauth2\n  applies_to: ChopHub MCP Server\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.chophub.io/oauth/mcp/authorize\n      tokenUrl: https://app.chophub.io/oauth/mcp/token\n      scopes:\n        chophub: Access to the ChopHub account\n  pkce: S256\n  registration_endpoint: https://app.chophub.io/oauth/mcp/register\n  source:\
  \ https://app.chophub.io/.well-known/oauth-authorization-server\nplan_gate: The API is included in the Pro, Team and Content Engine plans; other plans get `403 upgrade_required`.\nnote: The OpenAPI document declares no securitySchemes; the schemes above come from its info.description and the served OAuth metadata. The overlay adds them to the contract.\n"
source_yaml_url: https://artifacts.apis.io/chophub-io/authentication/chophub-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Video
- Artificial Intelligence
- Content Creation
- Social Media
- Short-Form Video
- Publishing
- MCP
---
