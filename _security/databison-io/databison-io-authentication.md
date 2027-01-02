---
anonymous_access: false
api_key_in: []
api_specs:
- filename: databison-io-openapi-generated.yml
  format: yaml
  label: Data Bison API
  slug: data-bison-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/databison-io/openapi/_ae-authored/databison-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Data Bison Authentication
name_suffix: Authentication
oauth_flows: []
overview: Data Bison declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Data Bison
provider_slug: databison-io
scheme_count: 2
schemes:
- applies_to:
  - Data Bison API
  - Data Bison MCP Server
  docs: https://databison.io/api-docs
  header: Authorization
  in: header
  name: bearerApiKey
  obtain: Create a key under Credits and API in your account.
  quote: 'Send it on every request as Authorization: Bearer <key> .'
  scheme: bearer
  type: http
- applies_to:
  - Data Bison MCP Server
  flows:
    authorizationCode:
      authorizationUrl: https://databison.io/oauth/authorize
      refreshUrl: https://databison.io/api/oauth/token
      scopes:
        mcp: Access to the Data Bison MCP server
      tokenUrl: https://databison.io/api/oauth/token
  name: mcpOAuth
  pkce:
  - S256
  registration_endpoint: https://databison.io/api/oauth/register
  revocation_endpoint: https://databison.io/api/oauth/revoke
  source: https://databison.io/.well-known/oauth-authorization-server
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  type: oauth2
slug: databison-io-authentication
source_filename: databison-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://databison.io/api-docs\n- https://databison.io/mcp-server\n- https://databison.io/.well-known/oauth-authorization-server\ndocs: https://databison.io/api-docs\nsummary: REST API uses an account API key sent as a bearer token; the MCP server uses OAuth 2.0 authorization code with PKCE and dynamic client registration, or the same API key.\nschemes:\n- name: bearerApiKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  applies_to:\n  - Data Bison API\n  - Data Bison MCP Server\n  obtain: Create a key under Credits and API in your account.\n  quote: 'Send it on every request as Authorization: Bearer <key> .'\n  docs: https://databison.io/api-docs\n- name: mcpOAuth\n  type: oauth2\n  applies_to:\n  - Data Bison MCP Server\n  flows:\n    authorizationCode:\n      authorizationUrl: https://databison.io/oauth/authorize\n      tokenUrl: https://databison.io/api/oauth/token\n      refreshUrl: https://databison.io/api/oauth/token\n\
  \      scopes:\n        mcp: Access to the Data Bison MCP server\n  registration_endpoint: https://databison.io/api/oauth/register\n  revocation_endpoint: https://databison.io/api/oauth/revoke\n  pkce:\n  - S256\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_post\n  - client_secret_basic\n  source: https://databison.io/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/databison-io/authentication/databison-io-authentication.yml
summary_line: 2 schemes
tags:
- B2B Data
- Contact Data
- Lead Generation
- Sales Intelligence
- Email Finder
- MCP
- Company
---
