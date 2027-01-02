---
anonymous_access: false
api_key_in: []
api_specs:
- filename: apper-io-openapi-generated.yml
  format: yaml
  label: Apper REST API
  slug: apper-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apper-io/openapi/_ae-authored/apper-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Apper Authentication
name_suffix: Authentication
oauth_flows: []
overview: Apper declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Apper
provider_slug: apper-io
scheme_count: 3
schemes:
- api: Apper REST API
  description: All API requests require authentication via an API key passed in the Authorization header. Keys are created in the Apper dashboard under Profile > API Keys.
  in: header
  name: Authorization
  test_endpoint: GET https://api.apper.io/v1/auth/me
  type: apiKey
- api: Apper edge functions
  description: 'Edge function endpoints (https://api.apper.io/v1/functions/{projectId}/{functionName}) take an Apper API key as "Authorization: Bearer IN_..."; keys start with IN_.'
  scheme: bearer
  source: https://apper.io/learn/docs/getting-started/create-and-manage-functions
  type: http
- api: Apper MCP Connector
  description: MCP connector uses OAuth 2.0 (per docs); authorization server metadata served at mcp.apper.io delegates to apper.integrately.com.
  flows:
    authorizationCode:
      authorizationUrl: https://apper.integrately.com/oauth/authorize
      scopes:
        app:manage: manage apps
      tokenUrl: https://apper.integrately.com/oauth/token
  metadata: https://mcp.apper.io/.well-known/oauth-authorization-server
  type: oauth2
slug: apper-io-authentication
source_filename: apper-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Apper authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://apper.io/learn/docs/api/authentication\ndocs: https://apper.io/learn/docs/api/authentication\nschemes:\n- type: apiKey\n  in: header\n  name: Authorization\n  api: Apper REST API\n  description: All API requests require authentication via an API key passed in the Authorization header. Keys are created in the Apper dashboard under Profile > API Keys.\n  test_endpoint: GET https://api.apper.io/v1/auth/me\n- type: http\n  scheme: bearer\n  api: Apper edge functions\n  description: 'Edge function endpoints (https://api.apper.io/v1/functions/{projectId}/{functionName}) take an Apper API key as \"Authorization: Bearer IN_...\"; keys start with IN_.'\n  source: https://apper.io/learn/docs/getting-started/create-and-manage-functions\n- type: oauth2\n  api: Apper MCP Connector\n  flows:\n    authorizationCode:\n      authorizationUrl: https://apper.integrately.com/oauth/authorize\n      tokenUrl:\
  \ https://apper.integrately.com/oauth/token\n      scopes:\n        app:manage: manage apps\n  metadata: https://mcp.apper.io/.well-known/oauth-authorization-server\n  description: MCP connector uses OAuth 2.0 (per docs); authorization server metadata served at mcp.apper.io delegates to apper.integrately.com.\n"
source_yaml_url: https://artifacts.apis.io/apper-io/authentication/apper-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- AI App Builder
- No-Code
- Low-Code
- Database
- Backend-as-a-Service
- MCP
- App Development
---
