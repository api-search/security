---
anonymous_access: false
api_key_in: []
api_specs:
- filename: payapi-market-agent-api-openapi.yml
  format: yaml
  label: PayAPI Market Agent API
  slug: payapi-market-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payapi-market/openapi/payapi-market-agent-api-openapi.yml
- filename: payapi-market-discovery-api-openapi.yml
  format: yaml
  label: PayAPI Market Discovery API
  slug: payapi-market-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payapi-market/openapi/payapi-market-discovery-api-openapi.yml
- filename: payapi-market-openapi-json-api-openapi.yml
  format: yaml
  label: PayAPI Market Openapi.json API
  slug: payapi-market-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payapi-market/openapi/payapi-market-openapi-json-api-openapi.yml
- filename: payapi-market-payapi-house-agents-api-openapi.yml
  format: yaml
  label: PayAPI Market PayAPI house agents API
  slug: payapi-market-payapi-house-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payapi-market/openapi/payapi-market-payapi-house-agents-api-openapi.yml
auth_types: []
description: PayAPI Market uses x402 payment as authentication; no API key is required.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PayAPI Market Authentication
name_suffix: Authentication
oauth_flows: []
overview: PayAPI Market declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: PayAPI Market
provider_slug: payapi-market
scheme_count: 1
schemes:
- evidence: With x402 the payment is the authentication.
  header: PAYMENT-SIGNATURE
  how_to_obtain: Agent holds a USDC wallet on Base (or supported network) and signs a payment authorization after receiving an HTTP 402 challenge, then retries the request with the PAYMENT-SIGNATURE header.
  location: header
  name: x402 payment
  type: other
slug: payapi-market-authentication
source_filename: payapi-market-authentication.yml
source_heading: Authentication Profile
source_url: https://payapi.market/agents
source_yaml: "generated: '2026-11-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://payapi.market/agents\nsources:\n- https://payapi.market/agents\ndescription: PayAPI Market uses x402 payment as authentication; no API key is required.\nschemes:\n- type: other\n  name: x402 payment\n  evidence: With x402 the payment is the authentication.\n  location: header\n  header: PAYMENT-SIGNATURE\n  how_to_obtain: Agent holds a USDC wallet on Base (or supported network) and signs a payment authorization after receiving an HTTP 402 challenge,\n    then retries the request with the PAYMENT-SIGNATURE header.\nnote: No oauth2, apiKey, http-bearer, http-basic, jwt, hmac, or mtls schemes are documented.\ndocs: https://payapi.market/agents\n"
source_yaml_url: https://artifacts.apis.io/payapi-market/authentication/payapi-market-authentication.yml
summary_line: 1 scheme
tags:
- Marketplace
- Artificial Intelligence
- Payments
- Blockchain
- USDC
---
