---
anonymous_access: false
api_key_in: []
api_specs:
- filename: trycoast-com-openapi-generated.yml
  format: yaml
  label: Coast API
  slug: coast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trycoast-com/openapi/_ae-authored/trycoast-com-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Coast Authentication
name_suffix: Authentication
oauth_flows: []
overview: Coast declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Coast
provider_slug: trycoast-com
scheme_count: 2
schemes:
- applies_to: https://api.coast.io/v1
  docs: https://docs.coast.io/api-reference/authentication
  header: Authorization
  in: header
  key_prefix: coast_live_
  name: bearerApiKey
  scheme: bearer
  scopes:
  - read
  - write
  type: http
- applies_to: https://api.coast.io/mcp
  authorization_endpoint: https://auth.coast.io/oauth2/authorize
  device_authorization_endpoint: https://auth.coast.io/oauth2/device_authorization
  docs: https://docs.coast.io/mcp
  grant_types:
  - authorization_code
  - refresh_token
  - urn:ietf:params:oauth:grant-type:device_code
  - urn:ietf:params:oauth:grant-type:token-exchange
  issuer: https://auth.coast.io
  metadata: https://api.coast.io/.well-known/oauth-authorization-server
  name: mcpOAuth
  pkce:
  - S256
  protected_resource_metadata: https://api.coast.io/.well-known/oauth-protected-resource/mcp
  registration_endpoint: https://auth.coast.io/oauth2/register
  scopes:
  - email
  - offline_access
  - openid
  - profile
  token_endpoint: https://auth.coast.io/oauth2/token
  type: oauth2
slug: trycoast-com-authentication
source_filename: trycoast-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Coast authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource:\n- https://docs.coast.io/api-reference/authentication\n- https://docs.coast.io/api-reference/api-keys\n- https://docs.coast.io/mcp\n- https://api.coast.io/.well-known/oauth-authorization-server\ndocs: https://docs.coast.io/api-reference/authentication\nsummary: 'REST: API key sent as a Bearer token, each key carrying the read or write scope, created by an organization admin in Settings -> API; keys start with coast_live_. MCP: OAuth 2.1 sign-in through auth.coast.io (authorization code with PKCE S256, device code, dynamic client registration and client ID metadata documents); API keys are refused over MCP. The API must be turned on per organization by Coast (403 api_access_disabled until then).'\nschemes:\n- name: bearerApiKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  applies_to: https://api.coast.io/v1\n  key_prefix: coast_live_\n  scopes:\n  - read\n  - write\n \
  \ docs: https://docs.coast.io/api-reference/authentication\n- name: mcpOAuth\n  type: oauth2\n  applies_to: https://api.coast.io/mcp\n  issuer: https://auth.coast.io\n  authorization_endpoint: https://auth.coast.io/oauth2/authorize\n  token_endpoint: https://auth.coast.io/oauth2/token\n  device_authorization_endpoint: https://auth.coast.io/oauth2/device_authorization\n  registration_endpoint: https://auth.coast.io/oauth2/register\n  pkce:\n  - S256\n  grant_types:\n  - authorization_code\n  - refresh_token\n  - urn:ietf:params:oauth:grant-type:device_code\n  - urn:ietf:params:oauth:grant-type:token-exchange\n  scopes:\n  - email\n  - offline_access\n  - openid\n  - profile\n  metadata: https://api.coast.io/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://api.coast.io/.well-known/oauth-protected-resource/mcp\n  docs: https://docs.coast.io/mcp\n"
source_yaml_url: https://artifacts.apis.io/trycoast-com/authentication/trycoast-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Demos
- Sales Enablement
- Developer Tools
- MCP
- AI Agents
- API Demos
---
