---
anonymous_access: false
api_key_in: []
api_specs:
- filename: maxaeo-ai-openapi-generated.yml
  format: yaml
  label: MaxAEO AI Visibility API
  slug: ai-visibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maxaeo-ai/openapi/_ae-authored/maxaeo-ai-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: MaxAEO Authentication
name_suffix: Authentication
oauth_flows: []
overview: MaxAEO declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: MaxAEO
provider_slug: maxaeo-ai
scheme_count: 2
schemes:
- applies_to:
  - REST API
  - MCP server
  description: 'Header Authorization: Bearer <API key>. Keys start with gdev_ and are 48 characters long; a key in the URL or body is ignored. Created in the Developer Console (max 10 per account).'
  name: API key
  scheme: bearer
  type: http
- applies_to:
  - MCP server
  authorization_endpoint: https://maxaeo.ai/geoapi/geodata/developer/oauth/authorize
  description: Callbacks allowed only from Claude, Cursor, ChatGPT connectors, WorkBuddy and loopback addresses; other clients use an API key.
  discovery: https://maxaeo.ai/geoapi/geodata/developer/.well-known/oauth-authorization-server
  dynamic_client_registration: true
  flow: authorizationCode
  pkce: S256
  scopes:
  - mcp
  - brand:read
  token_endpoint: https://maxaeo.ai/geoapi/geodata/developer/oauth/token
  type: oauth2
slug: maxaeo-ai-authentication
source_filename: maxaeo-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: MaxAEO authentication\ngenerated: '2026-12-18'\nmethod: searched\nsource: https://maxaeo.ai/docs/developers/maxaeo-api.md\ndocs: https://maxaeo.ai/docs/developers/authentication/\nschemes:\n- type: http\n  scheme: bearer\n  name: API key\n  description: 'Header Authorization: Bearer <API key>. Keys start with gdev_ and are 48 characters long; a key in the URL or body is ignored. Created in the Developer Console (max 10 per account).'\n  applies_to: [REST API, MCP server]\n- type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  dynamic_client_registration: true\n  authorization_endpoint: https://maxaeo.ai/geoapi/geodata/developer/oauth/authorize\n  token_endpoint: https://maxaeo.ai/geoapi/geodata/developer/oauth/token\n  scopes: [mcp, brand:read]\n  discovery: https://maxaeo.ai/geoapi/geodata/developer/.well-known/oauth-authorization-server\n  applies_to: [MCP server]\n  description: Callbacks allowed only from Claude, Cursor, ChatGPT connectors, WorkBuddy and loopback\
  \ addresses; other clients use an API key.\n"
source_yaml_url: https://artifacts.apis.io/maxaeo-ai/authentication/maxaeo-ai-authentication.yml
summary_line: 2 schemes
tags:
- AI Visibility
- Answer Engine Optimization
- Generative Engine Optimization
- Brand Monitoring
- MCP
- Search
- Marketing
---
