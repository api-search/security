---
anonymous_access: false
api_key_in: []
api_specs:
- filename: lumitrades-io-badge-api-openapi.yml
  format: yaml
  label: Lumi Trades Badge API
  slug: lumitrades-io-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumitrades-io/openapi/lumitrades-io-badge-api-openapi.yml
- filename: lumitrades-io-health-api-openapi.yml
  format: yaml
  label: Lumi Trades Health API
  slug: lumitrades-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumitrades-io/openapi/lumitrades-io-health-api-openapi.yml
- filename: lumitrades-io-samples-api-openapi.yml
  format: yaml
  label: Lumi Trades Samples API
  slug: lumitrades-io-samples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumitrades-io/openapi/lumitrades-io-samples-api-openapi.yml
- filename: lumitrades-io-seller-monitoring-api-openapi.yml
  format: yaml
  label: Lumi Trades Seller Monitoring API
  slug: lumitrades-io-seller-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumitrades-io/openapi/lumitrades-io-seller-monitoring-api-openapi.yml
- filename: lumitrades-io-trust-api-openapi.yml
  format: yaml
  label: Lumi Trades Trust API
  slug: lumitrades-io-trust-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumitrades-io/openapi/lumitrades-io-trust-api-openapi.yml
- filename: lumitrades-io-trust-feed-api-openapi.yml
  format: yaml
  label: Lumi Trades Trust Feed API
  slug: lumitrades-io-trust-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumitrades-io/openapi/lumitrades-io-trust-feed-api-openapi.yml
auth_types:
- http
- x402-payment
description: ''
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: Lumi Trades Authentication
name_suffix: Authentication
oauth_flows: []
overview: Lumi Trades secures its APIs with http and x402-payment across 5 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Lumi Trades
provider_slug: lumitrades-io
scheme_count: 5
schemes:
- description: Paid routes answer HTTP 402 with an x402 v2 PaymentRequired (body and base64 PAYMENT-REQUIRED header); the client retries with header PAYMENT-SIGNATURE and receives a PAYMENT-RESPONSE header. Accepts USDC on Base, XRP / RLUSD / USDC on the XRP Ledger, USDC on Stellar. Quotes expire after 300s and each invoice can be paid once.
  headers:
  - PAYMENT-REQUIRED
  - PAYMENT-SIGNATURE
  - PAYMENT-RESPONSE
  name: x402
  sources:
  - https://api.lumitrades.io/skill.md
  type: payment
- description: 'Free trial (3 calls per new wallet): send X-Lumi-Trial: 1, sign the extensions["sign-in-with-x"] challenge (x402 SIWX, CAIP-122; EIP-4361 on Base or an XRPL ripple-keypairs signature) and retry with the SIGN-IN-WITH-X header. REST only.'
  headers:
  - X-Lumi-Trial
  - SIGN-IN-WITH-X
  name: siwx-trial
  sources:
  - https://api.lumitrades.io/skill.md
  type: wallet-signature
- description: Owner key, only for owner-only endpoints. Paid endpoints use x402 (see x-payment-info); free endpoints need no auth.
  name: bearer
  scheme: bearer
  sources:
  - openapi/lumitrades-io-openapi.yml
  type: http
- description: Trust data feed API key (lumi_fk_…), from POST /v1/feed/keys after a wallet-signature challenge (GET /v1/feed/challenge?wallet=) or a Feed plan payment; X-Lumi-Key header also accepted.
  key_prefix: lumi_fk_
  name: feedKey
  scheme: bearer
  sources:
  - openapi/lumitrades-io-openapi.yml
  - https://api.lumitrades.io/skill.md
  type: http
- description: Seller monitoring management token (lumi_mt_…), returned once at enrolment (wallet-signed challenge via GET /v1/monitor/challenge, then POST /v1/monitor/enroll).
  key_prefix: lumi_mt_
  name: managementToken
  scheme: bearer
  sources:
  - openapi/lumitrades-io-openapi.yml
  - https://api.lumitrades.io/skill.md
  type: http
slug: lumitrades-io-authentication
source_filename: lumitrades-io-authentication.yml
source_heading: Authentication Profile
source_url: openapi/lumitrades-io-openapi.yml
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://api.lumitrades.io/skill.md\ndocs: https://api.lumitrades.io/skill.md\nsources:\n- openapi/lumitrades-io-openapi.yml\n- https://api.lumitrades.io/skill.md\n- https://lumitrades.io/llms.txt\nsummary:\n  types: [http, x402-payment]\n  model: No account or API key for the public API. Free endpoints need no auth; paid endpoints are authorized per call by an x402 v2 payment (HTTP 402 -> retry with PAYMENT-SIGNATURE). Bearer keys exist only for the trust data feed, seller-monitoring management and owner-only routes.\nschemes:\n- name: x402\n  type: payment\n  description: Paid routes answer HTTP 402 with an x402 v2 PaymentRequired (body and base64 PAYMENT-REQUIRED header); the client retries with header PAYMENT-SIGNATURE and receives a PAYMENT-RESPONSE header. Accepts USDC on Base, XRP / RLUSD / USDC on the XRP Ledger, USDC on Stellar. Quotes expire after 300s and each invoice can be paid once.\n  headers: [PAYMENT-REQUIRED,\
  \ PAYMENT-SIGNATURE, PAYMENT-RESPONSE]\n  sources: [https://api.lumitrades.io/skill.md]\n- name: siwx-trial\n  type: wallet-signature\n  description: 'Free trial (3 calls per new wallet): send X-Lumi-Trial: 1, sign the extensions[\"sign-in-with-x\"] challenge (x402 SIWX, CAIP-122; EIP-4361 on Base or an XRPL ripple-keypairs signature) and retry with the SIGN-IN-WITH-X header. REST only.'\n  headers: [X-Lumi-Trial, SIGN-IN-WITH-X]\n  sources: [https://api.lumitrades.io/skill.md]\n- name: bearer\n  type: http\n  scheme: bearer\n  description: Owner key, only for owner-only endpoints. Paid endpoints use x402 (see x-payment-info); free endpoints need no auth.\n  sources: [openapi/lumitrades-io-openapi.yml]\n- name: feedKey\n  type: http\n  scheme: bearer\n  description: Trust data feed API key (lumi_fk_…), from POST /v1/feed/keys after a wallet-signature challenge (GET /v1/feed/challenge?wallet=) or a Feed plan payment; X-Lumi-Key header also accepted.\n  key_prefix: lumi_fk_\n  sources: [openapi/lumitrades-io-openapi.yml,\
  \ https://api.lumitrades.io/skill.md]\n- name: managementToken\n  type: http\n  scheme: bearer\n  description: Seller monitoring management token (lumi_mt_…), returned once at enrolment (wallet-signed challenge via GET /v1/monitor/challenge, then POST /v1/monitor/enroll).\n  key_prefix: lumi_mt_\n  sources: [openapi/lumitrades-io-openapi.yml, https://api.lumitrades.io/skill.md]\n"
source_yaml_url: https://artifacts.apis.io/lumitrades-io/authentication/lumitrades-io-authentication.yml
summary_line: http/x402-payment · 5 schemes
tags:
- Company
- x402
- AI Agents
- Agentic Payments
- Trust and Safety
- Vendor Verification
- Stablecoins
- XRP Ledger
- Base
- Stellar
- MCP
---
