---
anonymous_access: true
api_key_in: []
api_specs:
- filename: dwelldata-io-auctions-api-openapi.yml
  format: yaml
  label: DwellData Auctions API
  slug: dwelldata-io-auctions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dwelldata-io/openapi/dwelldata-io-auctions-api-openapi.yml
- filename: dwelldata-io-deals-api-openapi.yml
  format: yaml
  label: DwellData Deals API
  slug: dwelldata-io-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dwelldata-io/openapi/dwelldata-io-deals-api-openapi.yml
- filename: dwelldata-io-leads-api-openapi.yml
  format: yaml
  label: DwellData Leads API
  slug: dwelldata-io-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dwelldata-io/openapi/dwelldata-io-leads-api-openapi.yml
- filename: dwelldata-io-lookup-api-openapi.yml
  format: yaml
  label: DwellData Lookup API
  slug: dwelldata-io-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dwelldata-io/openapi/dwelldata-io-lookup-api-openapi.yml
- filename: dwelldata-io-meta-api-openapi.yml
  format: yaml
  label: DwellData Meta API
  slug: dwelldata-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dwelldata-io/openapi/dwelldata-io-meta-api-openapi.yml
- filename: dwelldata-io-signals-api-openapi.yml
  format: yaml
  label: DwellData Signals API
  slug: dwelldata-io-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dwelldata-io/openapi/dwelldata-io-signals-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: DwellData Authentication
name_suffix: Authentication
oauth_flows: []
overview: DwellData declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: DwellData
provider_slug: dwelldata-io
scheme_count: 2
schemes:
- applies_to: free endpoints (/api/meta, /api/deals/ids) and the MCP endpoint
  evidence: '"This MCP endpoint is public: no OAuth, no API key, no signup."'
  type: none
- applies_to: paid REST endpoints
  detail: HTTP 402 payment challenge; x402 v2, USDC on Base mainnet (eip155:8453), via Coinbase CDP facilitator. No API keys, no signup.
  docs: https://dwelldata.io/.well-known/x402.json
  type: x402
slug: dwelldata-io-authentication
source_filename: dwelldata-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://dwelldata.io/.well-known/oauth-protected-resource; https://dwelldata.io/llms.txt; https://dwelldata.io/.well-known/x402.json\nschemes:\n- type: none\n  applies_to: free endpoints (/api/meta, /api/deals/ids) and the MCP endpoint\n  evidence: '\"This MCP endpoint is public: no OAuth, no API key, no signup.\"'\n- type: x402\n  applies_to: paid REST endpoints\n  detail: HTTP 402 payment challenge; x402 v2, USDC on Base mainnet (eip155:8453), via Coinbase CDP facilitator. No API keys, no signup.\n  docs: https://dwelldata.io/.well-known/x402.json\nsummary: No credentials of any kind. Access to paid data is gated by per-request x402 payment, not identity.\ndocs: https://dwelldata.io/llms.txt\n"
source_yaml_url: https://artifacts.apis.io/dwelldata-io/authentication/dwelldata-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Real Estate
- Multifamily
- Property Data
- x402
- Agentic Payments
- MCP
- Foreclosures
- Leads
---
