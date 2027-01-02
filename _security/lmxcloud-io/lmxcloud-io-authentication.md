---
anonymous_access: false
api_key_in: []
api_specs:
- filename: lmxcloud-io-openapi-generated.yml
  format: yaml
  label: LMX Cloud Inference API
  slug: lmx-cloud-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lmxcloud-io/openapi/_ae-authored/lmxcloud-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: LMX Cloud Authentication
name_suffix: Authentication
oauth_flows: []
overview: LMX Cloud declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: LMX Cloud
provider_slug: lmxcloud-io
scheme_count: 3
schemes:
- format: lmx_[32-char-hex]
  header: 'Authorization: Bearer lmx_YOUR_KEY'
  name: bearer
  scheme: bearer
  scope: API keys live under a project; inference and account endpoints
  type: http
- description: Sign-In with Ethereum (EIP-4361) via POST /v1/auth/wallet/nonce and /v1/auth/wallet/verify returns a session_token used as a bearer on account endpoints.
  docs: https://www.lmxcloud.io/docs/wallet-auth
  name: siwe-session
  scheme: bearer
  type: http
- description: Omit Authorization on POST /v1/chat/completions to receive HTTP 402 payment requirements; retry with a PAYMENT-SIGNATURE header (USDC on Base, CDP facilitator, upto scheme).
  docs: https://www.lmxcloud.io/docs/pricing
  name: x402
  type: payment
slug: lmxcloud-io-authentication
source_filename: lmxcloud-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://www.lmxcloud.io/docs/authentication\ndocs: https://www.lmxcloud.io/docs/authentication\nsummary: Bearer API keys (lmx_ + 32 hex) for inference; SIWE wallet sign-in or Clerk email sessions issue session\n  tokens accepted on account endpoints; POST /v1/chat/completions also accepts anonymous x402 USDC payment with\n  no credential.\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  format: lmx_[32-char-hex]\n  header: 'Authorization: Bearer lmx_YOUR_KEY'\n  scope: API keys live under a project; inference and account endpoints\n- name: siwe-session\n  type: http\n  scheme: bearer\n  description: Sign-In with Ethereum (EIP-4361) via POST /v1/auth/wallet/nonce and /v1/auth/wallet/verify returns\n    a session_token used as a bearer on account endpoints.\n  docs: https://www.lmxcloud.io/docs/wallet-auth\n- name: x402\n  type: payment\n  description: Omit Authorization on POST /v1/chat/completions to receive HTTP\
  \ 402 payment requirements; retry with\n    a PAYMENT-SIGNATURE header (USDC on Base, CDP facilitator, upto scheme).\n  docs: https://www.lmxcloud.io/docs/pricing\n"
source_yaml_url: https://artifacts.apis.io/lmxcloud-io/authentication/lmxcloud-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Artificial Intelligence
- Inference
- OpenAI-Compatible
- DePIN
- x402
- MCP
- Crypto Payments
---
