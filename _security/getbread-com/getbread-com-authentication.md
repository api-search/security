---
anonymous_access: false
api_key_in: []
api_specs:
- filename: getbread-com-foundations-openapi.yml
  format: yaml
  label: BreadPay Platform Foundations API
  slug: breadpay-platform-foundations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getbread-com/openapi/getbread-com-foundations-openapi.yml
- filename: getbread-com-buyer-management-openapi.yml
  format: yaml
  label: BreadPay Platform Buyer Management API
  slug: breadpay-platform-buyer-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getbread-com/openapi/getbread-com-buyer-management-openapi.yml
- filename: getbread-com-checkout-openapi.yml
  format: yaml
  label: BreadPay Platform Checkout API
  slug: breadpay-platform-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getbread-com/openapi/getbread-com-checkout-openapi.yml
- filename: getbread-com-merchant-operations-openapi.yml
  format: yaml
  label: BreadPay Platform Merchant Operations API
  slug: breadpay-platform-merchant-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getbread-com/openapi/getbread-com-merchant-operations-openapi.yml
- filename: getbread-com-payments-openapi.yml
  format: yaml
  label: BreadPay Platform Payments API
  slug: breadpay-platform-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getbread-com/openapi/getbread-com-payments-openapi.yml
- filename: getbread-com-servicing-openapi.yml
  format: yaml
  label: BreadPay Platform Servicing API
  slug: breadpay-platform-servicing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getbread-com/openapi/getbread-com-servicing-openapi.yml
- filename: getbread-com-tradein-openapi.yml
  format: yaml
  label: BreadPay Platform Tradein API
  slug: breadpay-platform-tradein-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getbread-com/openapi/getbread-com-tradein-openapi.yml
- filename: getbread-com-webhook-openapi.yml
  format: yaml
  label: BreadPay Platform Webhook API
  slug: breadpay-platform-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getbread-com/openapi/getbread-com-webhook-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Bread Financial Authentication
name_suffix: Authentication
oauth_flows: []
overview: Bread Financial secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Bread Financial
provider_slug: getbread-com
scheme_count: 2
schemes:
- bearerFormat: JWT
  description: The JWT access token provided by the Auth service.
  name: bearerAuthBuyer
  scheme: bearer
  sources:
  - openapi/getbread-com-buyer-management-openapi.yml
  - openapi/getbread-com-checkout-openapi.yml
  - openapi/getbread-com-foundations-openapi.yml
  - openapi/getbread-com-merchant-operations-openapi.yml
  - openapi/getbread-com-servicing-openapi.yml
  - openapi/getbread-com-tradein-openapi.yml
  - openapi/getbread-com-webhook-openapi.yml
  type: http
- description: The string 'Basic [apiKey]:[secret]' should be provided to the Authorization header where '[apiKey]:[secret]' is base64 encoded.
  name: basicAuthService
  scheme: basic
  sources:
  - openapi/getbread-com-foundations-openapi.yml
  type: http
slug: getbread-com-authentication
source_filename: getbread-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://platform-docs.breadpayments.com/bread-developers/docs/api-access\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuthBuyer\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: The JWT access token provided by the Auth service.\n  sources:\n  - openapi/getbread-com-buyer-management-openapi.yml\n  - openapi/getbread-com-checkout-openapi.yml\n  - openapi/getbread-com-foundations-openapi.yml\n  - openapi/getbread-com-merchant-operations-openapi.yml\n  - openapi/getbread-com-servicing-openapi.yml\n  - openapi/getbread-com-tradein-openapi.yml\n  - openapi/getbread-com-webhook-openapi.yml\n- name: basicAuthService\n  type: http\n  scheme: basic\n  description: The string 'Basic [apiKey]:[secret]' should be provided to the Authorization header where '[apiKey]:[secret]' is base64 encoded.\n  sources:\n  - openapi/getbread-com-foundations-openapi.yml\nderived_from: openapi/ (derive-authentication.py)\n\
  docs: https://platform-docs.breadpayments.com/bread-developers/docs/api-access\nflows:\n  service_accounts: 'Two-legged OAuth (Client Credentials). Send apiKey:secret as HTTP Basic to the service authorize endpoint (authorizeService, POST /api/auth/service/authorize) to get a JWT {token, tokenExpiresAt,\n    tokenType: Bearer}.'\n  buyer_tokens: The Foundations spec has OTP send/verify, buyer login/authorize, refresh and service-to-buyer token exchange operations. They are documented here only and were not called.\n  token_use: 'Authorization: Bearer <jwt>. Query-string tokens are not supported.'\n  credential_source: API and secret keys are in the Bread Merchant Portal (bread-onboarding/docs/bread-order-management). Service-account credentials come from partnership-growth@getbread.com (api-access).\n  partner_sandbox: B2B brand-partner APIs (entapi-sandbox.alldata.net) use Basic client_id:client_secret plus a client_token header and an IP allowlist (bread-onboarding/docs/sandbox-access).\n\
  note: payments.openapi3.json declares no securitySchemes.\ntoken_recipe: https://platform-docs.breadpayments.com/bread-developers/recipes/access-token-generation-private-apps-service-accounts\n"
source_yaml_url: https://artifacts.apis.io/getbread-com/authentication/getbread-com-authentication.yml
summary_line: http · 2 schemes
tags:
- Company
- Buy Now Pay Later
- Consumer Financing
- Payments
- Fintech
- Credit Cards
- Ecommerce
- Webhooks
---
