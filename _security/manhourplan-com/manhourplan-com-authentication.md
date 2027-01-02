---
anonymous_access: true
api_key_in: []
api_specs:
- filename: manhourplan-com-approvals-api-openapi.yml
  format: yaml
  label: ManHourPlan Approvals API
  slug: manhourplan-com-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-approvals-api-openapi.yml
- filename: manhourplan-com-balance-api-openapi.yml
  format: yaml
  label: ManHourPlan Balance API
  slug: manhourplan-com-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-balance-api-openapi.yml
- filename: manhourplan-com-checkout-api-openapi.yml
  format: yaml
  label: ManHourPlan Checkout API
  slug: manhourplan-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-checkout-api-openapi.yml
- filename: manhourplan-com-company-enrich-api-openapi.yml
  format: yaml
  label: ManHourPlan Company Enrich API
  slug: manhourplan-com-company-enrich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-company-enrich-api-openapi.yml
- filename: manhourplan-com-domain-api-openapi.yml
  format: yaml
  label: ManHourPlan Domain API
  slug: manhourplan-com-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-domain-api-openapi.yml
- filename: manhourplan-com-drain-forensics-api-openapi.yml
  format: yaml
  label: ManHourPlan Drain Forensics API
  slug: manhourplan-com-drain-forensics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-drain-forensics-api-openapi.yml
- filename: manhourplan-com-headers-api-openapi.yml
  format: yaml
  label: ManHourPlan Headers API
  slug: manhourplan-com-headers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-headers-api-openapi.yml
- filename: manhourplan-com-injection-api-openapi.yml
  format: yaml
  label: ManHourPlan Injection API
  slug: manhourplan-com-injection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-injection-api-openapi.yml
- filename: manhourplan-com-links-api-openapi.yml
  format: yaml
  label: ManHourPlan Links API
  slug: manhourplan-com-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-links-api-openapi.yml
- filename: manhourplan-com-read-api-openapi.yml
  format: yaml
  label: ManHourPlan Read API
  slug: manhourplan-com-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-read-api-openapi.yml
- filename: manhourplan-com-site-audit-api-openapi.yml
  format: yaml
  label: ManHourPlan Site Audit API
  slug: manhourplan-com-site-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-site-audit-api-openapi.yml
- filename: manhourplan-com-sitedoctor-audit-api-openapi.yml
  format: yaml
  label: ManHourPlan Sitedoctor Audit API
  slug: manhourplan-com-sitedoctor-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-sitedoctor-audit-api-openapi.yml
- filename: manhourplan-com-status-api-openapi.yml
  format: yaml
  label: ManHourPlan Status API
  slug: manhourplan-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-status-api-openapi.yml
- filename: manhourplan-com-token-safety-api-openapi.yml
  format: yaml
  label: ManHourPlan Token Safety API
  slug: manhourplan-com-token-safety-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-token-safety-api-openapi.yml
- filename: manhourplan-com-txtrace-api-openapi.yml
  format: yaml
  label: ManHourPlan Txtrace API
  slug: manhourplan-com-txtrace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-txtrace-api-openapi.yml
- filename: manhourplan-com-verify-email-api-openapi.yml
  format: yaml
  label: ManHourPlan Verify Email API
  slug: manhourplan-com-verify-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manhourplan-com/openapi/manhourplan-com-verify-email-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ManHourPlan Authentication
name_suffix: Authentication
oauth_flows: []
overview: ManHourPlan declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: ManHourPlan
provider_slug: manhourplan-com
scheme_count: 3
schemes:
- applies_to:
  - PageMD x402 API
  - Wallet Doctor x402 API
  - /rugshield/v1/scan
  - /sitedoctor/v1/audit
  - /verifai/v1/verify_email
  description: 'No account or API key: an unpaid request answers HTTP 402 with payment requirements and the call is settled in USDC on Base or Solana per request (catalog https://manhourplan.com/.well-known/x402.json).'
  name: x402
  type: payment
- applies_to:
  - VerifAI MCP Server
  - SiteDoctor MCP Server
  - RugShield MCP Server
  description: call register_free_key to receive a service-specific API key and starter credits. Supply that key as the api_key argument on paid tool calls.
  in: tool-argument
  issuance: self-serve, no signup (register_free_key, 25 free credits)
  name: api_key tool argument
  type: apiKey
- applies_to:
  - Agent-Ready Scan API
  - MCP initialize/tools/list discovery
  - ManHourPlan Credits API
  description: Free, no key; discovery on the MCP servers is anonymous.
  name: none
  type: none
slug: manhourplan-com-authentication
source_filename: manhourplan-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://manhourplan.com/llms-install.md\n- https://manhourplan.com/.well-known/mcp.json\n- https://manhourplan.com/.well-known/x402.json\n- https://manhourplan.com/pagemd/\ndocs: https://manhourplan.com/llms-install.md\nschemes:\n- name: x402\n  type: payment\n  applies_to:\n  - PageMD x402 API\n  - Wallet Doctor x402 API\n  - /rugshield/v1/scan\n  - /sitedoctor/v1/audit\n  - /verifai/v1/verify_email\n  description: 'No account or API key: an unpaid request answers HTTP 402 with payment requirements and the call is settled in USDC on Base or Solana per request\n    (catalog https://manhourplan.com/.well-known/x402.json).'\n- name: api_key tool argument\n  type: apiKey\n  in: tool-argument\n  applies_to:\n  - VerifAI MCP Server\n  - SiteDoctor MCP Server\n  - RugShield MCP Server\n  description: call register_free_key to receive a service-specific API key and starter credits. Supply that key as the api_key argument on paid\
  \ tool calls.\n  issuance: self-serve, no signup (register_free_key, 25 free credits)\n- name: none\n  type: none\n  applies_to:\n  - Agent-Ready Scan API\n  - MCP initialize/tools/list discovery\n  - ManHourPlan Credits API\n  description: Free, no key; discovery on the MCP servers is anonymous.\nnote: The published OpenAPI documents declare no securitySchemes; this profile is taken from the provider docs.\n"
source_yaml_url: https://artifacts.apis.io/manhourplan-com/authentication/manhourplan-com-authentication.yml
summary_line: 3 schemes
tags:
- Helicopter MRO
- Man-Hour Planning
- MCP
- x402
- AI Agents
- Web Scraping
- Email Verification
- Solana
- Website Audit
---
