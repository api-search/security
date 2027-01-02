---
anonymous_access: false
api_key_in: []
api_specs:
- filename: asyncapi.json
  format: json
  label: NinjaTrader WebSocket API
  slug: ninjatrader-websocket-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/ninjatrader/asyncapi/asyncapi.json
- filename: ninjatrader-openapi-generated.yml
  format: yaml
  label: NinjaTrader API
  slug: ninjatrader-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ninjatrader/openapi/_ae-authored/ninjatrader-openapi-generated.yml
auth_types: []
description: Authentication methods for NinjaTrader APIs
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: NinjaTrader Authentication
name_suffix: Authentication
oauth_flows: []
overview: NinjaTrader declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: NinjaTrader
provider_slug: ninjatrader
scheme_count: 2
schemes:
- evidence: Your client then sends that token on every request using the `Bearer` authentication scheme.
  header: Authorization
  how_to_obtain: Obtain an access token via the `accessTokenRequest` operation (Trade API) or via OAuth authorization‑code flow (OAuth Integration).
  location: header
  name: Bearer
  type: http-bearer
- authorize_url: https://trader.tradovate.com/oauth
  evidence: If your application authenticates other users, it can delegate authentication to NinjaTrader via OAuth instead of handling their credentials directly.
  flows:
  - authorization_code
  how_to_obtain: Register a client to receive a `client_id` and `client_secret`, then follow the three‑step authorization‑code flow described on the OAuth Integration page.
  name: OAuth2 Authorization Code
  type: oauth2
slug: ninjatrader-authentication
source_filename: ninjatrader-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.ninjatrader.com/api/authentication.md
source_yaml: "generated: '2026-12-17'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.ninjatrader.com/api/authentication.md\nsources:\n- https://docs.ninjatrader.com/api/authentication.md\n- https://docs.ninjatrader.com/api/oauth.md\n- https://docs.ninjatrader.com/market-data/authentication.md\n- https://docs.ninjatrader.com/mcp/authentication.md\ndescription: Authentication methods for NinjaTrader APIs\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Your client then sends that token on every request using the `Bearer` authentication scheme.\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain an access token via the `accessTokenRequest` operation (Trade API) or via OAuth authorization‑code flow (OAuth Integration).\n- type: oauth2\n  name: OAuth2 Authorization Code\n  evidence: If your application authenticates other users, it can delegate authentication to NinjaTrader via OAuth instead of handling their credentials\n  \
  \  directly.\n  flows:\n  - authorization_code\n  authorize_url: https://trader.tradovate.com/oauth\n  how_to_obtain: Register a client to receive a `client_id` and `client_secret`, then follow the three‑step authorization‑code flow described\n    on the OAuth Integration page.\ndocs: https://docs.ninjatrader.com/api/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/ninjatrader/authentication/ninjatrader-authentication.yml
summary_line: 2 schemes
tags:
- Futures
- Brokerage
- Trading Platform
- Market Data
- Simulation
- Education
- Perpetual Futures
- Mobile App
---
