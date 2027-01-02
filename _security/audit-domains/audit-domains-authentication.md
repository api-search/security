---
anonymous_access: false
api_key_in: []
api_specs:
- filename: audit-domains-account-api-openapi.yml
  format: yaml
  label: audit.domains Account API
  slug: audit-domains-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audit-domains/openapi/audit-domains-account-api-openapi.yml
- filename: audit-domains-appraisals-api-openapi.yml
  format: yaml
  label: audit.domains Appraisals API
  slug: audit-domains-appraisals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audit-domains/openapi/audit-domains-appraisals-api-openapi.yml
- filename: audit-domains-bulk-api-openapi.yml
  format: yaml
  label: audit.domains Bulk API
  slug: audit-domains-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audit-domains/openapi/audit-domains-bulk-api-openapi.yml
- filename: audit-domains-sales-api-openapi.yml
  format: yaml
  label: audit.domains Sales API
  slug: audit-domains-sales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audit-domains/openapi/audit-domains-sales-api-openapi.yml
- filename: audit-domains-domains-api-openapi.yml
  format: yaml
  label: audit.domains Domain Reports API
  slug: audit-domains-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audit-domains/openapi/audit-domains-domains-api-openapi.yml
- filename: audit-domains-expiring-api-openapi.yml
  format: yaml
  label: audit.domains Expiring Domains API
  slug: audit-domains-expiring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audit-domains/openapi/audit-domains-expiring-api-openapi.yml
- filename: audit-domains-awards-api-openapi.yml
  format: yaml
  label: audit.domains Government Awards API
  slug: audit-domains-awards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audit-domains/openapi/audit-domains-awards-api-openapi.yml
- filename: audit-domains-catalog-api-openapi.yml
  format: yaml
  label: audit.domains Government Catalog API
  slug: audit-domains-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audit-domains/openapi/audit-domains-catalog-api-openapi.yml
- filename: audit-domains-packets-api-openapi.yml
  format: yaml
  label: audit.domains Government Award Packets API
  slug: audit-domains-packets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audit-domains/openapi/audit-domains-packets-api-openapi.yml
- filename: audit-domains-wallet-api-openapi.yml
  format: yaml
  label: audit.domains Government Wallet API
  slug: audit-domains-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audit-domains/openapi/audit-domains-wallet-api-openapi.yml
- filename: audit-domains-watch-api-openapi.yml
  format: yaml
  label: audit.domains Watch API
  slug: audit-domains-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audit-domains/openapi/audit-domains-watch-api-openapi.yml
- filename: audit-domains-market-events-asyncapi.yml
  format: yaml
  label: audit.domains Marketplace Change Feed
  slug: audit-domains-market-events-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/audit-domains/asyncapi/audit-domains-market-events-asyncapi.yml
- filename: audit-domains-machine-api-openapi.yml
  format: yaml
  label: audit.domains Machine API
  slug: audit-domains-machine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audit-domains/openapi/audit-domains-machine-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: audit.domains Authentication
name_suffix: Authentication
oauth_flows: []
overview: audit.domains declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: audit.domains
provider_slug: audit-domains
scheme_count: 4
schemes:
- description: 'Authorization: Bearer ad_live_...'
  name: bearerKey
  scheme: bearer
  type: http
- description: The same ad_live_ key in the x-api-key header
  in: header
  name: headerKey
  parameter: x-api-key
  type: apiKey
- description: Machine agent token (ad_agent_) issued by an operator; not an API key
  name: agentToken
  scheme: bearer
  type: http
- description: 'Keyless pay-per-call: a 402 challenge answered with PAYMENT-SIGNATURE or X-PAYMENT'
  name: x402
  type: payment
slug: audit-domains-authentication
source_filename: audit-domains-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://audit.domains/auth.md\n- https://audit.domains/api/openapi.json\n- https://audit.domains/api/openapi-machine.json\n- https://audit.domains/api/scopes.json\ndocs: https://audit.domains/auth.md\nsummary: Owner-issued API keys for the v1 API, separate operator-issued agent tokens for the machine rails, and keyless access to the MCP endpoint,\n  published reads and x402 purchases. No OAuth is offered.\nschemes:\n- name: bearerKey\n  type: http\n  scheme: bearer\n  description: 'Authorization: Bearer ad_live_...'\n- name: headerKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: The same ad_live_ key in the x-api-key header\n- name: agentToken\n  type: http\n  scheme: bearer\n  description: Machine agent token (ad_agent_) issued by an operator; not an API key\n- name: x402\n  type: payment\n  description: 'Keyless pay-per-call: a 402 challenge answered with PAYMENT-SIGNATURE or X-PAYMENT'\nkey_provisioning:\n\
  \  who: The human account owner, signed in\n  where: https://audit.domains/profile?tab=api\n  agent_self_registration: false\n  plan_required: paid\n  descriptor: https://audit.domains/.well-known/api-onboarding\n  key_display: shown once and stored hashed\n  expiration: chosen by the owner\nkey_scopes:\n- name: read\n  description: 'Calls that spend nothing: usage, recorded sales, expiring and expired lists, and the free verification and aggregation reads.'\n- name: write\n  description: 'Everything read allows, plus calls that spend API calls or prepaid credits: appraise, comps, bulk and batch appraisal, and the\n    agent rail meter.'\nscope_error: 403 insufficient_scope, before a metered call is charged\n"
source_yaml_url: https://artifacts.apis.io/audit-domains/authentication/audit-domains-authentication.yml
summary_line: 4 schemes
tags:
- Domain
- Valuation
- Analytics
- Portfolio
- Domain Appraisal
- Marketplace
- Valuation Tools
- Verifiable Certificates
- x402
- MCP
- AI Agents
---
