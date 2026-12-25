---
anonymous_access: false
api_key_in: []
api_specs:
- filename: m1x-global-agent-api-openapi.yml
  format: yaml
  label: M1X Global Agent API
  slug: m1x-global-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/m1x-global/openapi/m1x-global-agent-api-openapi.yml
- filename: m1x-global-auth-api-openapi.yml
  format: yaml
  label: M1X Global Auth API
  slug: m1x-global-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/m1x-global/openapi/m1x-global-auth-api-openapi.yml
- filename: m1x-global-canton-api-openapi.yml
  format: yaml
  label: M1X Global Canton API
  slug: m1x-global-canton-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/m1x-global/openapi/m1x-global-canton-api-openapi.yml
- filename: m1x-global-chains-api-openapi.yml
  format: yaml
  label: M1X Global Chains API
  slug: m1x-global-chains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/m1x-global/openapi/m1x-global-chains-api-openapi.yml
- filename: m1x-global-circulating-supply-api-openapi.yml
  format: yaml
  label: M1X Global Circulating Supply API
  slug: m1x-global-circulating-supply-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/m1x-global/openapi/m1x-global-circulating-supply-api-openapi.yml
- filename: m1x-global-ethereum-api-openapi.yml
  format: yaml
  label: M1X Global Ethereum API
  slug: m1x-global-ethereum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/m1x-global/openapi/m1x-global-ethereum-api-openapi.yml
- filename: m1x-global-m1-api-api-openapi.yml
  format: yaml
  label: M1X Global M1 API
  slug: m1x-global-m1-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/m1x-global/openapi/m1x-global-m1-api-api-openapi.yml
- filename: m1x-global-operations-api-openapi.yml
  format: yaml
  label: M1X Global Operations API
  slug: m1x-global-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/m1x-global/openapi/m1x-global-operations-api-openapi.yml
- filename: m1x-global-permits-api-openapi.yml
  format: yaml
  label: M1X Global Permits API
  slug: m1x-global-permits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/m1x-global/openapi/m1x-global-permits-api-openapi.yml
- filename: m1x-global-price-attestations-api-openapi.yml
  format: yaml
  label: M1X Global Price Attestations API
  slug: m1x-global-price-attestations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/m1x-global/openapi/m1x-global-price-attestations-api-openapi.yml
- filename: m1x-global-solana-api-openapi.yml
  format: yaml
  label: M1X Global Solana API
  slug: m1x-global-solana-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/m1x-global/openapi/m1x-global-solana-api-openapi.yml
- filename: m1x-global-stellar-api-openapi.yml
  format: yaml
  label: M1X Global Stellar API
  slug: m1x-global-stellar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/m1x-global/openapi/m1x-global-stellar-api-openapi.yml
- filename: m1x-global-transwarp-api-openapi.yml
  format: yaml
  label: M1X Global Transwarp API
  slug: m1x-global-transwarp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/m1x-global/openapi/m1x-global-transwarp-api-openapi.yml
- filename: m1x-global-usdm1-api-openapi.yml
  format: yaml
  label: M1X Global Usdm1 API
  slug: m1x-global-usdm1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/m1x-global/openapi/m1x-global-usdm1-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: M1X Global Authentication
name_suffix: Authentication
oauth_flows: []
overview: M1X Global secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: M1X Global
provider_slug: m1x-global
scheme_count: 1
schemes:
- applies_to: Most transaction, faucet, operation-status and MCP operations declare bearerAuth; price feeds, chain list, circulating supply and price/permit attestation operations declare no security.
  bearerFormat: JWT
  name: bearerAuth
  obtain:
    challenge: 'POST /auth/web3/challenge: "Creates a chain-specific wallet authentication challenge. Ethereum and Solana are implemented; Stellar is currently stubbed."'
    ethereum_message_standard: EIP-4361 (the challenge request carries a "Numeric EIP-4361 Ethereum chainId")
    verify: 'POST /auth/web3/verify: "Verifies a chain-specific wallet authentication payload. Ethereum and Solana are implemented; Stellar is currently stubbed."'
  scheme: bearer
  sources:
  - openapi/m1x-global-openapi.yml
  type: http
  verification_keys: 'GET /auth/jwk.json: "Returns JWK format JSON for verifying signatures of M1 API JWT''s." (P-256 key)'
slug: m1x-global-authentication
source_filename: m1x-global-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://api-docs.usdm1.com/\n- openapi/m1x-global-openapi.yml\ndocs: https://api-docs.usdm1.com/\nsummary:\n  types:\n  - http\n  flow: web3 wallet challenge/verify, then a bearer JWT\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  sources:\n  - openapi/m1x-global-openapi.yml\n  obtain:\n    challenge: 'POST /auth/web3/challenge: \"Creates a chain-specific wallet authentication challenge. Ethereum and Solana are implemented; Stellar is currently stubbed.\"'\n    verify: 'POST /auth/web3/verify: \"Verifies a chain-specific wallet authentication payload. Ethereum and Solana are implemented; Stellar is currently stubbed.\"'\n    ethereum_message_standard: EIP-4361 (the challenge request carries a \"Numeric EIP-4361 Ethereum chainId\")\n  verification_keys: 'GET /auth/jwk.json: \"Returns JWK format JSON for verifying signatures of M1 API JWT''s.\" (P-256 key)'\n  applies_to: Most transaction,\
  \ faucet, operation-status and MCP operations declare bearerAuth; price feeds, chain list, circulating supply and price/permit attestation operations declare no security.\nnote: Read from the published reference only; no authentication endpoint was called. Wallet eligibility is further gated by onboarding (KYC/KYB) and treasury/broker whitelisting (https://docs.usdm1.com/using-usdm1/onboarding).\n"
source_yaml_url: https://artifacts.apis.io/m1x-global/authentication/m1x-global-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Blockchain
- Tokenization
- Sovereign Debt
- Capital Markets
- Government
- Digital Assets
- Fintech
---
