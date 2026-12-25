---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: kiwify-account-api-openapi.yml
  format: yaml
  label: Kiwify Account API
  slug: kiwify-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-account-api-openapi.yml
- filename: kiwify-affiliados-api-openapi.yml
  format: yaml
  label: Kiwify Affiliados API
  slug: kiwify-affiliados-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-affiliados-api-openapi.yml
- filename: kiwify-autenticacao-api-openapi.yml
  format: yaml
  label: Kiwify Autenticação API
  slug: kiwify-autenticacao-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-autenticacao-api-openapi.yml
- filename: kiwify-boleto-payments-api-openapi.yml
  format: yaml
  label: Kiwify Boleto Payments API
  slug: kiwify-boleto-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-boleto-payments-api-openapi.yml
- filename: kiwify-conta-api-openapi.yml
  format: yaml
  label: Kiwify Conta API
  slug: kiwify-conta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-conta-api-openapi.yml
- filename: kiwify-eventos-api-openapi.yml
  format: yaml
  label: Kiwify Eventos API
  slug: kiwify-eventos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-eventos-api-openapi.yml
- filename: kiwify-financeiro-api-openapi.yml
  format: yaml
  label: Kiwify Financeiro API
  slug: kiwify-financeiro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-financeiro-api-openapi.yml
- filename: kiwify-med-incoming-infractions-api-openapi.yml
  format: yaml
  label: Kiwify MED Incoming Infractions API
  slug: kiwify-med-incoming-infractions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-med-incoming-infractions-api-openapi.yml
- filename: kiwify-med-outgoing-disputes-api-openapi.yml
  format: yaml
  label: Kiwify MED Outgoing Disputes API
  slug: kiwify-med-outgoing-disputes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-med-outgoing-disputes-api-openapi.yml
- filename: kiwify-parcelado-api-openapi.yml
  format: yaml
  label: Kiwify Parcelado API
  slug: kiwify-parcelado-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-parcelado-api-openapi.yml
- filename: kiwify-pix-api-openapi.yml
  format: yaml
  label: Kiwify PIX API
  slug: kiwify-pix-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-pix-api-openapi.yml
- filename: kiwify-pix-qr-codes-api-openapi.yml
  format: yaml
  label: Kiwify PIX QR Codes API
  slug: kiwify-pix-qr-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-pix-qr-codes-api-openapi.yml
- filename: kiwify-pix-refunds-api-openapi.yml
  format: yaml
  label: Kiwify PIX Refunds API
  slug: kiwify-pix-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-pix-refunds-api-openapi.yml
- filename: kiwify-produtos-api-openapi.yml
  format: yaml
  label: Kiwify Produtos API
  slug: kiwify-produtos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-produtos-api-openapi.yml
- filename: kiwify-transactions-api-openapi.yml
  format: yaml
  label: Kiwify Transactions API
  slug: kiwify-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-transactions-api-openapi.yml
- filename: kiwify-vendas-api-openapi.yml
  format: yaml
  label: Kiwify Vendas API
  slug: kiwify-vendas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-vendas-api-openapi.yml
- filename: kiwify-webhooks-api-openapi.yml
  format: yaml
  label: Kiwify Webhooks API
  slug: kiwify-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-webhooks-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 6
method: searched
name: Kiwify Authentication
name_suffix: Authentication
oauth_flows:
- clientCredentials
overview: Kiwify secures its APIs with apiKey and oauth2 across 6 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the clientCredentials flow(s).
provider_name: Kiwify
provider_slug: kiwify
scheme_count: 6
schemes:
- description: UUID of the service account (e.g., 550e8400-e29b-41d4-a716-446655440000)
  in: header
  name: AccessId
  parameter: x-access-id
  sources:
  - openapi/kiwify-digital-account-openapi.yml
  type: apiKey
- description: Unix timestamp in milliseconds (e.g., 1704636800000). Must be within 5 minutes of server time.
  in: header
  name: PoPChallenge
  parameter: X-PoP-Challenge
  sources:
  - openapi/kiwify-digital-account-openapi.yml
  type: apiKey
