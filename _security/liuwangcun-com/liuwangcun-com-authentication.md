---
anonymous_access: true
api_key_in: []
api_specs:
- filename: liuwangcun-com-guijian-api-openapi.yml
  format: yaml
  label: Liuwangcun Digital Assets Guijian API
  slug: liuwangcun-com-guijian-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liuwangcun-com/openapi/liuwangcun-com-guijian-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Liuwangcun Digital Assets Authentication
name_suffix: Authentication
oauth_flows: []
overview: Liuwangcun Digital Assets declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Liuwangcun Digital Assets
provider_slug: liuwangcun-com
scheme_count: 2
schemes:
- description: Free tools need no credential (auth.md).
  name: anonymous
  type: none
- challenge_header: Payment-Needed
  description: 'Paid tools: first request returns 402; retry with payment-proof after paying via Alipay A402 (CNY) or x402 (USDC on Base).'
  evidence: https://api.liuwangcun.com/auth.md
  header: payment-proof
  name: http-402-payment-proof
  type: payment
slug: liuwangcun-com-authentication
source_filename: liuwangcun-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Liuwangcun Digital Assets authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://api.liuwangcun.com/auth.md\ndocs: https://api.liuwangcun.com/auth.md\nsummary: No API key, OAuth or login. Free tools are anonymous; paid tools answer HTTP 402 with a Payment-Needed header and are replayed with a payment-proof header (or payment_proof MCP argument) after\n  Alipay A402 or x402 payment. RFC 8414 / RFC 9728 metadata is published to describe this payment-proof model.\nschemes:\n- name: anonymous\n  type: none\n  description: Free tools need no credential (auth.md).\n- name: http-402-payment-proof\n  type: payment\n  header: payment-proof\n  challenge_header: Payment-Needed\n  description: 'Paid tools: first request returns 402; retry with payment-proof after paying via Alipay A402 (CNY) or x402 (USDC on Base).'\n  evidence: https://api.liuwangcun.com/auth.md\nmetadata:\n  authorization_server: https://api.liuwangcun.com/.well-known/oauth-authorization-server\n\
  \  protected_resource: https://api.liuwangcun.com/.well-known/oauth-protected-resource\n  scopes_supported:\n  - tools.read\n  - tools.paid\n  - compliance.check\n  grant_types_supported:\n  - client_credentials\n  - urn:ietf:params:oauth:grant-type:jwt-bearer\n  note: The authorization-server document points its token endpoint at /pass and states the token is a 402 payment proof; the OpenAPI declares no securitySchemes.\n"
source_yaml_url: https://artifacts.apis.io/liuwangcun-com/authentication/liuwangcun-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Compliance
- Chinese Language
- MCP
- Agentic Payments
- x402
- Contract Analysis
- Text Processing
- AI Agents
---
