---
anonymous_access: false
api_key_in: []
api_specs:
- filename: solanahub-de-discovery-api-openapi.yml
  format: yaml
  label: Scry Wallet Intelligence Discovery API
  slug: solanahub-de-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solanahub-de/openapi/solanahub-de-discovery-api-openapi.yml
- filename: solanahub-de-offers-api-openapi.yml
  format: yaml
  label: Scry Wallet Intelligence Offers API
  slug: solanahub-de-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solanahub-de/openapi/solanahub-de-offers-api-openapi.yml
- filename: solanahub-de-x402-paid-api-openapi.yml
  format: yaml
  label: Scry Wallet Intelligence X402 Paid API
  slug: solanahub-de-x402-paid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solanahub-de/openapi/solanahub-de-x402-paid-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Scry Wallet Intelligence Authentication
name_suffix: Authentication
oauth_flows: []
overview: Scry Wallet Intelligence declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Scry Wallet Intelligence
provider_slug: solanahub-de
scheme_count: 2
schemes:
- currency: USDC
  description: No API keys and no accounts. Paid routes answer an unpaid request with HTTP 402 and machine-readable x402 v2 payment terms; the client signs an exact USDC payment (Solana mainnet or Base, eip155:8453) and retries with the PAYMENT-SIGNATURE header. Legacy X-PAYMENT is accepted but must not be sent together with PAYMENT-SIGNATURE.
  header: PAYMENT-SIGNATURE
  name: x402
  networks:
  - solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp
  - eip155:8453
  type: payment
- description: Discovery routes (coverage pre-check, health, catalog, workflows, error contract, methodology, freshness SLA) are free and unauthenticated.
  name: none
  type: anonymous
slug: solanahub-de-authentication
source_filename: solanahub-de-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Scry Wallet Intelligence authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://scry.solanahub.de/x402/index.json; https://scry.solanahub.de/x402/error-contract.json; https://solanahub.de/en/api/\ndocs: https://solanahub.de/en/api/\nschemes:\n- name: x402\n  type: payment\n  description: No API keys and no accounts. Paid routes answer an unpaid request with HTTP 402 and machine-readable x402 v2 payment terms; the client signs an exact USDC payment (Solana mainnet or Base,\n    eip155:8453) and retries with the PAYMENT-SIGNATURE header. Legacy X-PAYMENT is accepted but must not be sent together with PAYMENT-SIGNATURE.\n  header: PAYMENT-SIGNATURE\n  networks:\n  - solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp\n  - eip155:8453\n  currency: USDC\n- name: none\n  type: anonymous\n  description: Discovery routes (coverage pre-check, health, catalog, workflows, error contract, methodology, freshness SLA) are free and unauthenticated.\nnote: The OpenAPI declares\
  \ no securitySchemes; payment is the access control.\n"
source_yaml_url: https://artifacts.apis.io/solanahub-de/authentication/solanahub-de-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Solana
- Blockchain
- Cryptocurrency
- Wallet Intelligence
- Forensics
- x402
- Agents
- Payments
---
