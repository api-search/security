---
anonymous_access: true
api_key_in: []
api_specs:
- filename: aruon-ai-coverage-api-openapi.yml
  format: yaml
  label: Aruon AI Coverage API
  slug: aruon-ai-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aruon-ai/openapi/aruon-ai-coverage-api-openapi.yml
- filename: aruon-ai-hub-api-openapi.yml
  format: yaml
  label: Aruon AI Hub API
  slug: aruon-ai-hub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aruon-ai/openapi/aruon-ai-hub-api-openapi.yml
- filename: aruon-ai-mcp-api-openapi.yml
  format: yaml
  label: Aruon AI MCP API
  slug: aruon-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aruon-ai/openapi/aruon-ai-mcp-api-openapi.yml
- filename: aruon-ai-platform-coverage-json-api-openapi.yml
  format: yaml
  label: Aruon AI Platform Coverage.json API
  slug: aruon-ai-platform-coverage-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aruon-ai/openapi/aruon-ai-platform-coverage-json-api-openapi.yml
- filename: aruon-ai-well-known-api-openapi.yml
  format: yaml
  label: Aruon AI .well Known API
  slug: aruon-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aruon-ai/openapi/aruon-ai-well-known-api-openapi.yml
- filename: aruon-ai-pricing-json-api-openapi.yml
  format: yaml
  label: Aruon AI Pricing.json API
  slug: aruon-ai-pricing-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aruon-ai/openapi/aruon-ai-pricing-json-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Aruon AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Aruon AI declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Aruon AI
provider_slug: aruon-ai
scheme_count: 3
schemes:
- applies_to:
  - ARUON Research Order API
  - ARUON Research MCP
  - Aruon Receptionist MCP
  - Beacon catalog, coverage and crypto orders
  docs: https://receptionist.aruon.ai/agents.md
  name: none
  quote: 'No sign-in, API key or OAuth: every tool is callable without credentials.'
  type: none
- applies_to:
  - getOrderStatus
  - startCryptoPayment
  - confirmCryptoPayment
  - requestNewQuote
  - get_signup_status
  description: 'The order_token / signup_token returned by create_order / start_signup is the secret for that record: keep it private.'
  docs: https://reir.aruon.ai/agents.md
  name: record-token
  type: bearer-capability
- applies_to:
  - score_site
  - get_report
  - list_sites
  - get_install_kit
  - approve_preview
  - verify_install
  - card orders via create_order
  description: An agent operator needs a key from Aruon; without one, or before its first order is approved, every order request is answered pending_review.
  docs: https://beacon.aruon.ai/agents.md
  name: agency-key
  type: apiKey
slug: aruon-ai-authentication
source_filename: aruon-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://receptionist.aruon.ai/agents.md\n- https://reir.aruon.ai/agents.md\n- https://beacon.aruon.ai/agents.md\nnote: Neither published OpenAPI declares securitySchemes. The docs state that Receptionist and Research tools need no credentials; the order_token / signup_token each create call returns is the record secret. Beacon agency tools take a key issued by Aruon; the docs do not say how it is sent.\nschemes:\n- name: none\n  type: none\n  applies_to:\n  - ARUON Research Order API\n  - ARUON Research MCP\n  - Aruon Receptionist MCP\n  - Beacon catalog, coverage and crypto orders\n  quote: 'No sign-in, API key or OAuth: every tool is callable without credentials.'\n  docs: https://receptionist.aruon.ai/agents.md\n- name: record-token\n  type: bearer-capability\n  applies_to:\n  - getOrderStatus\n  - startCryptoPayment\n  - confirmCryptoPayment\n  - requestNewQuote\n  - get_signup_status\n  description: 'The order_token\
  \ / signup_token returned by create_order / start_signup is the secret for that record: keep it private.'\n  docs: https://reir.aruon.ai/agents.md\n- name: agency-key\n  type: apiKey\n  applies_to:\n  - score_site\n  - get_report\n  - list_sites\n  - get_install_kit\n  - approve_preview\n  - verify_install\n  - card orders via create_order\n  description: An agent operator needs a key from Aruon; without one, or before its first order is approved, every order request is answered pending_review.\n  docs: https://beacon.aruon.ai/agents.md\n"
source_yaml_url: https://artifacts.apis.io/aruon-ai/authentication/aruon-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Artificial Intelligence
- MCP
- AI Agents
- Small Business
- AI Receptionist
- Security
- Real Estate Research
- Agentic Commerce
---
