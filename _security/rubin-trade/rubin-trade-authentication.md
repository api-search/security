---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rubin-trade-openapi-generated.yml
  format: yaml
  label: Rubin API
  slug: rubin-trade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rubin-trade/openapi/_ae-authored/rubin-trade-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Rubin Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rubin declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Rubin
provider_slug: rubin-trade
scheme_count: 3
schemes:
- authorize_url: /authorize
  evidence: 'The Rubin MCP server is an OAuth 2.1 authorization server for its own resource: authorization code with PKCE ( S256 ), dynamic client registration and public clients without a secret.'
  flows:
  - authorization_code
  how_to_obtain: Dynamic client registration via POST /register, then start the flow with GET /authorize using PKCE.
  name: Rubin MCP OAuth
  type: oauth2
- evidence: Every Onramp endpoint that touches a customer is authorized by a signature of the customer's Rubin key.
  header: x-onramp-signature
  how_to_obtain: Build the signed message as described, compute the digest, sign with secp256k1, and encode the signature as base64 (cosmos) or 0x‑prefixed hex (evm).
  location: header
  name: Onramp request signature
  type: other
- evidence: Every customer endpoint is authorized by a signature of the customer's key.
  header: x-processing-signature
  how_to_obtain: Build the signed message as described, compute the digest, sign with secp256k1, and encode the signature as base64 (cosmos) or 0x‑prefixed hex (evm).
  location: header
  name: Cards processing request signature
  type: other
slug: rubin-trade-authentication
source_filename: rubin-trade-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.rubin.trade/agents/oauth
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.rubin.trade/agents/oauth\nsources:\n- https://docs.rubin.trade/agents/oauth\n- https://docs.rubin.trade/onramp/authentication\n- https://docs.rubin.trade/cards/keys\nschemes:\n- type: oauth2\n  name: Rubin MCP OAuth\n  evidence: 'The Rubin MCP server is an OAuth 2.1 authorization server for its own resource: authorization code with PKCE ( S256 ), dynamic client\n    registration and public clients without a secret.'\n  flows:\n  - authorization_code\n  authorize_url: /authorize\n  how_to_obtain: Dynamic client registration via POST /register, then start the flow with GET /authorize using PKCE.\n- type: other\n  name: Onramp request signature\n  evidence: Every Onramp endpoint that touches a customer is authorized by a signature of the customer's Rubin key.\n  location: header\n  header: x-onramp-signature\n  how_to_obtain: Build the signed message as described, compute\
  \ the digest, sign with secp256k1, and encode the signature as base64 (cosmos) or\n    0x‑prefixed hex (evm).\n- type: other\n  name: Cards processing request signature\n  evidence: Every customer endpoint is authorized by a signature of the customer's key.\n  location: header\n  header: x-processing-signature\n  how_to_obtain: Build the signed message as described, compute the digest, sign with secp256k1, and encode the signature as base64 (cosmos) or\n    0x‑prefixed hex (evm).\ndocs: https://docs.rubin.trade/agents/oauth\n"
source_yaml_url: https://artifacts.apis.io/rubin-trade/authentication/rubin-trade-authentication.yml
summary_line: 3 schemes
tags:
- Decentralized Exchange
- Crypto Futures
- Spot Trading
- Trading API
- Market Making
---
