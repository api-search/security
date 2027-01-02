---
anonymous_access: false
api_key_in: []
api_specs:
- filename: bitpal-io-checkout-sessions-api-openapi.yml
  format: yaml
  label: BitPal Checkout sessions API
  slug: bitpal-io-checkout-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpal-io/openapi/bitpal-io-checkout-sessions-api-openapi.yml
- filename: bitpal-io-customers-api-openapi.yml
  format: yaml
  label: BitPal Customers API
  slug: bitpal-io-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpal-io/openapi/bitpal-io-customers-api-openapi.yml
- filename: bitpal-io-events-api-openapi.yml
  format: yaml
  label: BitPal Events API
  slug: bitpal-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpal-io/openapi/bitpal-io-events-api-openapi.yml
- filename: bitpal-io-payment-links-api-openapi.yml
  format: yaml
  label: BitPal Payment links API
  slug: bitpal-io-payment-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpal-io/openapi/bitpal-io-payment-links-api-openapi.yml
- filename: bitpal-io-products-prices-api-openapi.yml
  format: yaml
  label: BitPal Products & prices API
  slug: bitpal-io-products-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpal-io/openapi/bitpal-io-products-prices-api-openapi.yml
- filename: bitpal-io-reports-api-openapi.yml
  format: yaml
  label: BitPal Reports API
  slug: bitpal-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpal-io/openapi/bitpal-io-reports-api-openapi.yml
- filename: bitpal-io-sandbox-api-openapi.yml
  format: yaml
  label: BitPal Sandbox API
  slug: bitpal-io-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpal-io/openapi/bitpal-io-sandbox-api-openapi.yml
- filename: bitpal-io-webhook-endpoints-api-openapi.yml
  format: yaml
  label: BitPal Webhook endpoints API
  slug: bitpal-io-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpal-io/openapi/bitpal-io-webhook-endpoints-api-openapi.yml
- filename: bitpal-io-webhook-events-api-openapi.yml
  format: yaml
  label: BitPal Webhook events API
  slug: bitpal-io-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpal-io/openapi/bitpal-io-webhook-events-api-openapi.yml
- filename: bitpal-io-x402-api-openapi.yml
  format: yaml
  label: BitPal X402 API
  slug: bitpal-io-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitpal-io/openapi/bitpal-io-x402-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: BitPal Authentication
name_suffix: Authentication
oauth_flows: []
overview: BitPal secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: BitPal
provider_slug: bitpal-io
scheme_count: 1
schemes:
- bearerFormat: bp_test_… / bp_live_…
  description: Secret API key from Console → Developers → API Keys. Server-side only. The prefix selects test or live mode.
  name: apiKey
  scheme: bearer
  sources:
  - openapi/bitpal-io-openapi.yml
  type: http
slug: bitpal-io-authentication
source_filename: bitpal-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://bitpal.io/docs/md/quickstart.md\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: bp_test_… / bp_live_…\n  description: Secret API key from Console → Developers → API Keys. Server-side only. The prefix selects test or live mode.\n  sources:\n  - openapi/bitpal-io-openapi.yml\ndocs: https://bitpal.io/docs/md/quickstart.md\nderived_from: openapi/bitpal-io-openapi.yml\nnotes:\n- 'Send Authorization: Bearer bp_test_… or bp_live_…; test and live share https://api.bitpal.io and the key prefix selects the mode (openapi servers[] description).'\n- Test keys accept only testnet chain values; live keys only mainnet (llms.txt rule 8).\n- A consoleSession bearer scheme exists for Console-only operations and is not available to API keys (openapi securitySchemes.consoleSession).\n- 'Webhooks are signed with a whsec_ secret: HMAC-SHA256 of \"<X-Webhook-Timestamp>.<raw body>\"\
  \ in X-Webhook-Signature-256 (https://bitpal.io/docs/md/webhooks.md).'\n- The MCP server accepts an optional bp_test_ key as a Bearer header; live keys are rejected (https://bitpal.io/docs/md/ai.md).\n"
source_yaml_url: https://artifacts.apis.io/bitpal-io/authentication/bitpal-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Payments
- Cryptocurrency
- Stablecoins
- Checkout
- x402
- Webhook
- MCP
---
