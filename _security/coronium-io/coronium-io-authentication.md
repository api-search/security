---
anonymous_access: false
api_key_in:
- query
api_specs:
- filename: coronium-io-account-api-openapi.yml
  format: yaml
  label: Coronium Account API
  slug: coronium-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coronium-io/openapi/coronium-io-account-api-openapi.yml
- filename: coronium-io-authentication-api-openapi.yml
  format: yaml
  label: Coronium Authentication API
  slug: coronium-io-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coronium-io/openapi/coronium-io-authentication-api-openapi.yml
- filename: coronium-io-coupons-api-openapi.yml
  format: yaml
  label: Coronium Coupons API
  slug: coronium-io-coupons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coronium-io/openapi/coronium-io-coupons-api-openapi.yml
- filename: coronium-io-modem-actions-api-openapi.yml
  format: yaml
  label: Coronium Modem Actions API
  slug: coronium-io-modem-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coronium-io/openapi/coronium-io-modem-actions-api-openapi.yml
- filename: coronium-io-payments-api-openapi.yml
  format: yaml
  label: Coronium Payments API
  slug: coronium-io-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coronium-io/openapi/coronium-io-payments-api-openapi.yml
- filename: coronium-io-pool-gateway-api-openapi.yml
  format: yaml
  label: Coronium Pool Gateway API
  slug: coronium-io-pool-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coronium-io/openapi/coronium-io-pool-gateway-api-openapi.yml
- filename: coronium-io-support-tickets-api-openapi.yml
  format: yaml
  label: Coronium Support Tickets API
  slug: coronium-io-support-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coronium-io/openapi/coronium-io-support-tickets-api-openapi.yml
- filename: coronium-io-tariffs-api-openapi.yml
  format: yaml
  label: Coronium Tariffs API
  slug: coronium-io-tariffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coronium-io/openapi/coronium-io-tariffs-api-openapi.yml
- filename: coronium-io-wallet-auth-api-openapi.yml
  format: yaml
  label: Coronium Wallet Auth API
  slug: coronium-io-wallet-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coronium-io/openapi/coronium-io-wallet-auth-api-openapi.yml
- filename: coronium-io-webhooks-api-openapi.yml
  format: yaml
  label: Coronium Webhooks API
  slug: coronium-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coronium-io/openapi/coronium-io-webhooks-api-openapi.yml
- filename: coronium-io-x402-api-openapi.yml
  format: yaml
  label: Coronium X402 API
  slug: coronium-io-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coronium-io/openapi/coronium-io-x402-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Coronium Authentication
name_suffix: Authentication
oauth_flows: []
overview: Coronium secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Coronium
provider_slug: coronium-io
scheme_count: 2
schemes:
- bearerFormat: JWT
  description: 'Recommended: API key from Dashboard → Account → API Access (or `GET https://api.coronium.io/api/v1/account/api-token` with a login token, no browser needed), or a login token from /get-token. Paste only the token here; Swagger adds Authorization: Bearer automatically.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/coronium-io-openapi.yml
  type: http
- description: 'Backward-compatible alternative to Bearer: pass the dashboard API key or login JWT as ?auth_token=YOUR_TOKEN. Prefer the Authorization header so credentials are not included in URLs.'
  in: query
  name: auth_token
  parameter: auth_token
  sources:
  - openapi/coronium-io-openapi.yml
  type: apiKey
slug: coronium-io-authentication
source_filename: coronium-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/coronium-io-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - query\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: 'Recommended: API key from Dashboard → Account → API Access (or `GET https://api.coronium.io/api/v1/account/api-token`\n    with a login token, no browser needed), or a login token from /get-token. Paste only the\n    token here; Swagger adds Authorization: Bearer automatically.'\n  sources:\n  - openapi/coronium-io-openapi.yml\n- name: auth_token\n  type: apiKey\n  in: query\n  parameter: auth_token\n  description: 'Backward-compatible alternative to Bearer: pass the dashboard API key or login\n    JWT as ?auth_token=YOUR_TOKEN. Prefer the Authorization header so credentials are not included\n    in URLs.'\n  sources:\n  - openapi/coronium-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/coronium-io/authentication/coronium-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Mobile Proxies
- Proxies
- 4G
- 5G
- Web Scraping
- AI Agents
- MCP
- Payments
- x402
---