- description: Must be 'service-account' for service account authentication
  in: header
  name: PoPFormat
  parameter: X-PoP-Format
  sources:
  - openapi/kiwify-digital-account-openapi.yml
  type: apiKey
- description: 'EdDSA signature of the request in base64 format. Signs: uri:method:body:timestamp'
  in: header
  name: PoPSignature
  parameter: X-PoP-Signature
  sources:
  - openapi/kiwify-digital-account-openapi.yml
  type: apiKey
- docs: https://docs.kiwify.com.br/api-reference/auth/oauth.md
  flows:
  - flow: clientCredentials
    scopes: 9
    tokenUrl: https://public-api.kiwify.com/v1/oauth/token
  name: OAuth2
  sources:
  - openapi/kiwify-openapi.yml
  type: oauth2
- in: header
  name: AccountIdHeader
  parameter: x-kiwify-account-id
  sources:
  - openapi/kiwify-openapi.yml
  type: apiKey
slug: kiwify-authentication
source_filename: kiwify-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: searched\nsource: https://docs.kiwify.com.br/api-reference/general.md\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - clientCredentials\nschemes:\n- name: AccessId\n  type: apiKey\n  in: header\n  parameter: x-access-id\n  description: UUID of the service account (e.g., 550e8400-e29b-41d4-a716-446655440000)\n  sources:\n  - openapi/kiwify-digital-account-openapi.yml\n- name: PoPChallenge\n  type: apiKey\n  in: header\n  parameter: X-PoP-Challenge\n  description: Unix timestamp in milliseconds (e.g., 1704636800000). Must be within 5 minutes of server time.\n  sources:\n  - openapi/kiwify-digital-account-openapi.yml\n- name: PoPFormat\n  type: apiKey\n  in: header\n  parameter: X-PoP-Format\n  description: Must be 'service-account' for service account authentication\n  sources:\n  - openapi/kiwify-digital-account-openapi.yml\n- name: PoPSignature\n  type: apiKey\n  in: header\n  parameter: X-PoP-Signature\n\
  \  description: 'EdDSA signature of the request in base64 format. Signs: uri:method:body:timestamp'\n  sources:\n  - openapi/kiwify-digital-account-openapi.yml\n- name: OAuth2\n  type: oauth2\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://public-api.kiwify.com/v1/oauth/token\n    scopes: 9\n  sources:\n  - openapi/kiwify-openapi.yml\n  docs: https://docs.kiwify.com.br/api-reference/auth/oauth.md\n- name: AccountIdHeader\n  type: apiKey\n  in: header\n  parameter: x-kiwify-account-id\n  sources:\n  - openapi/kiwify-openapi.yml\nderived_from: openapi/kiwify-digital-account-openapi.yml, openapi/kiwify-openapi.yml\ndocs: https://docs.kiwify.com.br/api-reference/general.md\ndocs_additional:\n- https://docs.kiwify.com.br/api-reference/auth/oauth.md\nnotes:\n  kiwify-api: 'Create an API Key in the dashboard (Apps > API > Criar API Key), copy the client_secret, exchange\n    it at POST https://public-api.kiwify.com/v1/oauth/token (application/x-www-form-urlencoded) for a Bearer\
  \ token,\n    and send \"Authorization: Bearer <token>\" plus \"x-kiwify-account-id: <account_id>\" on every call.'\n  token_lifetime_quote: Ele expira em `96 horas`. Não o gere toda vez antes de chamar um endpoint.\n  token_lifetime_example: The /oauth/token example response shows expires_in 86400.\n  digital-account-api: 'Service-account authentication: x-access-id plus X-PoP-Challenge, X-PoP-Format and X-PoP-Signature\n    (EdDSA proof-of-possession) headers, per the provider OpenAPI.'\n"
source_yaml_url: https://artifacts.apis.io/kiwify/authentication/kiwify-authentication.yml
summary_line: apiKey/oauth2 · 6 schemes
tags:
- Company
- Creator Economy
- Online Courses
- Digital Products
- Payments
- Checkout
- E-Commerce
- Brazil
- MCP
- Webhooks
---
