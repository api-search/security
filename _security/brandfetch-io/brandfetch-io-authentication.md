---
anonymous_access: false
api_key_in: []
api_specs:
- filename: brandfetch-io-agents-api-openapi.yml
  format: yaml
  label: Brandfetch Agents API
  slug: brandfetch-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandfetch-io/openapi/brandfetch-io-agents-api-openapi.yml
- filename: brandfetch-io-brands-api-openapi.yml
  format: yaml
  label: Brandfetch Brands API
  slug: brandfetch-io-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandfetch-io/openapi/brandfetch-io-brands-api-openapi.yml
- filename: brandfetch-io-context-api-openapi.yml
  format: yaml
  label: Brandfetch Context API
  slug: brandfetch-io-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandfetch-io/openapi/brandfetch-io-context-api-openapi.yml
- filename: brandfetch-io-search-api-openapi.yml
  format: yaml
  label: Brandfetch Search API
  slug: brandfetch-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandfetch-io/openapi/brandfetch-io-search-api-openapi.yml
- filename: brandfetch-io-viewer-api-openapi.yml
  format: yaml
  label: Brandfetch Viewer API
  slug: brandfetch-io-viewer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandfetch-io/openapi/brandfetch-io-viewer-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 6
method: searched
name: Brandfetch Authentication
name_suffix: Authentication
oauth_flows: []
overview: Brandfetch declares 6 security scheme(s) across its OpenAPI definitions.
provider_name: Brandfetch
provider_slug: brandfetch-io
scheme_count: 6
schemes:
- applies_to:
  - Brand API
  - Brand Context API
  - Transaction API
  name: bearerAuth
  note: Secret API key, server-side only.
  scheme: bearer
  type: http
- applies_to:
  - Logo API
  - Brand Search API
  in: query
  name: clientId
  note: Public client ID, browser safe.
  param: c
  type: apiKey
- in: header
  name: x402Payment
  note: Pay per request ($0.10) without an account.
  param: PAYMENT-SIGNATURE
  type: apiKey
- name: mppPayment
  note: MPP payment settled through Stripe.
  scheme: Payment
  type: http
- name: agentAccessPollingCode
  note: Polling code that collects one agent access session credential.
  scheme: bearer
  type: http
- applies_to:
  - Brandfetch MCP
  name: mcp-oauth
  note: OAuth with dynamic client registration; authorization server https://developers.brandfetch.com; or an MCP bearer token.
  type: oauth2
slug: brandfetch-io-authentication
source_filename: brandfetch-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.brandfetch.com/concepts/authentication.md\ndocs: https://docs.brandfetch.com/concepts/authentication.md\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  applies_to:\n  - Brand API\n  - Brand Context API\n  - Transaction API\n  note: Secret API key, server-side only.\n- name: clientId\n  type: apiKey\n  in: query\n  param: c\n  applies_to:\n  - Logo API\n  - Brand Search API\n  note: Public client ID, browser safe.\n- name: x402Payment\n  type: apiKey\n  in: header\n  param: PAYMENT-SIGNATURE\n  note: Pay per request ($0.10) without an account.\n- name: mppPayment\n  type: http\n  scheme: Payment\n  note: MPP payment settled through Stripe.\n- name: agentAccessPollingCode\n  type: http\n  scheme: bearer\n  note: Polling code that collects one agent access session credential.\n- name: mcp-oauth\n  type: oauth2\n  applies_to:\n  - Brandfetch MCP\n  note: OAuth with dynamic client registration; authorization\
  \ server https://developers.brandfetch.com; or an MCP bearer token.\n"
source_yaml_url: https://artifacts.apis.io/brandfetch-io/authentication/brandfetch-io-authentication.yml
summary_line: 6 schemes
tags:
- Company
- Brand Data
- Logo
- Company Data
- Data Enrichment
- Transaction Enrichment
- MCP
- Agents
---
