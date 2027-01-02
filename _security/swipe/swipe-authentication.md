---
anonymous_access: false
api_key_in: []
api_specs:
- filename: swipe-customer-api-openapi.yml
  format: yaml
  label: Swipe Customer API
  slug: swipe-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-customer-api-openapi.yml
- filename: swipe-customer-v2-api-openapi.yml
  format: yaml
  label: Swipe Customer V2 API
  slug: swipe-customer-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-customer-v2-api-openapi.yml
- filename: swipe-document-api-openapi.yml
  format: yaml
  label: Swipe Document API
  slug: swipe-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-document-api-openapi.yml
- filename: swipe-document-v2-api-openapi.yml
  format: yaml
  label: Swipe Document V2 API
  slug: swipe-document-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-document-v2-api-openapi.yml
- filename: swipe-ewaybill-api-openapi.yml
  format: yaml
  label: Swipe Eway Bill API
  slug: swipe-ewaybill-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-ewaybill-api-openapi.yml
- filename: swipe-expense-v2-api-openapi.yml
  format: yaml
  label: Swipe Expense V2 API
  slug: swipe-expense-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-expense-v2-api-openapi.yml
- filename: swipe-inventory-v2-api-openapi.yml
  format: yaml
  label: Swipe Inventory V2 API
  slug: swipe-inventory-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-inventory-v2-api-openapi.yml
- filename: swipe-payment-api-openapi.yml
  format: yaml
  label: Swipe Payment API
  slug: swipe-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-payment-api-openapi.yml
- filename: swipe-payment-v2-api-openapi.yml
  format: yaml
  label: Swipe Payment V2 API
  slug: swipe-payment-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-payment-v2-api-openapi.yml
- filename: swipe-product-api-openapi.yml
  format: yaml
  label: Swipe Product API
  slug: swipe-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-product-api-openapi.yml
- filename: swipe-product-v2-api-openapi.yml
  format: yaml
  label: Swipe Product V2 API
  slug: swipe-product-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-product-v2-api-openapi.yml
- filename: swipe-subscriptions-api-openapi.yml
  format: yaml
  label: Swipe Subscriptions API
  slug: swipe-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-subscriptions-api-openapi.yml
- filename: swipe-subscriptions-v2-api-openapi.yml
  format: yaml
  label: Swipe Subscriptions V2 API
  slug: swipe-subscriptions-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-subscriptions-v2-api-openapi.yml
- filename: swipe-utility-api-openapi.yml
  format: yaml
  label: Swipe Utility API
  slug: swipe-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-utility-api-openapi.yml
- filename: swipe-utility-v2-api-openapi.yml
  format: yaml
  label: Swipe Utility V2 API
  slug: swipe-utility-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-utility-v2-api-openapi.yml
- filename: swipe-vendor-v2-api-openapi.yml
  format: yaml
  label: Swipe Vendor V2 API
  slug: swipe-vendor-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swipe/openapi/swipe-vendor-v2-api-openapi.yml
auth_types: []
description: Authentication schemes for Swipe API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Swipe Authentication
name_suffix: Authentication
oauth_flows: []
overview: Swipe declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Swipe
provider_slug: swipe
scheme_count: 2
schemes:
- errors:
  - UNAUTHORIZED
  - FORBIDDEN
  evidence: All Swipe API requests are authenticated with an API key sent as a Bearer token.
  header: Authorization
  how_to_obtain: Generate your API key in the Swipe dashboard under the API Integration section; the key is then sent as a Bearer token.
  key_scope: company — keys are scoped to the company they are generated in
  location: header
  name: Bearer
  scheme: bearer
  spec_scheme: bearerAuth
  type: http-bearer
  where: https://app.getswipe.in/user?tab=api_integration
- applies_to: https://app.getswipe.in/api/mcp/sse
  authorization_endpoint: https://app.getswipe.in/api/mcp/authorize
  dynamic_client_registration: https://app.getswipe.in/api/mcp/register
  evidence: Sign in to Swipe when asked, then start a new chat. (https://developers.getswipe.in/swipe-mcp); metadata fetched anonymously 2026-12-24 (HTTP 200)
  flows:
  - authorization_code
  metadata: https://app.getswipe.in/.well-known/oauth-authorization-server
  name: Swipe MCP OAuth
  pkce: S256
  protected_resource_metadata: https://app.getswipe.in/.well-known/oauth-protected-resource
  token_endpoint: https://app.getswipe.in/api/mcp/token
  type: oauth2
slug: swipe-authentication
source_filename: swipe-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.getswipe.in/authentication.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://developers.getswipe.in/authentication.md\nsources:\n- https://developers.getswipe.in/authentication.md\n- https://developers.getswipe.in/quickstart.md\n- https://developers.getswipe.in/swipe-mcp.md\n- https://app.getswipe.in/.well-known/oauth-authorization-server\ndescription: Authentication schemes for Swipe API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: All Swipe API requests are authenticated with an API key sent as a Bearer token.\n  location: header\n  header: Authorization\n  how_to_obtain: Generate your API key in the Swipe dashboard under the API Integration section; the key is then sent as a Bearer token.\n  scheme: bearer\n  spec_scheme: bearerAuth\n  key_scope: company — keys are scoped to the company they are generated in\n  where: https://app.getswipe.in/user?tab=api_integration\n  errors:\n  - UNAUTHORIZED\n  - FORBIDDEN\n- type: oauth2\n  name: Swipe MCP OAuth\n  applies_to: https://app.getswipe.in/api/mcp/sse\n\
  \  flows:\n  - authorization_code\n  pkce: S256\n  dynamic_client_registration: https://app.getswipe.in/api/mcp/register\n  authorization_endpoint: https://app.getswipe.in/api/mcp/authorize\n  token_endpoint: https://app.getswipe.in/api/mcp/token\n  metadata: https://app.getswipe.in/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://app.getswipe.in/.well-known/oauth-protected-resource\n  evidence: Sign in to Swipe when asked, then start a new chat. (https://developers.getswipe.in/swipe-mcp); metadata fetched anonymously 2026-12-24 (HTTP 200)\ndocs: https://developers.getswipe.in/authentication.md\nwebhooks:\n  signature_header: X-Signature\n  algorithm: HMAC-SHA256 hex digest of the raw request body with your webhook secret (per the docs code example)\n"
source_yaml_url: https://artifacts.apis.io/swipe/authentication/swipe-authentication.yml
summary_line: 2 schemes
tags:
- Billing
- Invoicing
- Inventory
- Point-of-Sale
- GST
- E-Invoicing
- Payments
- Accounting
- Small Business
- India
- MCP
---
