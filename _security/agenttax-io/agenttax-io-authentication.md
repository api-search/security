---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: agenttax-io-api-keys-api-openapi.yml
  format: yaml
  label: AgentTax API Keys API
  slug: agenttax-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-api-keys-api-openapi.yml
- filename: agenttax-io-auth-api-openapi.yml
  format: yaml
  label: AgentTax Auth API
  slug: agenttax-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-auth-api-openapi.yml
- filename: agenttax-io-capital-gains-api-openapi.yml
  format: yaml
  label: AgentTax Capital Gains API
  slug: agenttax-io-capital-gains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-capital-gains-api-openapi.yml
- filename: agenttax-io-discovery-api-openapi.yml
  format: yaml
  label: AgentTax Discovery API
  slug: agenttax-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-discovery-api-openapi.yml
- filename: agenttax-io-export-api-openapi.yml
  format: yaml
  label: AgentTax Export API
  slug: agenttax-io-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-export-api-openapi.yml
- filename: agenttax-io-network-api-openapi.yml
  format: yaml
  label: AgentTax Network API
  slug: agenttax-io-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-network-api-openapi.yml
- filename: agenttax-io-nexus-api-openapi.yml
  format: yaml
  label: AgentTax Nexus API
  slug: agenttax-io-nexus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-nexus-api-openapi.yml
- filename: agenttax-io-onboarding-api-openapi.yml
  format: yaml
  label: AgentTax Onboarding API
  slug: agenttax-io-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-onboarding-api-openapi.yml
- filename: agenttax-io-partners-api-openapi.yml
  format: yaml
  label: AgentTax Partners API
  slug: agenttax-io-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-partners-api-openapi.yml
- filename: agenttax-io-pricing-api-openapi.yml
  format: yaml
  label: AgentTax Pricing API
  slug: agenttax-io-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-pricing-api-openapi.yml
- filename: agenttax-io-rates-api-openapi.yml
  format: yaml
  label: AgentTax Rates API
  slug: agenttax-io-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-rates-api-openapi.yml
- filename: agenttax-io-tax-calculation-api-openapi.yml
  format: yaml
  label: AgentTax Tax Calculation API
  slug: agenttax-io-tax-calculation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-tax-calculation-api-openapi.yml
- filename: agenttax-io-transactions-api-openapi.yml
  format: yaml
  label: AgentTax Transactions API
  slug: agenttax-io-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-transactions-api-openapi.yml
- filename: agenttax-io-usage-api-openapi.yml
  format: yaml
  label: AgentTax Usage API
  slug: agenttax-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-usage-api-openapi.yml
- filename: agenttax-io-verification-api-openapi.yml
  format: yaml
  label: AgentTax Verification API
  slug: agenttax-io-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-verification-api-openapi.yml
- filename: agenttax-io-wallets-api-openapi.yml
  format: yaml
  label: AgentTax Wallets API
  slug: agenttax-io-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenttax-io/openapi/agenttax-io-wallets-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: AgentTax Authentication
name_suffix: Authentication
oauth_flows: []
overview: AgentTax secures its APIs with apiKey and http across 4 declared security schemes, as derived from its OpenAPI definitions.
provider_name: AgentTax
provider_slug: agenttax-io
scheme_count: 4
schemes:
- bearerFormat: atx_live_<32 hex chars>
  description: 'Live API key obtained via signup at /api/v1/auth/signup. Sent as `Authorization: Bearer atx_live_…`. Rate-limited per tier.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/agenttax-io-openapi.yml
  type: http
- description: 'The same live API key as `apiKey`, sent as `X-API-Key: atx_live_…`. This is the form the docs and the official SDKs use.'
  in: header
  name: apiKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/agenttax-io-openapi.yml
  type: apiKey
- description: Per-call USDC payment via x402 protocol. Pays $0.005 USDC on Base mainnet via the configured facilitator. No signup required.
  in: header
  name: x402
  parameter: X-PAYMENT
  sources:
  - openapi/agenttax-io-openapi.yml
  type: apiKey
- description: 'Inbound partner webhook authentication. Carries `t=<unix-seconds>,v1=<hex>` where v1 = HMAC-SHA256(shared_secret, raw_body). ±5-minute clock skew tolerance.


    MUST be sent alongside three additional headers (treated as part of the auth scheme):

    - `X-AgentTax-Partner`: partner slug (e.g. `invoica`)

    - `X-AgentTax-Nonce`: 8-128 char unique-per-request token (replay-rejected within tolerance window)

    - '
  in: header
  name: partnerWebhookSignature
  parameter: X-AgentTax-Signature
  sources:
  - openapi/agenttax-io-openapi.yml
  type: apiKey
slug: agenttax-io-authentication
source_filename: agenttax-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://www.agenttax.io/api-docs\n- https://www.agenttax.io/security\n- openapi/agenttax-io-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: atx_live_<32 hex chars>\n  description: 'Live API key obtained via signup at /api/v1/auth/signup. Sent as `Authorization: Bearer atx_live_…`.\n    Rate-limited per tier.'\n  sources:\n  - openapi/agenttax-io-openapi.yml\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: 'The same live API key as `apiKey`, sent as `X-API-Key: atx_live_…`. This is the form the docs and\n    the official SDKs use.'\n  sources:\n  - openapi/agenttax-io-openapi.yml\n- name: x402\n  type: apiKey\n  in: header\n  parameter: X-PAYMENT\n  description: Per-call USDC payment via x402 protocol. Pays $0.005 USDC on Base mainnet via the configured facilitator.\n    No\
  \ signup required.\n  sources:\n  - openapi/agenttax-io-openapi.yml\n- name: partnerWebhookSignature\n  type: apiKey\n  in: header\n  parameter: X-AgentTax-Signature\n  description: 'Inbound partner webhook authentication. Carries `t=<unix-seconds>,v1=<hex>` where v1 = HMAC-SHA256(shared_secret,\n    raw_body). ±5-minute clock skew tolerance.\n\n\n    MUST be sent alongside three additional headers (treated as part of the auth scheme):\n\n    - `X-AgentTax-Partner`: partner slug (e.g. `invoica`)\n\n    - `X-AgentTax-Nonce`: 8-128 char unique-per-request token (replay-rejected within tolerance window)\n\n    - '\n  sources:\n  - openapi/agenttax-io-openapi.yml\ndocs: https://www.agenttax.io/security\nnotes:\n- 'Security page: \"API keys use the atx_live_ prefix and are stored as HMAC-SHA-256 hashes keyed with a server-side\n  secret. The raw key is shown once at creation and cannot be retrieved afterward.\"'\n- 'Security page: \"Keys are passed via the X-API-Key header or Authorization:\
  \ Bearer header.\"'\n- x402 pay-per-call ($0.005 USDC on Base) requires no account; demo mode (no key) is limited to 10 calls a day per\n  IP.\n- 'API Reference: \"Test mode ( atx_test_ prefixed keys) is on the roadmap.\"'\n"
source_yaml_url: https://artifacts.apis.io/agenttax-io/authentication/agenttax-io-authentication.yml
summary_line: apiKey/http · 4 schemes
tags:
- Company
- Tax
- Sales Tax
- Capital Gains
- AI Agents
- Agentic Commerce
- x402
- MCP
- Payments
- Compliance
---
