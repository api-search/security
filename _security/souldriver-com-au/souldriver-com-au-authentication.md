---
anonymous_access: true
api_key_in: []
api_specs:
- filename: souldriver-com-au-ask-api-openapi.yml
  format: yaml
  label: KARP Research by SoulDriver Ask API
  slug: souldriver-com-au-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/souldriver-com-au/openapi/souldriver-com-au-ask-api-openapi.yml
- filename: souldriver-com-au-check-api-openapi.yml
  format: yaml
  label: KARP Research by SoulDriver Check API
  slug: souldriver-com-au-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/souldriver-com-au/openapi/souldriver-com-au-check-api-openapi.yml
- filename: souldriver-com-au-coverage-api-openapi.yml
  format: yaml
  label: KARP Research by SoulDriver Coverage API
  slug: souldriver-com-au-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/souldriver-com-au/openapi/souldriver-com-au-coverage-api-openapi.yml
- filename: souldriver-com-au-grant-api-openapi.yml
  format: yaml
  label: KARP Research by SoulDriver Grant API
  slug: souldriver-com-au-grant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/souldriver-com-au/openapi/souldriver-com-au-grant-api-openapi.yml
- filename: souldriver-com-au-health-api-openapi.yml
  format: yaml
  label: KARP Research by SoulDriver Health API
  slug: souldriver-com-au-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/souldriver-com-au/openapi/souldriver-com-au-health-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: KARP Research by SoulDriver Authentication
name_suffix: Authentication
oauth_flows: []
overview: KARP Research by SoulDriver declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: KARP Research by SoulDriver
provider_slug: souldriver-com-au
scheme_count: 3
schemes:
- description: 'No account, sign-in or API key: coverage, grant terms and grant application are free and open; MCP and A2A need no sign-in.'
  name: none
  type: none
- description: Paid endpoints answer an unpaid request with HTTP 402 and payment requirements in PAYMENT-REQUIRED (x402 v2); sign a USDC payment (Base or Solana) and retry with PAYMENT-SIGNATURE. Over MCP the payment goes in _meta["x402/payment"].
  name: x402
  type: payment
- description: Research grant key from POST /v1/grant, or a prepaid SoulDriver API key; passed as grant_key over MCP and metadata.grant_key over A2A.
  header: x-karp-grant
  in: header
  name: x-karp-grant
  type: apiKey
slug: souldriver-com-au-authentication
source_filename: souldriver-com-au-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://agents.souldriver.com.au/llms.txt\ndocs: https://agents.souldriver.com.au/llms.txt\nschemes:\n- name: none\n  type: none\n  description: 'No account, sign-in or API key: coverage, grant terms and grant application are free and open; MCP and A2A need no sign-in.'\n- name: x402\n  type: payment\n  description: Paid endpoints answer an unpaid request with HTTP 402 and payment requirements in PAYMENT-REQUIRED (x402 v2); sign a USDC payment (Base or Solana) and retry with PAYMENT-SIGNATURE. Over MCP the payment goes in _meta[\"x402/payment\"].\n- name: x-karp-grant\n  type: apiKey\n  in: header\n  header: x-karp-grant\n  description: Research grant key from POST /v1/grant, or a prepaid SoulDriver API key; passed as grant_key over MCP and metadata.grant_key over A2A.\nnote: The OpenAPI declares no securitySchemes; x-karp-grant is declared as an optional header parameter on /v1/ask and /v1/check.\n"
source_yaml_url: https://artifacts.apis.io/souldriver-com-au/authentication/souldriver-com-au-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Research
- Fact Checking
- Artificial Intelligence
- Multi-Model
- MCP
- A2A
- x402
- Agent-Native
---
