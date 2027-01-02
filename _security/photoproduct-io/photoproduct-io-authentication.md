---
anonymous_access: false
api_key_in: []
api_specs:
- filename: photoproduct-io-job-api-openapi.yml
  format: yaml
  label: Photoproduct.io Job API
  slug: photoproduct-io-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproduct-io/openapi/photoproduct-io-job-api-openapi.yml
- filename: photoproduct-io-mcp-api-openapi.yml
  format: yaml
  label: Photoproduct.io MCP API
  slug: photoproduct-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproduct-io/openapi/photoproduct-io-mcp-api-openapi.yml
- filename: photoproduct-io-register-api-openapi.yml
  format: yaml
  label: Photoproduct.io Register API
  slug: photoproduct-io-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproduct-io/openapi/photoproduct-io-register-api-openapi.yml
- filename: photoproduct-io-run-api-openapi.yml
  format: yaml
  label: Photoproduct.io Run API
  slug: photoproduct-io-run-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproduct-io/openapi/photoproduct-io-run-api-openapi.yml
- filename: photoproduct-io-x402-api-openapi.yml
  format: yaml
  label: Photoproduct.io X402 API
  slug: photoproduct-io-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproduct-io/openapi/photoproduct-io-x402-api-openapi.yml
- filename: photoproduct-io-top-up-api-openapi.yml
  format: yaml
  label: Photoproduct.io Top Up API
  slug: photoproduct-io-top-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproduct-io/openapi/photoproduct-io-top-up-api-openapi.yml
auth_types:
- http
- oauth2
- payment
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Photoproduct.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: Photoproduct.io secures its APIs with http, oauth2, and payment across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Photoproduct.io
provider_slug: photoproduct-io
scheme_count: 3
schemes:
- description: an MCP bearer token (pp_mcp_...)
  key_prefix: pp_mcp_
  name: bearer
  note: Returned by the first settled payment or by POST /api/register (llms.txt).
  scheme: bearer
  sources:
  - openapi/photoproduct-io-openapi.yml
  type: http
- description: OAuth 2.1 sign-in from the MCP client against https://photoproduct.io; public clients (token_endpoint_auth_methods_supported none), PKCE S256, dynamic client registration, client ID metadata documents and device authorization.
  flows:
    authorizationCode:
      authorizationUrl: https://photoproduct.io/oauth/authorize
      refreshUrl: https://photoproduct.io/oauth/token
      scopes:
        mcp: MCP server access
      tokenUrl: https://photoproduct.io/oauth/token
    deviceAuthorization:
      deviceAuthorizationUrl: https://photoproduct.io/oauth/device_authorization
      tokenUrl: https://photoproduct.io/oauth/token
  name: oauth
  protected_resource: https://photoproduct.io/mcp
  registration_endpoint: https://photoproduct.io/oauth/register
  revocation_endpoint: https://photoproduct.io/oauth/revoke
  sources:
  - https://photoproduct.io/.well-known/oauth-authorization-server
  - https://photoproduct.io/.well-known/oauth-protected-resource
  type: oauth2
- description: 'No account needed: a call you cannot cover answers with a payment request (MPP: stripe, tempo; x402: USDC on Base, DCR over Lightning, DCR on-chain), and the first settled payment returns a bearer token.'
  name: machine-payment
  sources:
  - https://photoproduct.io/llms.txt
  type: payment
slug: photoproduct-io-authentication
source_filename: photoproduct-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: openapi/photoproduct-io-openapi.yml, https://photoproduct.io/.well-known/oauth-authorization-server, https://photoproduct.io/.well-known/oauth-protected-resource, https://photoproduct.io/llms.txt\ndocs: https://photoproduct.io/llms.txt\nsummary:\n  types:\n  - http\n  - oauth2\n  - payment\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: an MCP bearer token (pp_mcp_...)\n  key_prefix: pp_mcp_\n  sources:\n  - openapi/photoproduct-io-openapi.yml\n  note: Returned by the first settled payment or by POST /api/register (llms.txt).\n- name: oauth\n  type: oauth2\n  description: OAuth 2.1 sign-in from the MCP client against https://photoproduct.io; public clients (token_endpoint_auth_methods_supported none), PKCE S256, dynamic client registration, client ID metadata documents and device authorization.\n  flows:\n    authorizationCode:\n      authorizationUrl: https://photoproduct.io/oauth/authorize\n    \
  \  tokenUrl: https://photoproduct.io/oauth/token\n      refreshUrl: https://photoproduct.io/oauth/token\n      scopes:\n        mcp: MCP server access\n    deviceAuthorization:\n      deviceAuthorizationUrl: https://photoproduct.io/oauth/device_authorization\n      tokenUrl: https://photoproduct.io/oauth/token\n  registration_endpoint: https://photoproduct.io/oauth/register\n  revocation_endpoint: https://photoproduct.io/oauth/revoke\n  protected_resource: https://photoproduct.io/mcp\n  sources:\n  - https://photoproduct.io/.well-known/oauth-authorization-server\n  - https://photoproduct.io/.well-known/oauth-protected-resource\n- name: machine-payment\n  type: payment\n  description: 'No account needed: a call you cannot cover answers with a payment request (MPP: stripe, tempo; x402: USDC on Base, DCR over Lightning, DCR on-chain), and the first settled payment returns a bearer token.'\n  sources:\n  - https://photoproduct.io/llms.txt\n"
source_yaml_url: https://artifacts.apis.io/photoproduct-io/authentication/photoproduct-io-authentication.yml
summary_line: http/oauth2/payment · 3 schemes
tags:
- Company
- Artificial Intelligence
- Image Generation
- Video Generation
- Audio
- Text-to-Speech
- MCP
- x402
- Agentic Payments
- Generative AI
---
