---
anonymous_access: false
api_key_in: []
api_specs:
- filename: datavance-com-au-approvals-api-openapi.yml
  format: yaml
  label: DataVance Approvals API
  slug: datavance-com-au-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavance-com-au/openapi/datavance-com-au-approvals-api-openapi.yml
- filename: datavance-com-au-e-invoice-validation-api-openapi.yml
  format: yaml
  label: DataVance e-Invoice Validation API
  slug: datavance-com-au-e-invoice-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavance-com-au/openapi/datavance-com-au-e-invoice-validation-api-openapi.yml
- filename: datavance-com-au-erp-export-api-openapi.yml
  format: yaml
  label: DataVance ERP Export API
  slug: datavance-com-au-erp-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavance-com-au/openapi/datavance-com-au-erp-export-api-openapi.yml
- filename: datavance-com-au-peppol-participant-lookup-api-openapi.yml
  format: yaml
  label: DataVance Peppol Participant Lookup API
  slug: datavance-com-au-peppol-participant-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavance-com-au/openapi/datavance-com-au-peppol-participant-lookup-api-openapi.yml
- filename: datavance-com-au-purchase-orders-receipts-api-openapi.yml
  format: yaml
  label: DataVance Purchase Orders & Receipts API
  slug: datavance-com-au-purchase-orders-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavance-com-au/openapi/datavance-com-au-purchase-orders-receipts-api-openapi.yml
- filename: datavance-com-au-receipts-api-openapi.yml
  format: yaml
  label: DataVance Receipts API
  slug: datavance-com-au-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavance-com-au/openapi/datavance-com-au-receipts-api-openapi.yml
- filename: datavance-com-au-tax-validation-api-openapi.yml
  format: yaml
  label: DataVance Tax Validation API
  slug: datavance-com-au-tax-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavance-com-au/openapi/datavance-com-au-tax-validation-api-openapi.yml
- filename: datavance-com-au-usage-metrics-api-openapi.yml
  format: yaml
  label: DataVance Usage & Metrics API
  slug: datavance-com-au-usage-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavance-com-au/openapi/datavance-com-au-usage-metrics-api-openapi.yml
- filename: datavance-com-au-vendors-api-openapi.yml
  format: yaml
  label: DataVance Vendors API
  slug: datavance-com-au-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavance-com-au/openapi/datavance-com-au-vendors-api-openapi.yml
- filename: datavance-com-au-webhooks-api-openapi.yml
  format: yaml
  label: DataVance Webhooks API
  slug: datavance-com-au-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavance-com-au/openapi/datavance-com-au-webhooks-api-openapi.yml
- filename: datavance-com-au-invoices-api-openapi.yml
  format: yaml
  label: DataVance Invoices API
  slug: datavance-com-au-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavance-com-au/openapi/datavance-com-au-invoices-api-openapi.yml
auth_types: []
description: Authentication methods as documented on DataVance pages.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: DataVance Authentication
name_suffix: Authentication
oauth_flows: []
overview: DataVance declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: DataVance
provider_slug: datavance-com-au
scheme_count: 2
schemes:
- evidence: Send your API key as a bearer token on every request.
  header: Authorization
  how_to_obtain: Create keys in the dashboard under API keys.
  location: header
  name: Bearer token
  type: http-bearer
- evidence: 'If your HTTP client makes bearer tokens awkward, X-API-Key: dv_live_… is accepted too.'
  header: X-API-Key
  how_to_obtain: Create keys in the dashboard under API keys.
  location: header
  name: API key
  type: apiKey
slug: datavance-com-au-authentication
source_filename: datavance-com-au-authentication.yml
source_heading: Authentication Profile
source_url: https://datavance.com.au/docs/authentication
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://datavance.com.au/docs/authentication\nsources:\n- https://datavance.com.au/docs/authentication\n- https://datavance.com.au/docs\ndescription: Authentication methods as documented on DataVance pages.\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: Send your API key as a bearer token on every request.\n  location: header\n  header: Authorization\n  how_to_obtain: Create keys in the dashboard under API keys.\n- type: apiKey\n  name: API key\n  evidence: 'If your HTTP client makes bearer tokens awkward, X-API-Key: dv_live_… is accepted too.'\n  location: header\n  header: X-API-Key\n  how_to_obtain: Create keys in the dashboard under API keys.\nnote: No OAuth2 flows are described on the pages.\ndocs: https://datavance.com.au/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/datavance-com-au/authentication/datavance-com-au-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Invoices
- Accounts Payable
- Receipts
- Expenses
- E-Invoicing
- Peppol
- ABN Validation
- Fraud Prevention
- Australia
---
