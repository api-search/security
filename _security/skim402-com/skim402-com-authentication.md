---
anonymous_access: false
api_key_in: []
api_specs:
- filename: skim402-com-openapi.yml
  format: yaml
  label: Skim API
  slug: skim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skim402-com/openapi/skim402-com-openapi.yml
auth_types:
- apiKey
- http
- payment
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Skim Authentication
name_suffix: Authentication
oauth_flows: []
overview: Skim secures its APIs with apiKey, http, and payment across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Skim
provider_slug: skim402-com
scheme_count: 3
schemes:
- applies_to: /api/t/* (card lane, credit billing)
  bearerFormat: sk402_...
  description: Card-lane API token issued at checkout (skim402.com/card). Shown once on the success page. Also accepted via the x-skim-token header.
  header_alternatives:
  - 'Authorization: Bearer sk402_...'
  - x-skim-token
  name: skimToken
  scheme: bearer
  sources:
  - openapi/skim402-com-openapi.yml
  type: http
- applies_to: /api/v1/*, /api/v2/*
  description: 'Wallet lane (/api/v1/*, /api/v2/*): no key. An unpaid request returns HTTP 402 with x402 payment instructions (v2: base64 payment-required response header, empty JSON body; v1: JSON body); an x402-capable client signs a USDC-on-Base payment and retries with the X-PAYMENT header. Payment settles only on 2xx.'
  name: x402
  note: Not an OpenAPI securityScheme; documented in prose.
  sources:
  - https://skim402.com/docs
  - https://skim402.com/llms.txt
  type: payment
- description: 'Docs: on the remote MCP server, skim_read works on a shared, rate-limited free tier with no configuration; to unlock unmetered reads, extraction and signals, add a request header named X-Skim-Wallet-Key set to a Base wallet private key holding a little USDC.'
  header: X-Skim-Wallet-Key
  in: header
  name: mcp-wallet-header
  sources:
  - https://skim402.com/docs
  type: apiKey
slug: skim402-com-authentication
source_filename: skim402-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: searched\nsource: https://skim402.com/docs\nsummary:\n  types:\n  - apiKey\n  - http\n  - payment\nschemes:\n- name: skimToken\n  type: http\n  scheme: bearer\n  bearerFormat: sk402_...\n  description: Card-lane API token issued at checkout (skim402.com/card). Shown once on the success page.\n    Also accepted via the x-skim-token header.\n  sources:\n  - openapi/skim402-com-openapi.yml\n  header_alternatives:\n  - 'Authorization: Bearer sk402_...'\n  - x-skim-token\n  applies_to: /api/t/* (card lane, credit billing)\n- name: x402\n  type: payment\n  description: 'Wallet lane (/api/v1/*, /api/v2/*): no key. An unpaid request returns HTTP 402 with x402\n    payment instructions (v2: base64 payment-required response header, empty JSON body; v1: JSON body);\n    an x402-capable client signs a USDC-on-Base payment and retries with the X-PAYMENT header. Payment\n    settles only on 2xx.'\n  applies_to: /api/v1/*, /api/v2/*\n  sources:\n  - https://skim402.com/docs\n\
  \  - https://skim402.com/llms.txt\n  note: Not an OpenAPI securityScheme; documented in prose.\n- name: mcp-wallet-header\n  type: apiKey\n  in: header\n  header: X-Skim-Wallet-Key\n  description: 'Docs: on the remote MCP server, skim_read works on a shared, rate-limited free tier with\n    no configuration; to unlock unmetered reads, extraction and signals, add a request header named X-Skim-Wallet-Key\n    set to a Base wallet private key holding a little USDC.'\n  sources:\n  - https://skim402.com/docs\ndocs: https://skim402.com/docs\nquote: Skim supports two authentication and billing paths.\n"
source_yaml_url: https://artifacts.apis.io/skim402-com/authentication/skim402-com-authentication.yml
summary_line: apiKey/http/payment · 3 schemes
tags:
- Company
- AI Agents
- Web Scraping
- Markdown
- Content Extraction
- x402
- Payments
- Crawling
---
