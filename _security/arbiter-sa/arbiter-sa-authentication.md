---
anonymous_access: false
api_key_in: []
api_specs:
- filename: arbiter-sa-openapi-generated.yml
  format: yaml
  label: Ahkam Knowledge REST API
  slug: ahkam-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arbiter-sa/openapi/_ae-authored/arbiter-sa-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Arbiter Authentication
name_suffix: Authentication
oauth_flows: []
overview: Arbiter declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Arbiter
provider_slug: arbiter-sa
scheme_count: 3
schemes:
- bearer_accepted: false
  canonical: canonical = METHOD + "\n" + PATH + "\n" + X-Partner-Ts + "\n" + X-Partner-Nonce + "\n" + hex(SHA-256(body))
  clock_skew_seconds: 300
  evidence: 'التوثيق: HMAC-SHA256'
  header: X-Partner-Id, X-Partner-Key-Id, X-Partner-Ts, X-Partner-Nonce, X-Partner-Sig
  key_rotation: two active keys (k1, k2)
  location: header
  name: HMAC-SHA256
  nonce_window: 10 minutes
  surface: Ahkam REST /api/v1
  type: hmac
- evidence: 'Authorization: Bearer <consumer>.<k1|k2>.<secret>'
  format: <consumer>.<k1|k2>.<secret>
  issuance: keys issued per consumer after a reviewed request; never automatically
  name: Ahkam consumer key
  scheme: bearer
  surface: Ahkam MCP server
  type: http
- access_token_ttl: 1 hour
  authorization_servers:
  - https://ahkam.arbiter.sa
  - https://law.arbiter.sa
  dynamic_client_registration: true
  flows:
  - authorizationCode
  name: OAuth 2.1 (account sign-in)
  pkce: S256
  refresh_token: rotating
  resource_indicators: true
  scopes:
  - ahkam
  - statutes
  surface: Ahkam MCP server and Saudi Law Portal MCP server
  type: oauth2
slug: arbiter-sa-authentication
source_filename: arbiter-sa-authentication.yml
source_heading: Authentication Profile
source_url: https://ahkam.arbiter.sa/developers/rest
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local) + enrichment pass\nsource: https://ahkam.arbiter.sa/developers/rest\nsources:\n- https://ahkam.arbiter.sa/developers/rest\n- https://ahkam.arbiter.sa/developers\n- https://law.arbiter.sa/developers\n- https://mcp.ahkam.arbiter.sa/.well-known/oauth-protected-resource\nschemes:\n- type: hmac\n  name: HMAC-SHA256\n  surface: Ahkam REST /api/v1\n  evidence: 'التوثيق: HMAC-SHA256'\n  location: header\n  header: X-Partner-Id, X-Partner-Key-Id, X-Partner-Ts, X-Partner-Nonce, X-Partner-Sig\n  canonical: canonical = METHOD + \"\\n\" + PATH + \"\\n\" + X-Partner-Ts + \"\\n\" + X-Partner-Nonce + \"\\n\" + hex(SHA-256(body))\n  clock_skew_seconds: 300\n  nonce_window: 10 minutes\n  key_rotation: two active keys (k1, k2)\n  bearer_accepted: false\n- type: http\n  scheme: bearer\n  name: Ahkam consumer key\n  surface: Ahkam MCP server\n  format: <consumer>.<k1|k2>.<secret>\n  evidence: 'Authorization:\
  \ Bearer <consumer>.<k1|k2>.<secret>'\n  issuance: keys issued per consumer after a reviewed request; never automatically\n- type: oauth2\n  name: OAuth 2.1 (account sign-in)\n  surface: Ahkam MCP server and Saudi Law Portal MCP server\n  flows:\n  - authorizationCode\n  pkce: S256\n  dynamic_client_registration: true\n  resource_indicators: true\n  access_token_ttl: 1 hour\n  refresh_token: rotating\n  authorization_servers:\n  - https://ahkam.arbiter.sa\n  - https://law.arbiter.sa\n  scopes:\n  - ahkam\n  - statutes\nsummary: REST is HMAC-only (no Bearer); MCP accepts a consumer Bearer key or OAuth 2.1 account sign-in. Health is unsigned.\ndocs: https://ahkam.arbiter.sa/developers/rest\n"
source_yaml_url: https://artifacts.apis.io/arbiter-sa/authentication/arbiter-sa-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Legal
- Legal Research
- Court Rulings
- Saudi Arabia
- MCP
- Artificial Intelligence
- Regulations
---
