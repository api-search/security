---
anonymous_access: true
api_key_in: []
api_specs:
- filename: chainhelix-io-chainhelix-for-machines-api-openapi.yml
  format: yaml
  label: ChainHelix ChainHelix For Machines API
  slug: chainhelix-io-chainhelix-for-machines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chainhelix-io/openapi/chainhelix-io-chainhelix-for-machines-api-openapi.yml
- filename: chainhelix-io-lyla-api-openapi.yml
  format: yaml
  label: ChainHelix Lyla API
  slug: chainhelix-io-lyla-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chainhelix-io/openapi/chainhelix-io-lyla-api-openapi.yml
- filename: chainhelix-io-mev-api-openapi.yml
  format: yaml
  label: ChainHelix Mev API
  slug: chainhelix-io-mev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chainhelix-io/openapi/chainhelix-io-mev-api-openapi.yml
- filename: chainhelix-io-openapi-json-api-openapi.yml
  format: yaml
  label: ChainHelix Openapi.json API
  slug: chainhelix-io-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chainhelix-io/openapi/chainhelix-io-openapi-json-api-openapi.yml
- filename: chainhelix-io-signals-api-openapi.yml
  format: yaml
  label: ChainHelix Signals API
  slug: chainhelix-io-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chainhelix-io/openapi/chainhelix-io-signals-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ChainHelix Authentication
name_suffix: Authentication
oauth_flows: []
overview: ChainHelix declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: ChainHelix
provider_slug: chainhelix-io
scheme_count: 3
schemes:
- applies_to: ChainHelix API (https://chainhelix.io/api/v1/*) and covered MCP tools
  description: Your API key arrives by email when your access starts. Send it as the x-api-key header on every request.
  header: x-api-key
  in: header
  name: x-api-key
  notes: 'Keys are product-scoped: a Signals key opens /api/v1/signals/*, a MEV Intel key opens /api/v1/mev/*. An invalid or expired key returns 401. If it leaks, reply to your key email and we rotate it.'
  type: apiKey
- applies_to: paid MCP tools and marketplace agents
  description: 'Call a paid tool or agent. It answers 402 with the payment terms: the amount, the network, the token and who is paid. Sign the payment for that amount ... and send the call again with the x402 payment header.'
  name: x402 / B402 pay-per-call
  source: https://chainhelix.io/x402.html
  type: payment
- applies_to: MCP tools/list and free tools
  description: Listing tools is free.
  name: none
  source: https://chainhelix.io/developer-files.html
  type: none
slug: chainhelix-io-authentication
source_filename: chainhelix-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: ChainHelix authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://chainhelix.io/docs.html\ndocs: https://chainhelix.io/docs.html\nschemes:\n- name: x-api-key\n  type: apiKey\n  in: header\n  header: x-api-key\n  applies_to: ChainHelix API (https://chainhelix.io/api/v1/*) and covered MCP tools\n  description: Your API key arrives by email when your access starts. Send it as the x-api-key header on every request.\n  notes: 'Keys are product-scoped: a Signals key opens /api/v1/signals/*, a MEV Intel key opens /api/v1/mev/*. An invalid or expired key returns 401. If it leaks, reply to your key email and we rotate it.'\n- name: x402 / B402 pay-per-call\n  type: payment\n  applies_to: paid MCP tools and marketplace agents\n  description: 'Call a paid tool or agent. It answers 402 with the payment terms: the amount, the network, the token and who is paid. Sign the payment for that amount ... and send the call again with the x402 payment header.'\n  source:\
  \ https://chainhelix.io/x402.html\n- name: none\n  type: none\n  applies_to: MCP tools/list and free tools\n  source: https://chainhelix.io/developer-files.html\n  description: Listing tools is free.\nrotation: reply to your key email and we rotate it\n"
source_yaml_url: https://artifacts.apis.io/chainhelix-io/authentication/chainhelix-io-authentication.yml
summary_line: 3 schemes
tags:
- Blockchain
- Cryptocurrency
- MCP
- On-Chain Data
- MEV
- x402
- Market Data
- AI Agents
---
