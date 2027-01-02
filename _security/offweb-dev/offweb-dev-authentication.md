---
anonymous_access: true
api_key_in: []
api_specs:
- filename: offweb-dev-about-api-openapi.yml
  format: yaml
  label: offweb About API
  slug: offweb-dev-about-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/offweb-dev/openapi/offweb-dev-about-api-openapi.yml
- filename: offweb-dev-capabilities-api-openapi.yml
  format: yaml
  label: offweb Capabilities API
  slug: offweb-dev-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/offweb-dev/openapi/offweb-dev-capabilities-api-openapi.yml
- filename: offweb-dev-fetch-api-openapi.yml
  format: yaml
  label: offweb Fetch API
  slug: offweb-dev-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/offweb-dev/openapi/offweb-dev-fetch-api-openapi.yml
- filename: offweb-dev-health-api-openapi.yml
  format: yaml
  label: offweb Health API
  slug: offweb-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/offweb-dev/openapi/offweb-dev-health-api-openapi.yml
- filename: offweb-dev-stats-api-openapi.yml
  format: yaml
  label: offweb Stats API
  slug: offweb-dev-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/offweb-dev/openapi/offweb-dev-stats-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: offweb Authentication
name_suffix: Authentication
oauth_flows: []
overview: offweb declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: offweb
provider_slug: offweb-dev
scheme_count: 2
schemes:
- applies_to:
  - fetch_fetch_get
  challenge_header: PAYMENT-REQUIRED
  challenge_status: 402
  description: GET https://offweb.dev/fetch?url=<url> answers HTTP 402 (x402 v2, $0.005 USDC on Base); retry with PAYMENT-SIGNATURE.
  name: x402
  request_header: PAYMENT-SIGNATURE
  type: payment
- applies_to:
  - health_health_get
  - capabilities_capabilities_get
  - about_about_get
  - stats_stats_get
  description: Unauthenticated metadata routes and the MCP free allowance.
  name: none
  type: none
slug: offweb-dev-authentication
source_filename: offweb-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://offweb.dev/llms.txt\ndocs: https://offweb.dev/llms.txt\nnote: The OpenAPI declares no securitySchemes. There are no accounts or API keys (\"Paid, per call, no account\"). Access to GET /fetch is gated by x402 v2 payment, not identity; /health, /capabilities, /about, /stats are open. The MCP server gives 20 free fetches per client address per UTC day without credentials.\nschemes:\n- name: x402\n  type: payment\n  description: GET https://offweb.dev/fetch?url=<url> answers HTTP 402 (x402 v2, $0.005 USDC on Base); retry with PAYMENT-SIGNATURE.\n  request_header: PAYMENT-SIGNATURE\n  challenge_header: PAYMENT-REQUIRED\n  challenge_status: 402\n  applies_to:\n  - fetch_fetch_get\n- name: none\n  type: none\n  description: Unauthenticated metadata routes and the MCP free allowance.\n  applies_to:\n  - health_health_get\n  - capabilities_capabilities_get\n  - about_about_get\n  - stats_stats_get\n"
source_yaml_url: https://artifacts.apis.io/offweb-dev/authentication/offweb-dev-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Gemini Protocol
- Gopher
- IPFS
- Fetch
- AI Agents
- MCP
- x402
- Signed Receipts
---
