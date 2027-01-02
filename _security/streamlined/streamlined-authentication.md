---
anonymous_access: false
api_key_in: []
api_specs:
- filename: streamlined-customer-addresses-api-openapi.yml
  format: yaml
  label: Streamlined Customer addresses API
  slug: streamlined-customer-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-customer-addresses-api-openapi.yml
- filename: streamlined-customer-applications-api-openapi.yml
  format: yaml
  label: Streamlined Customer applications API
  slug: streamlined-customer-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-customer-applications-api-openapi.yml
- filename: streamlined-customer-files-api-openapi.yml
  format: yaml
  label: Streamlined Customer files API
  slug: streamlined-customer-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-customer-files-api-openapi.yml
- filename: streamlined-customer-groups-api-openapi.yml
  format: yaml
  label: Streamlined Customer groups API
  slug: streamlined-customer-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-customer-groups-api-openapi.yml
- filename: streamlined-customers-api-openapi.yml
  format: yaml
  label: Streamlined Customers API
  slug: streamlined-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-customers-api-openapi.yml
- filename: streamlined-deposit-links-api-openapi.yml
  format: yaml
  label: Streamlined Deposit links API
  slug: streamlined-deposit-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-deposit-links-api-openapi.yml
- filename: streamlined-invoices-api-openapi.yml
  format: yaml
  label: Streamlined Invoices API
  slug: streamlined-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-invoices-api-openapi.yml
- filename: streamlined-orders-api-openapi.yml
  format: yaml
  label: Streamlined Orders API
  slug: streamlined-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-orders-api-openapi.yml
- filename: streamlined-payouts-api-openapi.yml
  format: yaml
  label: Streamlined Payouts API
  slug: streamlined-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-payouts-api-openapi.yml
- filename: streamlined-products-api-openapi.yml
  format: yaml
  label: Streamlined Products API
  slug: streamlined-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-products-api-openapi.yml
- filename: streamlined-reports-api-openapi.yml
  format: yaml
  label: Streamlined Reports API
  slug: streamlined-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-reports-api-openapi.yml
- filename: streamlined-signup-api-openapi.yml
  format: yaml
  label: Streamlined Signup API
  slug: streamlined-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-signup-api-openapi.yml
- filename: streamlined-transactions-api-openapi.yml
  format: yaml
  label: Streamlined Transactions API
  slug: streamlined-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-transactions-api-openapi.yml
- filename: streamlined-webhooks-api-openapi.yml
  format: yaml
  label: Streamlined Webhooks API
  slug: streamlined-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlined/openapi/streamlined-webhooks-api-openapi.yml
auth_types: []
description: Authentication schemes as published on Streamlined documentation.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Streamlined Authentication
name_suffix: Authentication
oauth_flows: []
overview: Streamlined declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Streamlined
provider_slug: streamlined
scheme_count: 3
schemes:
- evidence: Authenticate every request with your App ID and API key.
  header: X-App-Id
  location: header
  name: App ID
  type: apiKey
- evidence: Authenticate every request with your App ID and API key.
  header: X-Api-Key
  location: header
  name: API Key
  type: apiKey
- authorization_endpoint: https://mcp.streamlinedpayments.com/oauth/authorize
  evidence: Configure authentication so each person signs in with OAuth. Streamlined doesn't use an API key.
  flows:
  - authorization_code
  - refresh_token
  name: MCP server OAuth
  scopes:
  - read
  - write
  source: https://docs.streamlinedpayments.com/guides/ai-assistant-access
  surface: https://mcp.streamlinedpayments.com/mcp
  token_endpoint: https://mcp.streamlinedpayments.com/oauth/token
  type: oauth2
slug: streamlined-authentication
source_filename: streamlined-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.streamlinedpayments.com/authentication.md
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.streamlinedpayments.com/authentication.md\nsources:\n- https://docs.streamlinedpayments.com/authentication.md\n- https://help.streamlinedpayments.com/en/articles/17761671-create-an-api-key\n- https://docs.streamlinedpayments.com/quickstart.md\n- https://help.streamlinedpayments.com/en/collections/19795737-getting-started\n- https://mcp.streamlinedpayments.com/.well-known/oauth-authorization-server\ndescription: Authentication schemes as published on Streamlined documentation.\nschemes:\n- type: apiKey\n  name: App ID\n  evidence: Authenticate every request with your App ID and API key.\n  location: header\n  header: X-App-Id\n- type: apiKey\n  name: API Key\n  evidence: Authenticate every request with your App ID and API key.\n  location: header\n  header: X-Api-Key\n- type: oauth2\n  name: MCP server OAuth\n  surface: https://mcp.streamlinedpayments.com/mcp\n  flows:\n\
  \  - authorization_code\n  - refresh_token\n  authorization_endpoint: https://mcp.streamlinedpayments.com/oauth/authorize\n  token_endpoint: https://mcp.streamlinedpayments.com/oauth/token\n  scopes:\n  - read\n  - write\n  evidence: Configure authentication so each person signs in with OAuth. Streamlined doesn't use an API key.\n  source: https://docs.streamlinedpayments.com/guides/ai-assistant-access\nnote: The REST API uses the X-App-Id and X-Api-Key headers (Create signup intent needs no key). The remote MCP server uses OAuth 2.0 (authorization code + refresh token, dynamic client registration) with read and write scopes, per its protected-resource and authorization-server metadata.\ndocs: https://docs.streamlinedpayments.com/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/streamlined/authentication/streamlined-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Payments
- B2B Payments
- Invoicing
- Accounts Receivable
- Order-to-Cash
- Reconciliation
- MCP
---
