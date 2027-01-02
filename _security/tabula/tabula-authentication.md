---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tabula-auth-api-openapi.yml
  format: yaml
  label: Tabula Auth API
  slug: tabula-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabula/openapi/tabula-auth-api-openapi.yml
- filename: tabula-cash-books-api-openapi.yml
  format: yaml
  label: Tabula Cash books API
  slug: tabula-cash-books-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabula/openapi/tabula-cash-books-api-openapi.yml
- filename: tabula-customer-invoices-api-openapi.yml
  format: yaml
  label: Tabula Customer invoices API
  slug: tabula-customer-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabula/openapi/tabula-customer-invoices-api-openapi.yml
- filename: tabula-documents-api-openapi.yml
  format: yaml
  label: Tabula Documents API
  slug: tabula-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabula/openapi/tabula-documents-api-openapi.yml
- filename: tabula-invoice-settings-api-openapi.yml
  format: yaml
  label: Tabula Invoice settings API
  slug: tabula-invoice-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabula/openapi/tabula-invoice-settings-api-openapi.yml
- filename: tabula-payment-reminders-api-openapi.yml
  format: yaml
  label: Tabula Payment reminders API
  slug: tabula-payment-reminders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabula/openapi/tabula-payment-reminders-api-openapi.yml
- filename: tabula-products-api-openapi.yml
  format: yaml
  label: Tabula Products API
  slug: tabula-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabula/openapi/tabula-products-api-openapi.yml
- filename: tabula-recurring-invoices-api-openapi.yml
  format: yaml
  label: Tabula Recurring invoices API
  slug: tabula-recurring-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabula/openapi/tabula-recurring-invoices-api-openapi.yml
- filename: tabula-sales-documents-api-openapi.yml
  format: yaml
  label: Tabula Sales documents API
  slug: tabula-sales-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabula/openapi/tabula-sales-documents-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Tabula Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tabula secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Tabula
provider_slug: tabula
scheme_count: 2
schemes:
- description: A company API key created in Tabula.
  expiry: A key without an expiration date never expires. A key with an expiration date stops working at the start of that day in the company's timezone.
  failure: Requests with a missing, malformed, expired or revoked key fail with 401 and the invalid_api_key code.
  format: Bearer tab_live_…
  header: Authorization
  in: header
  introspection: GET /v1/auth/keys/inspect (inspectApiKey)
  issuance: Create a key in Tabula under Einstellungen → API-Einstellungen; creating a key requires a Tabula user who may manage the company's users.
  key_prefix: tab_live_
  name: apiKey
  revocation: Revoke a key under Einstellungen → API-Einstellungen. It stops working immediately.
  scheme: bearer
  scoped: true
  sources:
  - openapi/tabula-openapi.yml
  tenancy: An API key belongs to one Tabula company and acts on that company only.
  type: http
- applies_to: https://api.tabula.de/mcp
  authorization_url: https://api.tabula.de/api/auth/oauth2/authorize
  flows:
  - authorization_code
  - refresh_token
  name: mcpOAuth
  registration_url: https://api.tabula.de/api/auth/oauth2/register
  scopes:
  - openid
  - offline_access
  - datev:company-store:write
  - documents:read
  - documents:write
  sources:
  - well-known/tabula-api-oauth-authorization-server.json
  - well-known/tabula-api-oauth-protected-resource.json
  token_url: https://api.tabula.de/api/auth/oauth2/token
  type: oauth2
slug: tabula-authentication
source_filename: tabula-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.tabula.de/docs/authentication\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: A company API key created in Tabula.\n  sources:\n  - openapi/tabula-openapi.yml\n  in: header\n  header: Authorization\n  format: Bearer tab_live_…\n  key_prefix: tab_live_\n  issuance: Create a key in Tabula under Einstellungen → API-Einstellungen; creating a key requires a Tabula user who may manage the company's users.\n  tenancy: An API key belongs to one Tabula company and acts on that company only.\n  expiry: A key without an expiration date never expires. A key with an expiration date stops working at the start of that day in the company's timezone.\n  revocation: Revoke a key under Einstellungen → API-Einstellungen. It stops working immediately.\n  scoped: true\n  introspection: GET /v1/auth/keys/inspect (inspectApiKey)\n  failure: Requests with a missing, malformed,\
  \ expired or revoked key fail with 401 and the invalid_api_key code.\n- name: mcpOAuth\n  type: oauth2\n  applies_to: https://api.tabula.de/mcp\n  flows:\n  - authorization_code\n  - refresh_token\n  authorization_url: https://api.tabula.de/api/auth/oauth2/authorize\n  token_url: https://api.tabula.de/api/auth/oauth2/token\n  registration_url: https://api.tabula.de/api/auth/oauth2/register\n  scopes:\n  - openid\n  - offline_access\n  - datev:company-store:write\n  - documents:read\n  - documents:write\n  sources:\n  - well-known/tabula-api-oauth-authorization-server.json\n  - well-known/tabula-api-oauth-protected-resource.json\ndocs: https://docs.tabula.de/docs/authentication\nscopes_ref: scopes/tabula-scopes.yml\n"
source_yaml_url: https://artifacts.apis.io/tabula/authentication/tabula-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Accounting
- Bookkeeping
- E-Invoicing
- Invoicing
- Tax
- Artificial Intelligence
- Germany
- DATEV
---
