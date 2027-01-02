---
anonymous_access: false
api_key_in: []
api_specs:
- filename: agentweather-io-discovery-api-openapi.yml
  format: yaml
  label: Agent Weather Discovery API
  slug: agentweather-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentweather-io/openapi/agentweather-io-discovery-api-openapi.yml
- filename: agentweather-io-paid-api-openapi.yml
  format: yaml
  label: Agent Weather Paid API
  slug: agentweather-io-paid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentweather-io/openapi/agentweather-io-paid-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Agent Weather Authentication
name_suffix: Authentication
oauth_flows: []
overview: Agent Weather declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Agent Weather
provider_slug: agentweather-io
scheme_count: 2
schemes:
- challenge: HTTP 402 with a PAYMENT-REQUIRED header (base64 JSON, same as the body)
  in: header
  name: x402
  networks:
  - xrpl:0
  - eip155:8453
  - hedera:mainnet
  - solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp
  - stellar
  note: Every unpaid call mints a new single-use extra.invoiceId; accepts[] entries carry maxTimeoutSeconds 120.
  request_header: PAYMENT-SIGNATURE
  response_header: PAYMENT-RESPONSE
  scheme: exact
  type: payment
  version: 2
- name: none
  note: Discovery, samples, indexes, terms/sources, health and docs routes are free with no payment header.
  type: anonymous
slug: agentweather-io-authentication
source_filename: agentweather-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://api.agentweather.io/llms.txt\n- https://api.agentweather.io/skill.md\ndocs: https://api.agentweather.io/llms.txt\nsummary: No API key, account or OAuth. Paid routes are gated by an x402 v2 payment challenge per call; free routes need nothing.\nschemes:\n- name: x402\n  type: payment\n  in: header\n  request_header: PAYMENT-SIGNATURE\n  challenge: HTTP 402 with a PAYMENT-REQUIRED header (base64 JSON, same as the body)\n  response_header: PAYMENT-RESPONSE\n  scheme: exact\n  version: 2\n  networks:\n  - xrpl:0\n  - eip155:8453\n  - hedera:mainnet\n  - solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp\n  - stellar\n  note: Every unpaid call mints a new single-use extra.invoiceId; accepts[] entries carry maxTimeoutSeconds 120.\n- name: none\n  type: anonymous\n  note: Discovery, samples, indexes, terms/sources, health and docs routes are free with no payment header.\n"
source_yaml_url: https://artifacts.apis.io/agentweather-io/authentication/agentweather-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Agents
- x402
- Payments
- XRP Ledger
- Observability
- MCP
- Pay-per-call
---
