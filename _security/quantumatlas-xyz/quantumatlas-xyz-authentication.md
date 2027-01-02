---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: quantumatlas-xyz-a2a-api-openapi.yml
  format: yaml
  label: Quantum Atlas A2a API
  slug: quantumatlas-xyz-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-a2a-api-openapi.yml
- filename: quantumatlas-xyz-bazaar-api-openapi.yml
  format: yaml
  label: Quantum Atlas Bazaar API
  slug: quantumatlas-xyz-bazaar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-bazaar-api-openapi.yml
- filename: quantumatlas-xyz-catalog-api-openapi.yml
  format: yaml
  label: Quantum Atlas Catalog API
  slug: quantumatlas-xyz-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-catalog-api-openapi.yml
- filename: quantumatlas-xyz-collab-api-openapi.yml
  format: yaml
  label: Quantum Atlas Collab API
  slug: quantumatlas-xyz-collab-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-collab-api-openapi.yml
- filename: quantumatlas-xyz-embed-api-openapi.yml
  format: yaml
  label: Quantum Atlas Embed API
  slug: quantumatlas-xyz-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-embed-api-openapi.yml
- filename: quantumatlas-xyz-exchange-api-openapi.yml
  format: yaml
  label: Quantum Atlas Exchange API
  slug: quantumatlas-xyz-exchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-exchange-api-openapi.yml
- filename: quantumatlas-xyz-food-api-openapi.yml
  format: yaml
  label: Quantum Atlas Food API
  slug: quantumatlas-xyz-food-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-food-api-openapi.yml
- filename: quantumatlas-xyz-free-reference-api-openapi.yml
  format: yaml
  label: Quantum Atlas Free Reference API
  slug: quantumatlas-xyz-free-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-free-reference-api-openapi.yml
- filename: quantumatlas-xyz-mcp-api-openapi.yml
  format: yaml
  label: Quantum Atlas MCP API
  slug: quantumatlas-xyz-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-mcp-api-openapi.yml
- filename: quantumatlas-xyz-ocean-city-api-openapi.yml
  format: yaml
  label: Quantum Atlas Ocean City API
  slug: quantumatlas-xyz-ocean-city-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-ocean-city-api-openapi.yml
- filename: quantumatlas-xyz-optical-api-openapi.yml
  format: yaml
  label: Quantum Atlas Optical API
  slug: quantumatlas-xyz-optical-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-optical-api-openapi.yml
- filename: quantumatlas-xyz-provenance-api-openapi.yml
  format: yaml
  label: Quantum Atlas Provenance API
  slug: quantumatlas-xyz-provenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-provenance-api-openapi.yml
- filename: quantumatlas-xyz-retail-api-openapi.yml
  format: yaml
  label: Quantum Atlas Retail API
  slug: quantumatlas-xyz-retail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-retail-api-openapi.yml
- filename: quantumatlas-xyz-tools-api-openapi.yml
  format: yaml
  label: Quantum Atlas Tools API
  slug: quantumatlas-xyz-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-tools-api-openapi.yml
- filename: quantumatlas-xyz-ucp-api-openapi.yml
  format: yaml
  label: Quantum Atlas Ucp API
  slug: quantumatlas-xyz-ucp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-ucp-api-openapi.yml
- filename: quantumatlas-xyz-x402-api-openapi.yml
  format: yaml
  label: Quantum Atlas X402 API
  slug: quantumatlas-xyz-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-x402-api-openapi.yml
- filename: quantumatlas-xyz-x402-paid-api-openapi.yml
  format: yaml
  label: Quantum Atlas X402 Paid API
  slug: quantumatlas-xyz-x402-paid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumatlas-xyz/openapi/quantumatlas-xyz-x402-paid-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 5
method: derived
name: Quantum Atlas Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Quantum Atlas secures its APIs with apiKey and oauth2 across 5 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Quantum Atlas
provider_slug: quantumatlas-xyz
scheme_count: 5
schemes:
- description: Prepaid card-funded API key (sbk_*). Get one at https://quantumatlas.xyz/x402/ or POST /x402/center/checkout.
  in: header
  name: StripeSpendKey
  parameter: x-atlas-spend-key
  sources:
  - openapi/quantumatlas-xyz-openapi.yml
  type: apiKey
- description: Backward-compatible header alias for x-atlas-spend-key.
  in: header
  name: SwitchboardCreditKey
  parameter: x-switchboard-credit
  sources:
  - openapi/quantumatlas-xyz-openapi.yml
  type: apiKey
- description: OAuth 2.1 delegated spend-key authorization with PKCE S256 and dynamic client registration.
  flows:
  - authorizationUrl: https://x402.quantumatlas.xyz/oauth/authorize
    flow: authorizationCode
    scopes: 2
    tokenUrl: https://x402.quantumatlas.xyz/oauth/token
  name: OAuth2
  sources:
  - openapi/quantumatlas-xyz-openapi.yml
  type: oauth2
- description: x402 v2 Base or Solana USDC signed payment payload responding to a 402 PAYMENT-REQUIRED challenge.
  in: header
  name: X402PaymentSignature
  parameter: PAYMENT-SIGNATURE
  sources:
  - openapi/quantumatlas-xyz-openapi.yml
  type: apiKey
- description: Complimentary zero-PII Verified Agent Passport (atlas_ap1.*) unlocking 50 free daily attributed read lookups.
  in: header
  name: AgentPassport
  parameter: X-Atlas-Agent-Passport
  sources:
  - openapi/quantumatlas-xyz-openapi.yml
  type: apiKey
slug: quantumatlas-xyz-authentication
source_filename: quantumatlas-xyz-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: derived\nsource: openapi/quantumatlas-xyz-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: StripeSpendKey\n  type: apiKey\n  in: header\n  parameter: x-atlas-spend-key\n  description: Prepaid card-funded API key (sbk_*). Get one at https://quantumatlas.xyz/x402/\n    or POST /x402/center/checkout.\n  sources:\n  - openapi/quantumatlas-xyz-openapi.yml\n- name: SwitchboardCreditKey\n  type: apiKey\n  in: header\n  parameter: x-switchboard-credit\n  description: Backward-compatible header alias for x-atlas-spend-key.\n  sources:\n  - openapi/quantumatlas-xyz-openapi.yml\n- name: OAuth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://x402.quantumatlas.xyz/oauth/authorize\n    tokenUrl: https://x402.quantumatlas.xyz/oauth/token\n    scopes: 2\n  description: OAuth 2.1 delegated spend-key authorization with PKCE S256 and\
  \ dynamic client\n    registration.\n  sources:\n  - openapi/quantumatlas-xyz-openapi.yml\n- name: X402PaymentSignature\n  type: apiKey\n  in: header\n  parameter: PAYMENT-SIGNATURE\n  description: x402 v2 Base or Solana USDC signed payment payload responding to a 402 PAYMENT-REQUIRED\n    challenge.\n  sources:\n  - openapi/quantumatlas-xyz-openapi.yml\n- name: AgentPassport\n  type: apiKey\n  in: header\n  parameter: X-Atlas-Agent-Passport\n  description: Complimentary zero-PII Verified Agent Passport (atlas_ap1.*) unlocking 50 free\n    daily attributed read lookups.\n  sources:\n  - openapi/quantumatlas-xyz-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/quantumatlas-xyz/authentication/quantumatlas-xyz-authentication.yml
summary_line: apiKey/oauth2 · 5 schemes
tags:
- AI
- Commerce
- Media
- Spaces
- Intelligent eyewear
- Business tools
---
