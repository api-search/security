---
anonymous_access: false
api_key_in: []
api_specs:
- filename: aurato-io-banks-api-openapi.yml
  format: yaml
  label: Aurato Banks API
  slug: aurato-io-banks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aurato-io/openapi/aurato-io-banks-api-openapi.yml
- filename: aurato-io-bic-api-openapi.yml
  format: yaml
  label: Aurato BIC API
  slug: aurato-io-bic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aurato-io/openapi/aurato-io-bic-api-openapi.yml
- filename: aurato-io-bsc-api-openapi.yml
  format: yaml
  label: Aurato BSC API
  slug: aurato-io-bsc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aurato-io/openapi/aurato-io-bsc-api-openapi.yml
- filename: aurato-io-cards-api-openapi.yml
  format: yaml
  label: Aurato Cards API
  slug: aurato-io-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aurato-io/openapi/aurato-io-cards-api-openapi.yml
- filename: aurato-io-currencies-api-openapi.yml
  format: yaml
  label: Aurato Currencies API
  slug: aurato-io-currencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aurato-io/openapi/aurato-io-currencies-api-openapi.yml
- filename: aurato-io-events-api-openapi.yml
  format: yaml
  label: Aurato Events API
  slug: aurato-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aurato-io/openapi/aurato-io-events-api-openapi.yml
- filename: aurato-io-iin-api-openapi.yml
  format: yaml
  label: Aurato IIN API
  slug: aurato-io-iin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aurato-io/openapi/aurato-io-iin-api-openapi.yml
- filename: aurato-io-markets-api-openapi.yml
  format: yaml
  label: Aurato Markets API
  slug: aurato-io-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aurato-io/openapi/aurato-io-markets-api-openapi.yml
- filename: aurato-io-mcc-api-openapi.yml
  format: yaml
  label: Aurato MCC API
  slug: aurato-io-mcc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aurato-io/openapi/aurato-io-mcc-api-openapi.yml
- filename: aurato-io-news-api-openapi.yml
  format: yaml
  label: Aurato News API
  slug: aurato-io-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aurato-io/openapi/aurato-io-news-api-openapi.yml
- filename: aurato-io-operators-api-openapi.yml
  format: yaml
  label: Aurato Operators API
  slug: aurato-io-operators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aurato-io/openapi/aurato-io-operators-api-openapi.yml
- filename: aurato-io-payment-methods-api-openapi.yml
  format: yaml
  label: Aurato Payment Methods API
  slug: aurato-io-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aurato-io/openapi/aurato-io-payment-methods-api-openapi.yml
- filename: aurato-io-psps-api-openapi.yml
  format: yaml
  label: Aurato PSPs API
  slug: aurato-io-psps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aurato-io/openapi/aurato-io-psps-api-openapi.yml
- filename: aurato-io-regulations-api-openapi.yml
  format: yaml
  label: Aurato Regulations API
  slug: aurato-io-regulations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aurato-io/openapi/aurato-io-regulations-api-openapi.yml
- filename: aurato-io-regulators-api-openapi.yml
  format: yaml
  label: Aurato Regulators API
  slug: aurato-io-regulators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aurato-io/openapi/aurato-io-regulators-api-openapi.yml
- filename: aurato-io-schemes-api-openapi.yml
  format: yaml
  label: Aurato Schemes API
  slug: aurato-io-schemes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aurato-io/openapi/aurato-io-schemes-api-openapi.yml
- filename: aurato-io-standards-api-openapi.yml
  format: yaml
  label: Aurato Standards API
  slug: aurato-io-standards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aurato-io/openapi/aurato-io-standards-api-openapi.yml
- filename: aurato-io-system-api-openapi.yml
  format: yaml
  label: Aurato System API
  slug: aurato-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aurato-io/openapi/aurato-io-system-api-openapi.yml
- filename: aurato-io-systems-api-openapi.yml
  format: yaml
  label: Aurato Systems API
  slug: aurato-io-systems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aurato-io/openapi/aurato-io-systems-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Aurato Authentication
name_suffix: Authentication
oauth_flows: []
overview: Aurato secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Aurato
provider_slug: aurato-io
scheme_count: 2
schemes:
- bearerFormat: Aurato API key
  description: 'An account-owned key beginning with aurato_. Required scope: graph:read.'
  eligibility: Personal Graph credentials are an account feature for Premium and Pro plans.
  key_management: Create a key in Account → Tokens → Keys, and copy it when it appears (only shown once).
  key_prefix: aurato_
  name: bearerAuth
  scheme: bearer
  scope: graph:read
  sources:
  - openapi/aurato-io-openapi.yml
  type: http
- authorization_servers:
  - https://htmonfohxuipdpmznlcj.supabase.co/auth/v1
  description: 'MCP clients connect with OAuth, then sign in to Aurato and approve access; an Aurato API key in Authorization: Bearer is the documented alternative.'
  name: mcpOAuth
  protected_resource_metadata: https://mcp.aurato.io/.well-known/oauth-protected-resource
  scopes:
  - openid
  sources:
  - https://aurato.io/mcp/info
  surface: https://mcp.aurato.io
  type: oauth2
slug: aurato-io-authentication
source_filename: aurato-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://aurato.io/docs; https://aurato.io/mcp/info; openapi/aurato-io-openapi.yml\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: Aurato API key\n  description: 'An account-owned key beginning with aurato_. Required scope: graph:read.'\n  sources:\n  - openapi/aurato-io-openapi.yml\n  key_prefix: aurato_\n  scope: graph:read\n  key_management: Create a key in Account → Tokens → Keys, and copy it when it appears (only shown once).\n  eligibility: Personal Graph credentials are an account feature for Premium and Pro plans.\n- name: mcpOAuth\n  type: oauth2\n  surface: https://mcp.aurato.io\n  description: 'MCP clients connect with OAuth, then sign in to Aurato and approve access; an Aurato API key in Authorization: Bearer is the documented alternative.'\n  authorization_servers:\n  - https://htmonfohxuipdpmznlcj.supabase.co/auth/v1\n  protected_resource_metadata:\
  \ https://mcp.aurato.io/.well-known/oauth-protected-resource\n  scopes:\n  - openid\n  sources:\n  - https://aurato.io/mcp/info\ndocs: https://aurato.io/docs\n"
source_yaml_url: https://artifacts.apis.io/aurato-io/authentication/aurato-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Payments
- Payment Methods
- Reference Data
- Banking
- Card Data
- MCP
- Financial Data
---
