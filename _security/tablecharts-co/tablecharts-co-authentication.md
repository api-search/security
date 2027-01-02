---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tablecharts-co-openapi-generated.yml
  format: yaml
  label: TableCharts Agent API
  slug: tablecharts-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tablecharts-co/openapi/_ae-authored/tablecharts-co-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: TableCharts Authentication
name_suffix: Authentication
oauth_flows: []
overview: TableCharts declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: TableCharts
provider_slug: tablecharts-co
scheme_count: 2
schemes:
- description: 'API key in the form tc_live_<key>, sent as "Authorization: Bearer tc_live_..." on every /generate-dashboard call.'
  evidence: 'All /generate-dashboard calls must include Authorization: Bearer tc_live_… .'
  key_management: https://tablecharts.co/dashboard/api-keys
  key_prefixes:
    live: tc_live_
    test: tc_test_
  name: bearerAuth
  scheme: bearer
  type: http
- description: On HTTP 402 the caller settles the invoice (Stripe, USDC on Base, or an x402-native wallet) and retries with X-PAYMENT and X-INVOICE headers; documented as pay-per-chart without signup.
  evidence_url: https://www.tablecharts.co/x402
  name: x402 payment proof
  type: x402
slug: tablecharts-co-authentication
source_filename: tablecharts-co-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: TableCharts authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://www.tablecharts.co/docs\ndocs: https://www.tablecharts.co/docs#auth\nschemes:\n- type: http\n  scheme: bearer\n  name: bearerAuth\n  description: 'API key in the form tc_live_<key>, sent as \"Authorization: Bearer tc_live_...\" on every /generate-dashboard call.'\n  key_prefixes:\n    live: tc_live_\n    test: tc_test_\n  key_management: https://tablecharts.co/dashboard/api-keys\n  evidence: 'All /generate-dashboard calls must include Authorization: Bearer tc_live_… .'\n- type: x402\n  name: x402 payment proof\n  description: On HTTP 402 the caller settles the invoice (Stripe, USDC on Base, or an x402-native wallet) and retries with X-PAYMENT and X-INVOICE headers; documented as pay-per-chart without signup.\n  evidence_url: https://www.tablecharts.co/x402\nnotes:\n- The hosted Grok MCP endpoint advertises that it needs no client credential; the server uses a key stored server-side\
  \ (docs - \"stored server-side as the GROK_MCP_KEY secret - no key in the URL\").\n- The agent card (/.well-known/agent-card.json) declares securitySchemes.bearerAuth (http bearer).\n- Salesforce sources use OAuth 2.0 PKCE on the TableCharts side to connect a user's Salesforce org (llms-full.txt); this is not an auth scheme for calling the TableCharts API.\n"
source_yaml_url: https://artifacts.apis.io/tablecharts-co/authentication/tablecharts-co-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Charts
- Data Visualization
- Dashboards
- AI Agents
- MCP
- A2A
- x402
- Embed
---
