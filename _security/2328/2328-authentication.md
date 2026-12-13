---
anonymous_access: false
api_key_in: []
api_specs:
- filename: 2328-openapi-generated.yml
  format: yaml
  label: 2328 API
  slug: 2328-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2328/openapi/_ae-authored/2328-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: 2328 Authentication
name_suffix: Authentication
oauth_flows: []
overview: 2328 declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: '2328'
provider_slug: '2328'
scheme_count: 2
schemes:
- description: Every request carries the project UUID in the `project` header and a `sign` header holding the lowercase-hex HMAC-SHA256 of the Base64-encoded compact JSON body (empty string for bodyless requests), keyed with the API key. A separate Payout API key signs all /v1/payout/* endpoints; mixing keys returns a signature error. A User-Agent header is required.
  headers:
  - project
  - sign
  in: header
  name: HMAC request signing
  type: apiKey
- applies_to: https://mcp.2328.io/mcp
  authorization_url: https://mcp.2328.io/oauth/authorize
  flows:
  - authorization_code
  name: MCP OAuth 2.1
  pkce: S256
  registration_url: https://mcp.2328.io/oauth/register
  source: https://mcp.2328.io/.well-known/oauth-authorization-server
  token_url: https://mcp.2328.io/oauth/token
  type: oauth2
slug: 2328-authentication
source_filename: 2328-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: 2328 authentication\ngenerated: '2026-12-02'\nmethod: searched\nsource: https://2328.io/llms-full.txt\ndocs: https://2328.io/api/authentication\nschemes:\n- name: HMAC request signing\n  type: apiKey\n  in: header\n  headers: [project, sign]\n  description: Every request carries the project UUID in the `project` header and a `sign` header holding the lowercase-hex HMAC-SHA256 of the Base64-encoded compact JSON body (empty string for bodyless requests), keyed with the API key. A separate Payout API key signs all /v1/payout/* endpoints; mixing keys returns a signature error. A User-Agent header is required.\n- name: MCP OAuth 2.1\n  type: oauth2\n  flows: [authorization_code]\n  pkce: S256\n  authorization_url: https://mcp.2328.io/oauth/authorize\n  token_url: https://mcp.2328.io/oauth/token\n  registration_url: https://mcp.2328.io/oauth/register\n  applies_to: https://mcp.2328.io/mcp\n  source: https://mcp.2328.io/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/2328/authentication/2328-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Fintech
- Cryptocurrency
- Payments
- Stablecoins
- Payouts
- Crypto Cards
---
