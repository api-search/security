---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: pindataapi-com-airbnb-boutique-stays-markets-api-openapi.yml
  format: yaml
  label: PinData API Airbnb Boutique Stays & Markets API
  slug: pindataapi-com-airbnb-boutique-stays-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pindataapi-com/openapi/pindataapi-com-airbnb-boutique-stays-markets-api-openapi.yml
- filename: pindataapi-com-creator-boards-profiles-api-openapi.yml
  format: yaml
  label: PinData API Creator Boards & Profiles API
  slug: pindataapi-com-creator-boards-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pindataapi-com/openapi/pindataapi-com-creator-boards-profiles-api-openapi.yml
- filename: pindataapi-com-pinterest-visual-pins-palette-api-openapi.yml
  format: yaml
  label: PinData API Pinterest Visual Pins & Palette API
  slug: pindataapi-com-pinterest-visual-pins-palette-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pindataapi-com/openapi/pindataapi-com-pinterest-visual-pins-palette-api-openapi.yml
- filename: pindataapi-com-system-telemetry-api-openapi.yml
  format: yaml
  label: PinData API System & Telemetry API
  slug: pindataapi-com-system-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pindataapi-com/openapi/pindataapi-com-system-telemetry-api-openapi.yml
- filename: pindataapi-com-visual-discovery-api-openapi.yml
  format: yaml
  label: PinData API Visual Discovery API
  slug: pindataapi-com-visual-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pindataapi-com/openapi/pindataapi-com-visual-discovery-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
- x402
description: PinData API authenticates requests using an API key passed in the x‑api‑key header or as a Bearer token.
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: PinData API Authentication
name_suffix: Authentication
oauth_flows: []
overview: PinData API secures its APIs with apiKey, http, oauth2, and x402 across 4 declared security schemes, as derived from its OpenAPI definitions.
provider_name: PinData API
provider_slug: pindataapi-com
scheme_count: 4
schemes:
- evidence: 'Pass your key in the x-api-key request header or Authorization: Bearer pn_live_... .'
  header: x-api-key
  how_to_obtain: Sign up with Google or email; your first API key (pn_live_…) is minted automatically in 3 seconds.
  location: header
  name: x-api-key
  spec_scheme: ApiKeyHeader
  type: apiKey
- evidence: 'Pass your key in the x-api-key request header or Authorization: Bearer pn_live_... .'
  header: Authorization
  how_to_obtain: Sign up with Google or email; your first API key (pn_live_…) is minted automatically in 3 seconds.
  location: header
  name: Bearer
  note: The OpenAPI BearerAuth scheme also accepts an OAuth 2.1 access token issued by https://mcp.pindataapi.com.
  spec_scheme: BearerAuth
  type: http-bearer
- evidence: Call https://api.pindataapi.com/v1/* (or /x402/v1/*) with no API key, sign the HTTP 402 PAYMENT-REQUIRED challenge for $0.002 Base USDC
  how_to_obtain: 'No signup: a wallet on Base Mainnet (eip155:8453) holding USDC.'
  location: header
  name: x402
  source: https://pindataapi.com/llms.txt
  type: x402
- authorizationUrl: https://mcp.pindataapi.com/oauth/authorize
  flows:
  - authorization_code
  - refresh_token
  name: mcp-oauth2
  note: Applies to the remote MCP server (Claude Web / ChatGPT connectors).
  pkce: S256
  registrationUrl: https://mcp.pindataapi.com/oauth/register
  scopes:
  - mcp:tools:read
  source: https://mcp.pindataapi.com/.well-known/oauth-authorization-server
  tokenUrl: https://mcp.pindataapi.com/oauth/token
  type: oauth2
slug: pindataapi-com-authentication
source_filename: pindataapi-com-authentication.yml
source_heading: Authentication Profile
source_url: https://pindataapi.com/guides/pinterest-api-pricing
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://pindataapi.com/guides/pinterest-api-pricing\nsources:\n- https://pindataapi.com/guides/pinterest-api-pricing\n- https://pindataapi.com/guides/pinterest-board-and-pin-metadata-json-python\n- https://pindataapi.com/docs\n- https://pindataapi.com/llms.txt\n- https://mcp.pindataapi.com/.well-known/oauth-authorization-server\n- openapi/pindataapi-com-openapi.yml\ndescription: PinData API authenticates requests using an API key passed in the x‑api‑key header or as a Bearer token.\nschemes:\n- type: apiKey\n  name: x-api-key\n  evidence: 'Pass your key in the x-api-key request header or Authorization: Bearer pn_live_... .'\n  location: header\n  header: x-api-key\n  how_to_obtain: Sign up with Google or email; your first API key (pn_live_…) is minted automatically in 3 seconds.\n  spec_scheme: ApiKeyHeader\n- type: http-bearer\n  name: Bearer\n  evidence: 'Pass your key in the\
  \ x-api-key request header or Authorization: Bearer pn_live_... .'\n  location: header\n  header: Authorization\n  how_to_obtain: Sign up with Google or email; your first API key (pn_live_…) is minted automatically in 3 seconds.\n  spec_scheme: BearerAuth\n  note: The OpenAPI BearerAuth scheme also accepts an OAuth 2.1 access token issued by https://mcp.pindataapi.com.\n- type: x402\n  name: x402\n  location: header\n  evidence: Call https://api.pindataapi.com/v1/* (or /x402/v1/*) with no API key, sign the HTTP 402 PAYMENT-REQUIRED challenge for $0.002 Base USDC\n  how_to_obtain: 'No signup: a wallet on Base Mainnet (eip155:8453) holding USDC.'\n  source: https://pindataapi.com/llms.txt\n- type: oauth2\n  name: mcp-oauth2\n  flows:\n  - authorization_code\n  - refresh_token\n  pkce: S256\n  scopes:\n  - mcp:tools:read\n  authorizationUrl: https://mcp.pindataapi.com/oauth/authorize\n  tokenUrl: https://mcp.pindataapi.com/oauth/token\n  registrationUrl: https://mcp.pindataapi.com/oauth/register\n\
  \  note: Applies to the remote MCP server (Claude Web / ChatGPT connectors).\n  source: https://mcp.pindataapi.com/.well-known/oauth-authorization-server\ndocs: https://pindataapi.com/guides/pinterest-api-pricing\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  - x402\n  api_key_in:\n  - header\nkey_prefix: pn_live_\nnote: The OpenAPI scheme description says 3,000 free credits on sign-up while the pricing page, llms.txt and SKILL.md say 1,500 Free Credits ($0.15) -- the provider own sources disagree.\n"
source_yaml_url: https://artifacts.apis.io/pindataapi-com/authentication/pindataapi-com-authentication.yml
summary_line: apiKey/http/oauth2/x402 · 4 schemes
tags:
- Company
- Pinterest
- Visual Search
- Color Palettes
- Short-Term Rental
- Travel Data
- MCP
- x402
- Web Data
---
