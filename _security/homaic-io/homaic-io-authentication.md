---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Homaic Authentication
name_suffix: Authentication
oauth_flows: []
overview: Homaic declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Homaic
provider_slug: homaic-io
scheme_count: 1
schemes:
- applies_to: https://mcp.homaic.io/v1/mcp
  authorization_endpoint: https://app.homaic.io/v1/authorize
  bearer_methods:
  - header
  evidence:
  - status: 200
    url: https://app.homaic.io/.well-known/oauth-authorization-server
  - status: 200
    url: https://mcp.homaic.io/.well-known/oauth-protected-resource
  flows:
  - authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://app.homaic.io
  name: Homaic OAuth 2.1
  pkce: required (S256)
  registration_endpoint: https://app.homaic.io/v1/register
  revocation_endpoint: https://app.homaic.io/v1/revoke
  scopes:
  - mcp
  - read
  - add
  token_endpoint: https://app.homaic.io/v1/token
  token_endpoint_auth_methods:
  - client_secret_post
  - none
  type: oauth2
slug: homaic-io-authentication
source_filename: homaic-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://homaic.io/help/mode-b-mcp-setup\ndocs: https://homaic.io/mcp\nschemes:\n- name: Homaic OAuth 2.1\n  type: oauth2\n  flows: [authorizationCode]\n  pkce: required (S256)\n  issuer: https://app.homaic.io\n  authorization_endpoint: https://app.homaic.io/v1/authorize\n  token_endpoint: https://app.homaic.io/v1/token\n  revocation_endpoint: https://app.homaic.io/v1/revoke\n  registration_endpoint: https://app.homaic.io/v1/register\n  grant_types: [authorization_code, refresh_token]\n  token_endpoint_auth_methods: [client_secret_post, none]\n  scopes: [mcp, read, add]\n  bearer_methods: [header]\n  applies_to: https://mcp.homaic.io/v1/mcp\n  evidence:\n  - url: https://app.homaic.io/.well-known/oauth-authorization-server\n    status: 200\n  - url: https://mcp.homaic.io/.well-known/oauth-protected-resource\n    status: 200\nnotes:\n- Docs say \"Homaic does not use pasted API keys for AI connections\" and that clients register\
  \ themselves over OAuth with no client ID or secret needed (dynamic client registration).\n- Connections expire after long inactivity or stop right away after the user taps Disconnect; an Unauthorized error means the token expired or was revoked.\n"
source_yaml_url: https://artifacts.apis.io/homaic-io/authentication/homaic-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Home Management
- MCP
- Smart Home
- Property
- Artificial Intelligence
- OAuth
---
