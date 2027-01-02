---
anonymous_access: false
api_key_in: []
api_specs:
- filename: easyenv-io-openapi-generated.yml
  format: yaml
  label: EasyEnv REST API
  slug: easyenv-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easyenv-io/openapi/_ae-authored/easyenv-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: EasyEnv Authentication
name_suffix: Authentication
oauth_flows: []
overview: EasyEnv declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: EasyEnv
provider_slug: easyenv-io
scheme_count: 2
schemes:
- applies_to: REST API (api.easyenv.io/v1) and the easyenv CLI
  companion_header: Account-ID (required on every call except GET /v1/accounts/)
  description: A service token belongs to one EasyEnv user and acts with that user's access. It does not expire; it works until a new one is generated or it is deleted. Generated on the dashboard profile (Service Token card) or the Command line page.
  header: X-Service-Token
  in: header
  name: ServiceToken
  rotation: GET /v1/profiles/me/service-token/?generate=1 returns a new token; DELETE /v1/profiles/me/service-token/ revokes it. No overlap on rotation.
  type: apiKey
- applies_to: MCP server (mcp.easyenv.io/mcp)
  description: Clients sign in with the EasyEnv login and press Allow; no client id or secret to copy. Access token valid one hour, refresh token 30 days.
  dynamic_client_registration: https://api.easyenv.io/v1/oauth/register/
  flows:
    authorizationCode:
      authorizationUrl: https://dashboard.easyenv.io/oauth/authorize
      scopes:
        easyenv: Act as the signed-in user in EasyEnv through the MCP feature list
      tokenUrl: https://api.easyenv.io/v1/oauth/token/
  metadata: https://api.easyenv.io/.well-known/oauth-authorization-server
  name: MCP OAuth
  pkce: S256
  type: oauth2
slug: easyenv-io-authentication
source_filename: easyenv-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://easyenv.io/docs/api/authentication\ndocs: https://easyenv.io/docs/api/authentication\nschemes:\n- name: ServiceToken\n  type: apiKey\n  in: header\n  header: X-Service-Token\n  applies_to: REST API (api.easyenv.io/v1) and the easyenv CLI\n  description: A service token belongs to one EasyEnv user and acts with that user's access. It does not expire; it works until a new one is generated or it is deleted. Generated on the dashboard profile (Service Token card) or the Command line page.\n  companion_header: Account-ID (required on every call except GET /v1/accounts/)\n  rotation: GET /v1/profiles/me/service-token/?generate=1 returns a new token; DELETE /v1/profiles/me/service-token/ revokes it. No overlap on rotation.\n- name: MCP OAuth\n  type: oauth2\n  applies_to: MCP server (mcp.easyenv.io/mcp)\n  flows:\n    authorizationCode:\n      authorizationUrl: https://dashboard.easyenv.io/oauth/authorize\n      tokenUrl:\
  \ https://api.easyenv.io/v1/oauth/token/\n      scopes:\n        easyenv: Act as the signed-in user in EasyEnv through the MCP feature list\n  pkce: S256\n  dynamic_client_registration: https://api.easyenv.io/v1/oauth/register/\n  metadata: https://api.easyenv.io/.well-known/oauth-authorization-server\n  description: Clients sign in with the EasyEnv login and press Allow; no client id or secret to copy. Access token valid one hour, refresh token 30 days.\nsummary: REST API and CLI use a per-user X-Service-Token plus Account-ID header; there is no OAuth app flow for the REST API yet. The MCP server uses OAuth 2.0 authorization code with PKCE and dynamic client registration.\n"
source_yaml_url: https://artifacts.apis.io/easyenv-io/authentication/easyenv-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Technical Hiring
- Interviews
- Cloud Development Environments
- Developer Tools
- MCP
- CLI
- Recruiting
- Linux
---
