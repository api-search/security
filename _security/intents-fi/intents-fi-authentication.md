---
anonymous_access: false
api_key_in: []
api_specs:
- filename: intents-fi-openapi-generated.yml
  format: yaml
  label: Intents Checkout API
  slug: intents-fi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intents-fi/openapi/_ae-authored/intents-fi-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Intents Checkout Authentication
name_suffix: Authentication
oauth_flows: []
overview: Intents Checkout declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Intents Checkout
provider_slug: intents-fi
scheme_count: 2
schemes:
- evidence: 'Send a key as authorization: Bearer <key> .'
  header: Authorization
  how_to_obtain: Create a secret key (ik_…) in the dashboard; the prefix (ik_test_ or ik_live_) determines mode.
  location: header
  name: Intents secret key
  type: http-bearer
- authorize_url: /oauth/authorize
  evidence: The server follows the MCP authorization spec, so a client that supports it signs in by itself.
  header: Authorization
  how_to_obtain: Sign in to dashboard.intents.fi, choose account and mode, allow scopes; the client receives an access token (1 hour) and a refresh token (30 days).
  location: header
  name: MCP OAuth 2.1
  scopes:
  - checkout:read
  - checkout:write
  - route
  - docs
  - swap
  token_url: /oauth/token
  type: oauth2
slug: intents-fi-authentication
source_filename: intents-fi-authentication.yml
source_heading: Authentication Profile
source_url: https://intents.fi/docs/get-started
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://intents.fi/docs/get-started\nsources:\n- https://intents.fi/docs/get-started\n- https://intents.fi/docs/mcp/authentication\n- https://intents.fi/accept\n- https://intents.fi/docs/api/post-connect-token\nschemes:\n- type: http-bearer\n  name: Intents secret key\n  evidence: 'Send a key as authorization: Bearer <key> .'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a secret key (ik_…) in the dashboard; the prefix (ik_test_ or ik_live_) determines mode.\n- type: oauth2\n  name: MCP OAuth 2.1\n  evidence: The server follows the MCP authorization spec, so a client that supports it signs in by itself.\n  location: header\n  header: Authorization\n  token_url: /oauth/token\n  authorize_url: /oauth/authorize\n  scopes:\n  - checkout:read\n  - checkout:write\n  - route\n  - docs\n  - swap\n  how_to_obtain: Sign in to dashboard.intents.fi, choose account and\
  \ mode, allow scopes; the client receives an access token (1 hour) and a refresh\n    token (30 days).\ndocs: https://intents.fi/docs/get-started\n"
source_yaml_url: https://artifacts.apis.io/intents-fi/authentication/intents-fi-authentication.yml
summary_line: 2 schemes
tags:
- Payments
- Cryptocurrency
- Checkout
- Swap
- Non-custodial
- Settlement
- Developer Tools
---
