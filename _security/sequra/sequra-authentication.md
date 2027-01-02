---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sequra-api-accounts-api-openapi.yml
  format: yaml
  label: seQura API Accounts API
  slug: sequra-api-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-api-accounts-api-openapi.yml
- filename: sequra-colonies-api-openapi.yml
  format: yaml
  label: seQura Colonies API
  slug: sequra-colonies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-colonies-api-openapi.yml
- filename: sequra-deliveryreports-api-openapi.yml
  format: yaml
  label: seQura Delivery Reports API
  slug: sequra-deliveryreports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-deliveryreports-api-openapi.yml
- filename: sequra-disbursement-api-openapi.yml
  format: yaml
  label: seQura Disbursement API
  slug: sequra-disbursement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-disbursement-api-openapi.yml
- filename: sequra-merchant-stores-api-openapi.yml
  format: yaml
  label: seQura Merchant Stores API
  slug: sequra-merchant-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-merchant-stores-api-openapi.yml
- filename: sequra-merchant-users-api-openapi.yml
  format: yaml
  label: seQura Merchant Users API
  slug: sequra-merchant-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-merchant-users-api-openapi.yml
- filename: sequra-order-update-api-openapi.yml
  format: yaml
  label: seQura Order Update API
  slug: sequra-order-update-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-order-update-api-openapi.yml
- filename: sequra-orders-api-openapi.yml
  format: yaml
  label: seQura Orders API
  slug: sequra-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-orders-api-openapi.yml
- filename: sequra-payment-methods-api-openapi.yml
  format: yaml
  label: seQura Payment Methods API
  slug: sequra-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-payment-methods-api-openapi.yml
- filename: sequra-payment-receipts-api-openapi.yml
  format: yaml
  label: seQura Payment Receipts API
  slug: sequra-payment-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-payment-receipts-api-openapi.yml
- filename: sequra-pre-approvals-api-openapi.yml
  format: yaml
  label: seQura Pre Approvals API
  slug: sequra-pre-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-pre-approvals-api-openapi.yml
- filename: sequra-product-catalogue-api-openapi.yml
  format: yaml
  label: seQura Product Catalogue API
  slug: sequra-product-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-product-catalogue-api-openapi.yml
- filename: sequra-service-catalogue-api-openapi.yml
  format: yaml
  label: seQura Service Catalogue API
  slug: sequra-service-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-service-catalogue-api-openapi.yml
- filename: sequra-store-integrations-api-openapi.yml
  format: yaml
  label: seQura Store Integrations API
  slug: sequra-store-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-store-integrations-api-openapi.yml
- filename: sequra-subscriptions-api-openapi.yml
  format: yaml
  label: seQura Subscriptions API
  slug: sequra-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-subscriptions-api-openapi.yml
auth_types: []
description: Authentication schemes for seQura APIs
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: seQura Authentication
name_suffix: Authentication
oauth_flows: []
overview: seQura declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: seQura
provider_slug: sequra
scheme_count: 2
schemes:
- evidence: Every API request must be authenticated with HTTP Basic Auth.
  header: Authorization
  location: header
  name: Basic
  type: http-basic
- evidence: JWT-based authentication - Secure token-based access to your data
  how_to_obtain: Generate your keys anytime from the MCP server keys card in the Merchant Portal (Development → MCP Credentials)
  name: JWT
  type: other
slug: sequra-authentication
source_filename: sequra-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.sequra.com/docs/authentication-security.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.sequra.com/docs/authentication-security.md\nsources:\n- https://docs.sequra.com/docs/authentication-security.md\n- https://docs.sequra.com/reference/api-authentication.md\n- https://docs.sequra.com/reference/api-authentication\n- https://docs.sequra.com/docs/token-management.md\ndescription: Authentication schemes for seQura APIs\nschemes:\n- type: http-basic\n  name: Basic\n  evidence: Every API request must be authenticated with HTTP Basic Auth.\n  location: header\n  header: Authorization\n- type: other\n  name: JWT\n  evidence: JWT-based authentication - Secure token-based access to your data\n  how_to_obtain: Generate your keys anytime from the MCP server keys card in the Merchant Portal (Development → MCP Credentials)\ndocs: https://docs.sequra.com/docs/authentication-security.md\n"
source_yaml_url: https://artifacts.apis.io/sequra/authentication/sequra-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Payments
- Buy Now Pay Later
- Installments
- E-Commerce
- Fintech
- Checkout
---
