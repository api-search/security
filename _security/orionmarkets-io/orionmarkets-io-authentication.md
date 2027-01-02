---
anonymous_access: false
api_key_in: []
api_specs:
- filename: orionmarkets-io-openapi-generated.yml
  format: yaml
  label: ORIONMarkets.io REST API
  slug: orionmarkets-io-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orionmarkets-io/openapi/_ae-authored/orionmarkets-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ORIONMarkets.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: ORIONMarkets.io declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: ORIONMarkets.io
provider_slug: orionmarkets-io
scheme_count: 2
schemes:
- applies_to:
  - REST API
  - MCP server
  description: 'All API requests require the API key in Authorization: Bearer your_api_key_here. Get the key in the account at orionmarkets.io/account/profile/.'
  name: bearer
  scheme: bearer
  type: http
- applies_to:
  - MCP server
  description: OAuth 2.1 account sign-in for MCP clients that connect with a button (Claude, ChatGPT).
  discovery: https://api.orionmarkets.io/.well-known/oauth-authorization-server
  docs: https://orionmarkets.io/api/docs/mcp/
  dynamic_client_registration: https://api.orionmarkets.io/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://orionmarkets.io/oauth/authorize/
      refreshUrl: https://api.orionmarkets.io/oauth/token
      scopes:
        orion: Access ORIONMarkets.io on behalf of the signed-in account
      tokenUrl: https://api.orionmarkets.io/oauth/token
  name: oauth2
  pkce: S256
  revocation: https://api.orionmarkets.io/oauth/revoke
  type: oauth2
slug: orionmarkets-io-authentication
source_filename: orionmarkets-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://orionmarkets.io/api/docs/#authentication\ndocs: https://orionmarkets.io/api/docs/#authentication\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: 'All API requests require the API key in Authorization: Bearer your_api_key_here. Get the key in the account at orionmarkets.io/account/profile/.'\n  applies_to:\n  - REST API\n  - MCP server\n- name: oauth2\n  type: oauth2\n  description: OAuth 2.1 account sign-in for MCP clients that connect with a button (Claude, ChatGPT).\n  flows:\n    authorizationCode:\n      authorizationUrl: https://orionmarkets.io/oauth/authorize/\n      tokenUrl: https://api.orionmarkets.io/oauth/token\n      refreshUrl: https://api.orionmarkets.io/oauth/token\n      scopes:\n        orion: Access ORIONMarkets.io on behalf of the signed-in account\n  pkce: S256\n  dynamic_client_registration: https://api.orionmarkets.io/oauth/register\n  revocation: https://api.orionmarkets.io/oauth/revoke\n\
  \  discovery: https://api.orionmarkets.io/.well-known/oauth-authorization-server\n  applies_to:\n  - MCP server\n  docs: https://orionmarkets.io/api/docs/mcp/\n"
source_yaml_url: https://artifacts.apis.io/orionmarkets-io/authentication/orionmarkets-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Trade Data
- Import Export
- Supply Chain
- Market Intelligence
- Company Data
- MCP
---
