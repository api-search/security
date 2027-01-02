---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: intentfi-io-access-api-openapi.yml
  format: yaml
  label: IntentFi Access API
  slug: intentfi-io-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intentfi-io/openapi/intentfi-io-access-api-openapi.yml
- filename: intentfi-io-changes-api-openapi.yml
  format: yaml
  label: IntentFi Changes API
  slug: intentfi-io-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intentfi-io/openapi/intentfi-io-changes-api-openapi.yml
- filename: intentfi-io-reads-api-openapi.yml
  format: yaml
  label: IntentFi Reads API
  slug: intentfi-io-reads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intentfi-io/openapi/intentfi-io-reads-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: IntentFi Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: IntentFi secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: IntentFi
provider_slug: intentfi-io
scheme_count: 3
schemes:
- description: A client key (enrollment or an x402 payment) or an OAuth access token.
  name: bearer
  scheme: bearer
  sources:
  - openapi/intentfi-io-openapi.yml
  type: http
- flows:
  - authorizationUrl: https://mcp.intentfi.io/authorize
    flow: authorizationCode
    scopes: 2
    tokenUrl: https://mcp.intentfi.io/token
  name: oauth2
  sources:
  - openapi/intentfi-io-openapi.yml
  type: oauth2
- description: An x402 v2 payment of $0.05 for the offer a 402 names.
  in: header
  name: payment
  parameter: PAYMENT-SIGNATURE
  sources:
  - openapi/intentfi-io-openapi.yml
  type: apiKey
slug: intentfi-io-authentication
source_filename: intentfi-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://intentfi.io/SKILL.md\n- https://intentfi.io/guides/clients.md\n- openapi/intentfi-io-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: A client key (enrollment or an x402 payment) or an OAuth access token.\n  sources:\n  - openapi/intentfi-io-openapi.yml\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://mcp.intentfi.io/authorize\n    tokenUrl: https://mcp.intentfi.io/token\n    scopes: 2\n  sources:\n  - openapi/intentfi-io-openapi.yml\n- name: payment\n  type: apiKey\n  in: header\n  parameter: PAYMENT-SIGNATURE\n  description: An x402 v2 payment of $0.05 for the offer a 402 names.\n  sources:\n  - openapi/intentfi-io-openapi.yml\ndocs: https://intentfi.io/guides/clients.md\nconnection_modes:\n- name: Browser\
  \ sign-in (OAuth)\n  for: MCP hosts\n  detail: You approve the access in your browser, and can disconnect it anytime.\n  scopes:\n  - account:read\n  - tasks:write\n  authorization_server: https://mcp.intentfi.io\n  protected_resource_metadata: https://mcp.intentfi.io/.well-known/oauth-protected-resource/mcp\n- name: Wallet signature (keyless enrollment)\n  for: programs with no browser\n  detail: Sign one challenge with your wallet to enroll a key your program holds (EIP-191; client keys prefixed ifk_).\n  operations:\n  - enrollment.challenge\n  - enrollment.complete\n- name: Pay per call (x402)\n  for: cold callers\n  detail: call a REST operation with no key, pay $0.05 in USDC on Base, and get a reusable key back (returned in the INTENTFI-KEY header).\n  header: PAYMENT-SIGNATURE\npublic_reads:\n- read.capabilities\n- read.operation\n- read.marketHistory\n- read.markets\n- read.starters\noauth_cli_client:\n  url: https://rest.intentfi.io/.well-known/oauth-client/cli.json\n  client_name:\
  \ IntentFi CLI\n  token_endpoint_auth_method: none\n  note: OAuth client ID metadata document (public client, loopback redirect), fetched 2026-12-25, HTTP 200\n"
source_yaml_url: https://artifacts.apis.io/intentfi-io/authentication/intentfi-io-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- Company
- DeFi
- Cryptocurrency
- Blockchain
- MCP
- Agents
- x402
- Payments
- Lending
- Swap
---
