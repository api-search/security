---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: predge-io-polymarket-api-openapi.yml
  format: yaml
  label: Predge Polymarket API
  slug: predge-io-polymarket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predge-io/openapi/predge-io-polymarket-api-openapi.yml
- filename: predge-io-prediction-markets-api-openapi.yml
  format: yaml
  label: Predge Prediction Markets API
  slug: predge-io-prediction-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predge-io/openapi/predge-io-prediction-markets-api-openapi.yml
- filename: predge-io-settlement-risk-api-openapi.yml
  format: yaml
  label: Predge Settlement Risk API
  slug: predge-io-settlement-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predge-io/openapi/predge-io-settlement-risk-api-openapi.yml
- filename: predge-io-sports-api-openapi.yml
  format: yaml
  label: Predge Sports API
  slug: predge-io-sports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predge-io/openapi/predge-io-sports-api-openapi.yml
- filename: predge-io-verdict-api-openapi.yml
  format: yaml
  label: Predge Verdict API
  slug: predge-io-verdict-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predge-io/openapi/predge-io-verdict-api-openapi.yml
auth_types:
- apiKey
- x402
- oauth2
- http-bearer
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Predge Authentication
name_suffix: Authentication
oauth_flows: []
overview: Predge secures its APIs with apiKey, x402, oauth2, and http-bearer across 4 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Predge
provider_slug: predge-io
scheme_count: 4
schemes:
- description: Predge key (free 30-day pilot key at https://predge.io/start). Optional on the verdict POSTs and on GET /v1/settlement-risk/{market}; required on GET /v1/verdicts/report.
  in: header
  key_management: 'Keys are managed at app.predge.io/developers: up to 5 active, shown once and stored only as a hash; rename, revoke (next request) and rotate with a grace period (24 hours by default).'
  name: predgeKey
  parameter: x-predge-key
  sources:
  - openapi/predge-io-openapi.yml
  type: apiKey
- description: 'Keyless pay-per-call: a paid route answers 402 with a PAYMENT-REQUIRED header (x402 v2); the client pays USDC on Base, Solana, Algorand, Arc or Monad and repeats the request. No account and no key.'
  docs: https://predge.io/docs#paying
  name: x402
  type: payment
- applies_to: https://app.predge.io/mcp
  authorization_server: https://app.predge.io
  description: 'OAuth 2.1 per the MCP authorization spec: dynamic client registration (RFC 7591) at /oauth/register for public clients, authorization code with mandatory PKCE S256, refresh tokens with rotation.'
  docs: https://predge.io/docs#hosted-mcp
  name: mcp-oauth
  protected_resource_metadata: https://app.predge.io/.well-known/oauth-protected-resource/mcp
  scopes:
  - mcp
  type: oauth2
- applies_to: https://app.predge.io/mcp
  description: 'Personal access token created at app.predge.io/app/agents (starts with pgm_, shown once, up to 10 per account), sent as Authorization: Bearer pgm_...'
  docs: https://predge.io/docs#hosted-mcp
  name: mcp-personal-access-token
  prefix: pgm_
  scheme: bearer
  type: http
slug: predge-io-authentication
source_filename: predge-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://predge.io/docs\n- openapi/predge-io-openapi.yml\n- https://predge.io/.well-known/oauth-protected-resource\nsummary:\n  types:\n  - apiKey\n  - x402\n  - oauth2\n  - http-bearer\n  api_key_in:\n  - header\nschemes:\n- name: predgeKey\n  type: apiKey\n  in: header\n  parameter: x-predge-key\n  description: Predge key (free 30-day pilot key at https://predge.io/start). Optional on the verdict POSTs and on GET /v1/settlement-risk/{market}; required on GET /v1/verdicts/report.\n  sources:\n  - openapi/predge-io-openapi.yml\n  key_management: 'Keys are managed at app.predge.io/developers: up to 5 active, shown once and stored only as a hash; rename, revoke (next request) and rotate with a grace period (24 hours by default).'\n- name: x402\n  type: payment\n  description: 'Keyless pay-per-call: a paid route answers 402 with a PAYMENT-REQUIRED header (x402 v2); the client pays USDC on Base, Solana, Algorand, Arc or Monad\
  \ and repeats the request. No account and no key.'\n  docs: https://predge.io/docs#paying\n- name: mcp-oauth\n  type: oauth2\n  applies_to: https://app.predge.io/mcp\n  description: 'OAuth 2.1 per the MCP authorization spec: dynamic client registration (RFC 7591) at /oauth/register for public clients, authorization code with mandatory PKCE S256, refresh tokens with rotation.'\n  authorization_server: https://app.predge.io\n  protected_resource_metadata: https://app.predge.io/.well-known/oauth-protected-resource/mcp\n  scopes:\n  - mcp\n  docs: https://predge.io/docs#hosted-mcp\n- name: mcp-personal-access-token\n  type: http\n  scheme: bearer\n  applies_to: https://app.predge.io/mcp\n  prefix: pgm_\n  description: 'Personal access token created at app.predge.io/app/agents (starts with pgm_, shown once, up to 10 per account), sent as Authorization: Bearer pgm_...'\n  docs: https://predge.io/docs#hosted-mcp\ndocs: https://predge.io/docs#hosted-mcp\n"
source_yaml_url: https://artifacts.apis.io/predge-io/authentication/predge-io-authentication.yml
summary_line: apiKey/x402/oauth2/http-bearer · 4 schemes
tags:
- Company
- AI Agents
- Payments
- x402
- Prediction Markets
- Polymarket
- Attestation
- Disputes
- Blockchain
- MCP
---
