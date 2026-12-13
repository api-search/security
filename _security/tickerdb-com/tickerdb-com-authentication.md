---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tickerdb-com-x402-api-openapi.yml
  format: yaml
  label: TickerDB X402 API
  slug: tickerdb-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerdb-com/openapi/tickerdb-com-x402-api-openapi.yml
auth_types: []
description: Authentication methods as documented on TickerDB pages.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: TickerDB Authentication
name_suffix: Authentication
oauth_flows: []
overview: TickerDB declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: TickerDB
provider_slug: tickerdb-com
scheme_count: 2
schemes:
- evidence: Send your API key as a Bearer token on every request Every API request carries your key in the Authorization header.
  header: Authorization
  how_to_obtain: Create an API key under Dashboard → API keys or via device login flow.
  location: header
  name: Bearer
  type: http-bearer
- authorize_url: https://api.tickerdb.com/v1/auth/device
  evidence: Device login follows the OAuth 2.0 Device Authorization Grant (RFC 8628), the same flow as gh auth login.
  how_to_obtain: POST to /v1/auth/device to get a device_code and user_code, have the user approve at the verification_uri, then poll /v1/auth/device/token to receive an api_key.
  name: Device Authorization Grant
  token_url: https://api.tickerdb.com/v1/auth/device/token
  type: oauth2
slug: tickerdb-com-authentication
source_filename: tickerdb-com-authentication.yml
source_heading: Authentication Profile
source_url: https://tickerdb.com/docs/authentication
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://tickerdb.com/docs/authentication\nsources:\n- https://tickerdb.com/docs/authentication\n- https://tickerdb.com/how-does-tickerdb-help-agents-use-fewer-tokens\ndescription: Authentication methods as documented on TickerDB pages.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Send your API key as a Bearer token on every request Every API request carries your key in the Authorization header.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key under Dashboard → API keys or via device login flow.\n- type: oauth2\n  name: Device Authorization Grant\n  evidence: Device login follows the OAuth 2.0 Device Authorization Grant (RFC 8628), the same flow as gh auth login.\n  token_url: https://api.tickerdb.com/v1/auth/device/token\n  authorize_url: https://api.tickerdb.com/v1/auth/device\n  how_to_obtain: POST to /v1/auth/device to get a device_code\
  \ and user_code, have the user approve at the verification_uri, then poll /v1/auth/device/token\n    to receive an api_key.\ndocs: https://tickerdb.com/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/tickerdb-com/authentication/tickerdb-com-authentication.yml
summary_line: 2 schemes
tags:
- Finance
- Artificial Intelligence
- Market Data
- Stocks
- Cryptocurrency
---
