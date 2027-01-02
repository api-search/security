---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tpaga-otp-payments-openapi-generated.yml
  format: yaml
  label: Tpaga OTP Payments API
  slug: otp-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tpaga/openapi/_ae-authored/tpaga-otp-payments-openapi-generated.yml
- filename: tpaga-pos-payments-openapi-generated.yml
  format: yaml
  label: Tpaga POS Payments API v2
  slug: pos-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tpaga/openapi/_ae-authored/tpaga-pos-payments-openapi-generated.yml
- filename: tpaga-merchant-payments-openapi-generated.yml
  format: yaml
  label: Tpaga Merchant Payments API (Miniapps and Payment Links)
  slug: merchant-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tpaga/openapi/_ae-authored/tpaga-merchant-payments-openapi-generated.yml
- filename: tpaga-banking-openapi-generated.yml
  format: yaml
  label: Tpaga Banking APIs
  slug: banking-apis
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tpaga/openapi/_ae-authored/tpaga-banking-openapi-generated.yml
- filename: tpaga-payments-openapi-generated.yml
  format: yaml
  label: Tpaga Payments APIs
  slug: payments-apis
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tpaga/openapi/_ae-authored/tpaga-payments-openapi-generated.yml
- filename: tpaga-value-added-openapi-generated.yml
  format: yaml
  label: Tpaga Value-Added APIs
  slug: value-added-apis
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tpaga/openapi/_ae-authored/tpaga-value-added-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Tpaga Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tpaga declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Tpaga
provider_slug: tpaga
scheme_count: 3
schemes:
- applies_to:
  - Tpaga OTP Payments API
  - Tpaga POS Payments API v2
  - Tpaga Ledger API
  environments: separate keys for staging and production, issued by Tpaga
  evidence: Tpaga provides separate API keys for staging and production. Keep them secret.
  format: 'raw key value, no Bearer prefix (example in docs: mak-1234512345)'
  header: Authorization
  in: header
  name: merchant-api-key
  type: apiKey
- applies_to:
  - Tpaga Merchant Payments API (Miniapps and Payment Links)
  bearerFormat: JWT
  evidence: 'Los endpoints de esta guía deben consumirse con Authorization: Bearer <jwt-token> obtenido en POST /login_miniapp .'
  name: miniapp-bearer-jwt
  scheme: bearer
  token_endpoint: POST /login_miniapp (miniapp_token + api_key)
  type: http
- applies_to:
  - Tpaga Banking APIs
  - Tpaga Payments APIs
  - Tpaga Value-Added APIs
  evidence: Autenticación OAuth 2.0, respuestas JSON y documentación clara.
  name: oauth2-claimed
  note: Catalog pages state "Autenticación OAuth 2.0" but publish no flows, token URL or scopes.
  type: oauth2
slug: tpaga-authentication
source_filename: tpaga-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://docs.tpaga.co/en/wallet/otp/otp_payments.html\n- https://miniapps.docs.tpaga.co/\n- https://docs.tpaga.co/en/wallet/ledger/ledger.html\n- https://tpaga.co/apis/pagos\ndocs: https://docs.tpaga.co/en/wallet/otp/otp_payments.html\nschemes:\n- name: merchant-api-key\n  type: apiKey\n  in: header\n  header: Authorization\n  format: 'raw key value, no Bearer prefix (example in docs: mak-1234512345)'\n  applies_to:\n  - Tpaga OTP Payments API\n  - Tpaga POS Payments API v2\n  - Tpaga Ledger API\n  environments: separate keys for staging and production, issued by Tpaga\n  evidence: Tpaga provides separate API keys for staging and production. Keep them secret.\n- name: miniapp-bearer-jwt\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  token_endpoint: POST /login_miniapp (miniapp_token + api_key)\n  applies_to:\n  - Tpaga Merchant Payments API (Miniapps and Payment Links)\n  evidence: 'Los endpoints de esta guía deben\
  \ consumirse con Authorization: Bearer <jwt-token> obtenido en POST /login_miniapp\n    .'\n- name: oauth2-claimed\n  type: oauth2\n  applies_to:\n  - Tpaga Banking APIs\n  - Tpaga Payments APIs\n  - Tpaga Value-Added APIs\n  note: Catalog pages state \"Autenticación OAuth 2.0\" but publish no flows, token URL or scopes.\n  evidence: Autenticación OAuth 2.0, respuestas JSON y documentación clara.\nonboarding: 'Credentials are issued by Tpaga after contact: \"Cuéntanos tu caso y te damos credenciales de sandbox en menos\n  de 24 horas.\" (https://tpaga.co/apis)'\n"
source_yaml_url: https://artifacts.apis.io/tpaga/authentication/tpaga-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Payments
- Digital Wallet
- Fintech
- Colombia
- Banking
- Disbursements
---
