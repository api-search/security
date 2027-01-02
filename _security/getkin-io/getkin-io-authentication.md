---
anonymous_access: true
api_key_in: []
api_specs:
- filename: getkin-io-check-checkout-api-openapi.yml
  format: yaml
  label: GetKin Check Checkout API
  slug: getkin-io-check-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getkin-io/openapi/getkin-io-check-checkout-api-openapi.yml
- filename: getkin-io-check-mcp-server-api-openapi.yml
  format: yaml
  label: GetKin Check Mcp Server API
  slug: getkin-io-check-mcp-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getkin-io/openapi/getkin-io-check-mcp-server-api-openapi.yml
- filename: getkin-io-check-page-api-openapi.yml
  format: yaml
  label: GetKin Check Page API
  slug: getkin-io-check-page-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getkin-io/openapi/getkin-io-check-page-api-openapi.yml
- filename: getkin-io-check-payee-api-openapi.yml
  format: yaml
  label: GetKin Check Payee API
  slug: getkin-io-check-payee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getkin-io/openapi/getkin-io-check-payee-api-openapi.yml
- filename: getkin-io-check-x402-endpoint-api-openapi.yml
  format: yaml
  label: GetKin Check X402 Endpoint API
  slug: getkin-io-check-x402-endpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getkin-io/openapi/getkin-io-check-x402-endpoint-api-openapi.yml
- filename: getkin-io-report-missing-api-openapi.yml
  format: yaml
  label: GetKin Report Missing API
  slug: getkin-io-report-missing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getkin-io/openapi/getkin-io-report-missing-api-openapi.yml
- filename: getkin-io-scan-tool-definitions-api-openapi.yml
  format: yaml
  label: GetKin Scan Tool Definitions API
  slug: getkin-io-scan-tool-definitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getkin-io/openapi/getkin-io-scan-tool-definitions-api-openapi.yml
- filename: getkin-io-verify-report-api-openapi.yml
  format: yaml
  label: GetKin Verify Report API
  slug: getkin-io-verify-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getkin-io/openapi/getkin-io-verify-report-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: GetKin Authentication
name_suffix: Authentication
oauth_flows: []
overview: GetKin declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: GetKin
provider_slug: getkin-io
scheme_count: 2
schemes:
- description: 'No account or API key (getkin.io/llms.txt); MCP manifest authentication.type: none.'
  type: none
- description: Paid tools return HTTP 402 with an x402 v2 PAYMENT-REQUIRED header; the client retries with PAYMENT-SIGNATURE. USDC on Base (eip155:8453).
  manifest: https://getkin-trust-check.getkin.workers.dev/.well-known/x402
  type: x402
slug: getkin-io-authentication
source_filename: getkin-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: GetKin Trust Check authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://getkin-trust-check.getkin.workers.dev/.well-known/mcp.json\ndocs: https://getkin-trust-check.getkin.workers.dev/llms.txt\nschemes:\n- type: none\n  description: 'No account or API key (getkin.io/llms.txt); MCP manifest authentication.type: none.'\n- type: x402\n  description: Paid tools return HTTP 402 with an x402 v2 PAYMENT-REQUIRED header; the client retries with PAYMENT-SIGNATURE. USDC on Base (eip155:8453).\n  manifest: https://getkin-trust-check.getkin.workers.dev/.well-known/x402\nnote: Optional builder keys carry a daily limit (privacy page); issuance is not self-serve.\n"
source_yaml_url: https://artifacts.apis.io/getkin-io/authentication/getkin-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Agents
- MCP
- Security
- Trust
- x402
- Payments
- Prompt Injection
---
