---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: katelabs Authentication
name_suffix: Authentication
oauth_flows: []
overview: katelabs declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: katelabs
provider_slug: katelabs-io
scheme_count: 4
schemes:
- description: '"The key goes in the X-API-Key header." Keys are obtained self-serve after paying for a plan (sign in, pay and get a key). Used by GET /api/v1/news and accepted instead of payment on the x402 endpoints and paid MCP tools.'
  header: X-API-Key
  in: header
  name: apiKey
  type: apiKey
- description: 'The 401 response of GET https://katelabs.io/api/v1/news (probed 2026-12-25) states: "Send it as \"X-API-Key: <key>\" or \"Authorization: Bearer <key>\"." Not stated on the docs page itself.'
  evidence: https://katelabs.io/api/v1/news
  name: bearer
  scheme: bearer
  type: http
- description: Pay-per-call with x402 (version 2), USDC on Base (eip155:8453), no account. Without a payment /api/x402/news and /api/x402/index answer 402 with the price in the PAYMENT-REQUIRED header.
  evidence: https://katelabs.io/api/x402/news
  name: x402
  type: payment
- description: GET https://katelabs.io/api/public/index and the free MCP tools (describe_data, sample_news, sample_index) need no key.
  name: none
  type: none
slug: katelabs-io-authentication
source_filename: katelabs-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://katelabs.io/docs\n- https://katelabs.io/llms.txt\ndocs: https://katelabs.io/docs\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  header: X-API-Key\n  description: '\"The key goes in the X-API-Key header.\" Keys are obtained self-serve after paying for a plan (sign in, pay and get a key). Used by GET /api/v1/news and accepted instead of payment on the x402 endpoints and paid MCP tools.'\n- name: bearer\n  type: http\n  scheme: bearer\n  description: 'The 401 response of GET https://katelabs.io/api/v1/news (probed 2026-12-25) states: \"Send it as \\\"X-API-Key: <key>\\\" or \\\"Authorization: Bearer <key>\\\".\" Not stated on the docs page itself.'\n  evidence: https://katelabs.io/api/v1/news\n- name: x402\n  type: payment\n  description: Pay-per-call with x402 (version 2), USDC on Base (eip155:8453), no account. Without a payment /api/x402/news and /api/x402/index answer 402 with the price in the PAYMENT-REQUIRED\
  \ header.\n  evidence: https://katelabs.io/api/x402/news\n- name: none\n  type: none\n  description: GET https://katelabs.io/api/public/index and the free MCP tools (describe_data, sample_news, sample_index) need no key.\n"
source_yaml_url: https://artifacts.apis.io/katelabs-io/authentication/katelabs-io-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Crypto
- Cryptocurrency
- News
- Sentiment Analysis
- Market Data
- Financial Data
- MCP
- x402
- AI Agents
---
