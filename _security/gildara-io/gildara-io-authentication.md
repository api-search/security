---
anonymous_access: false
api_key_in: []
api_specs:
- filename: gildara-io-briefs-api-openapi.yml
  format: yaml
  label: Gildara Briefs API
  slug: gildara-io-briefs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gildara-io/openapi/gildara-io-briefs-api-openapi.yml
- filename: gildara-io-prompts-api-openapi.yml
  format: yaml
  label: Gildara Prompts API
  slug: gildara-io-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gildara-io/openapi/gildara-io-prompts-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Gildara Authentication
name_suffix: Authentication
oauth_flows: []
overview: Gildara declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Gildara
provider_slug: gildara-io
scheme_count: 3
schemes:
- header: X-API-Key
  in: header
  name: ApiKeyAuth
  prefix: pvk_
  source: https://gildara.io/api/v1/discover
  type: apiKey
- name: FirebaseBearer
  note: Firebase ID token; required by /api/v1/keys, /api/v1/link and fleet reconnect per the discover document
  scheme: bearer
  source: https://gildara.io/api/v1/discover
  type: http
- flows:
    authorizationCode:
      authorizationUrl: https://gildara.io/authorize
      refreshUrl: https://gildara.io/api/oauth/token
      tokenUrl: https://gildara.io/api/oauth/token
  name: MCPOAuth
  pkce: S256
  protected_resource: https://gildara.io/api/mcp
  registration_endpoint: https://gildara.io/api/oauth/register
  revocation_endpoint: https://gildara.io/api/oauth/revoke
  source: https://gildara.io/.well-known/oauth-authorization-server
  type: oauth2
slug: gildara-io-authentication
source_filename: gildara-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://gildara.io/api/v1/discover\ndocs: https://gildara.io/api/v1/discover\nsummary: REST calls send a scoped pvk_ API key in X-API-Key (agents can self-provision one); some account endpoints\n  require a Firebase Bearer token; the remote MCP server uses OAuth 2.0 authorization code + PKCE with dynamic client\n  registration.\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  header: X-API-Key\n  prefix: pvk_\n  source: https://gildara.io/api/v1/discover\n- name: FirebaseBearer\n  type: http\n  scheme: bearer\n  note: Firebase ID token; required by /api/v1/keys, /api/v1/link and fleet reconnect per the discover document\n  source: https://gildara.io/api/v1/discover\n- name: MCPOAuth\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://gildara.io/authorize\n      tokenUrl: https://gildara.io/api/oauth/token\n      refreshUrl: https://gildara.io/api/oauth/token\n  pkce: S256\n  registration_endpoint:\
  \ https://gildara.io/api/oauth/register\n  revocation_endpoint: https://gildara.io/api/oauth/revoke\n  source: https://gildara.io/.well-known/oauth-authorization-server\n  protected_resource: https://gildara.io/api/mcp\n"
source_yaml_url: https://artifacts.apis.io/gildara-io/authentication/gildara-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Prompt Management
- AI Agents
- MCP
- Prompt Engineering
- Agent Infrastructure
- LLM Operations
---
