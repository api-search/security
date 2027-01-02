---
anonymous_access: false
api_key_in: []
api_specs:
- filename: allscale-io-openapi-generated.yml
  format: yaml
  label: AllScale Open API
  slug: allscale-open-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allscale-io/openapi/_ae-authored/allscale-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: AllScale Authentication
name_suffix: Authentication
oauth_flows: []
overview: AllScale declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: AllScale
provider_slug: allscale-io
scheme_count: 3
schemes:
- algorithm: HMAC-SHA256, Base64-encoded
  canonical_string:
  - METHOD
  - PATH
  - QUERY_STRING
  - TIMESTAMP
  - NONCE
  - BODY_SHA256
  credentials: api_key (public identifier) and api_secret (shown once only), issued per store from the merchant dashboard
  headers:
  - X-API-Key
  - X-Timestamp
  - X-Nonce
  - X-Signature
  in: header
  ip_allowlist: optional per store
  name: hmac-request-signing
  replay_protection: Timestamp must be within ±5 minutes; each nonce can be used only once
  response_signing:
    docs: https://developer.allscale.io/api-reference/response-signing
    optional: true
  signature_format: 'X-Signature: v1=<signature>'
  surface: Open API (https://openapi.allscale.io)
  type: apiKey
- authorization_server: https://app.allscale.io/api/v1/mcp/oauth
  bearer_methods:
  - header
  name: mcp-oauth
  source: https://mcp.allscale.io/.well-known/oauth-protected-resource
  surface: MCP server (https://mcp.allscale.io/mcp)
  type: oauth2
- description: device-login or otp-login mints a scoped agent API key that expires and does not refresh
  name: cli-agent-key
  source: https://docs.allscale.io/allscale-cli/command-line-interface
  surface: CLI
  type: apiKey
slug: allscale-io-authentication
source_filename: allscale-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: AllScale authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://developer.allscale.io/api-reference/authentication\ndocs: https://developer.allscale.io/api-reference/authentication\nschemes:\n- name: hmac-request-signing\n  type: apiKey\n  in: header\n  surface: Open API (https://openapi.allscale.io)\n  headers:\n  - X-API-Key\n  - X-Timestamp\n  - X-Nonce\n  - X-Signature\n  algorithm: HMAC-SHA256, Base64-encoded\n  signature_format: 'X-Signature: v1=<signature>'\n  canonical_string:\n  - METHOD\n  - PATH\n  - QUERY_STRING\n  - TIMESTAMP\n  - NONCE\n  - BODY_SHA256\n  replay_protection: Timestamp must be within ±5 minutes; each nonce can be used only once\n  credentials: api_key (public identifier) and api_secret (shown once only), issued per store from the merchant dashboard\n  ip_allowlist: optional per store\n  response_signing:\n    optional: true\n    docs: https://developer.allscale.io/api-reference/response-signing\n- name: mcp-oauth\n  type:\
  \ oauth2\n  surface: MCP server (https://mcp.allscale.io/mcp)\n  authorization_server: https://app.allscale.io/api/v1/mcp/oauth\n  bearer_methods:\n  - header\n  source: https://mcp.allscale.io/.well-known/oauth-protected-resource\n- name: cli-agent-key\n  type: apiKey\n  surface: CLI\n  description: device-login or otp-login mints a scoped agent API key that expires and does not refresh\n  source: https://docs.allscale.io/allscale-cli/command-line-interface\n"
source_yaml_url: https://artifacts.apis.io/allscale-io/authentication/allscale-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Payments
- Stablecoins
- Cryptocurrency
- Checkout
- Payouts
- Invoicing
- Fintech
- MCP
---
