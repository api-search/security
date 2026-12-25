---
anonymous_access: false
api_key_in: []
api_specs:
- filename: munition-io-account-api-openapi.yml
  format: yaml
  label: Munition Account API
  slug: munition-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munition-io/openapi/munition-io-account-api-openapi.yml
- filename: munition-io-airports-api-openapi.yml
  format: yaml
  label: Munition Airports API
  slug: munition-io-airports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munition-io/openapi/munition-io-airports-api-openapi.yml
- filename: munition-io-billing-api-openapi.yml
  format: yaml
  label: Munition Billing API
  slug: munition-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munition-io/openapi/munition-io-billing-api-openapi.yml
- filename: munition-io-discovery-api-openapi.yml
  format: yaml
  label: Munition Discovery API
  slug: munition-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munition-io/openapi/munition-io-discovery-api-openapi.yml
- filename: munition-io-files-api-openapi.yml
  format: yaml
  label: Munition Files API
  slug: munition-io-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munition-io/openapi/munition-io-files-api-openapi.yml
- filename: munition-io-flights-api-openapi.yml
  format: yaml
  label: Munition Flights API
  slug: munition-io-flights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munition-io/openapi/munition-io-flights-api-openapi.yml
- filename: munition-io-forms-api-openapi.yml
  format: yaml
  label: Munition Forms API
  slug: munition-io-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munition-io/openapi/munition-io-forms-api-openapi.yml
- filename: munition-io-proxy-api-openapi.yml
  format: yaml
  label: Munition Proxy API
  slug: munition-io-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munition-io/openapi/munition-io-proxy-api-openapi.yml
- filename: munition-io-render-api-openapi.yml
  format: yaml
  label: Munition Render API
  slug: munition-io-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munition-io/openapi/munition-io-render-api-openapi.yml
- filename: munition-io-upload-api-openapi.yml
  format: yaml
  label: Munition Upload API
  slug: munition-io-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munition-io/openapi/munition-io-upload-api-openapi.yml
auth_types:
- http
- payment-header
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: Munition Authentication
name_suffix: Authentication
oauth_flows: []
overview: Munition secures its APIs with http, payment-header, and oauth2 across 5 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Munition
provider_slug: munition-io
scheme_count: 5
schemes:
- description: Anonymous Munition account token created by /v1/accounts/bootstrap.
  name: accountBearer
  scheme: bearer
  sources:
  - openapi/munition-io-openapi.yml
  type: http
- description: Per-form read token (frt_…) returned by POST /v1/forms and POST /v1/mpp/forms.
  name: formReadToken
  scheme: bearer
  sources:
  - openapi/munition-io-openapi.yml
  type: http
- description: 'x402 version 2: an unpaid request gets 402 with a PAYMENT-REQUIRED header; the client signs a USDC payment (EIP-3009 TransferWithAuthorization on Base/Polygon/Arbitrum, or Solana) and resends. "There is no account, no API key and no sign-up: the request itself carries the payment."'
  name: x402
  sources:
  - https://munition.io/docs/payments/x402.md
  type: payment-header
- description: 'MPP routes (/v1/mpp/*) answer without Authorization with a WWW-Authenticate: Payment challenge (valid 5 minutes); the client sends Authorization: Payment with a USDC credential on Base, Polygon or Arbitrum One.'
  name: mpp
  scheme: Payment
  sources:
  - https://munition.io/docs/payments/errors.md
  - https://munition.io/docs/payments/networks.md
  type: http
- description: 'Remote MCP server https://api.munition.io/mcp: OAuth 2.1 (PKCE S256, Client ID Metadata Documents or Dynamic Client Registration); one-screen consent creates an anonymous account. Tokens are short-lived (1 hour) and refreshed with rotating refresh tokens; access tokens only work on https://api.munition.io/mcp.'
  name: mcpOAuth
  scopes_documented: false
  sources:
  - https://munition.io/connect.md
  type: oauth2
slug: munition-io-authentication
source_filename: munition-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://munition.io/docs/payments/errors.md\ndocs: https://munition.io/docs/payments.md\nsee_also:\n- https://munition.io/docs/payments/x402.md\n- https://munition.io/connect.md\nsummary:\n  types: [http, payment-header, oauth2]\n  note: 'Most paid routes need no account or API key - the request carries an x402 payment (PAYMENT-SIGNATURE / PAYMENT-REQUIRED headers) or an MPP `Authorization: Payment` credential. Bearer tokens cover account-balance routes and form answers; the remote MCP server uses OAuth 2.1.'\nschemes:\n- name: accountBearer\n  type: http\n  scheme: bearer\n  description: Anonymous Munition account token created by /v1/accounts/bootstrap.\n  sources: [openapi/munition-io-openapi.yml]\n- name: formReadToken\n  type: http\n  scheme: bearer\n  description: Per-form read token (frt_…) returned by POST /v1/forms and POST /v1/mpp/forms.\n  sources: [openapi/munition-io-openapi.yml]\n- name: x402\n  type: payment-header\n\
  \  description: 'x402 version 2: an unpaid request gets 402 with a PAYMENT-REQUIRED header; the client signs a USDC payment (EIP-3009 TransferWithAuthorization on Base/Polygon/Arbitrum, or Solana) and resends. \"There is no account, no API key and no sign-up: the request itself carries the payment.\"'\n  sources: [https://munition.io/docs/payments/x402.md]\n- name: mpp\n  type: http\n  scheme: Payment\n  description: 'MPP routes (/v1/mpp/*) answer without Authorization with a WWW-Authenticate: Payment challenge (valid 5 minutes); the client sends Authorization: Payment with a USDC credential on Base, Polygon or Arbitrum One.'\n  sources: [https://munition.io/docs/payments/errors.md, https://munition.io/docs/payments/networks.md]\n- name: mcpOAuth\n  type: oauth2\n  description: 'Remote MCP server https://api.munition.io/mcp: OAuth 2.1 (PKCE S256, Client ID Metadata Documents or Dynamic Client Registration); one-screen consent creates an anonymous account. Tokens are short-lived (1 hour)\
  \ and refreshed with rotating refresh tokens; access tokens only work on https://api.munition.io/mcp.'\n  scopes_documented: false\n  sources: [https://munition.io/connect.md]\n"
source_yaml_url: https://artifacts.apis.io/munition-io/authentication/munition-io-authentication.yml
summary_line: http/payment-header/oauth2 · 5 schemes
tags:
- Company
- AI Agents
- MCP
- x402
- Payments
- USDC
- File Upload
- PDF Generation
- Web Search
- Flight Search
---
