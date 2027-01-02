---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: pedidos-ya-authentication-api-openapi.yml
  format: yaml
  label: PedidosYa Authentication API
  slug: pedidos-ya-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pedidos-ya/openapi/pedidos-ya-authentication-api-openapi.yml
- filename: pedidos-ya-catalog-api-openapi.yml
  format: yaml
  label: PedidosYa Catalog API
  slug: pedidos-ya-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pedidos-ya/openapi/pedidos-ya-catalog-api-openapi.yml
- filename: pedidos-ya-category-api-openapi.yml
  format: yaml
  label: PedidosYa Category API
  slug: pedidos-ya-category-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pedidos-ya/openapi/pedidos-ya-category-api-openapi.yml
- filename: pedidos-ya-order-api-openapi.yml
  format: yaml
  label: PedidosYa Order API
  slug: pedidos-ya-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pedidos-ya/openapi/pedidos-ya-order-api-openapi.yml
- filename: pedidos-ya-outlet-management-api-openapi.yml
  format: yaml
  label: PedidosYa Outlet Management API
  slug: pedidos-ya-outlet-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pedidos-ya/openapi/pedidos-ya-outlet-management-api-openapi.yml
- filename: pedidos-ya-promotion-api-openapi.yml
  format: yaml
  label: PedidosYa Promotion API
  slug: pedidos-ya-promotion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pedidos-ya/openapi/pedidos-ya-promotion-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: PedidosYa Authentication
name_suffix: Authentication
oauth_flows:
- clientCredentials
overview: PedidosYa secures its APIs with apiKey and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the clientCredentials flow(s).
provider_name: PedidosYa
provider_slug: pedidos-ya
scheme_count: 3
schemes:
- description: 'Recommended: `HMAC_SIGNATURE` is the preferred, more secure option because it authenticates the exact uncompressed request-body bytes. The `X-DH-Signature` header contains the 64-character lowercase hexadecimal HMAC-SHA256 digest, keyed by the UTF-8 bytes of the configured secret. Capture the raw body before parsing or re-serializing it (decompress first if `Content-Encoding` is used), then compar'
  in: header
  name: WebhookHmacAuth
  parameter: X-DH-Signature
  sources:
  - openapi/pedidos-ya-openapi.yml
  type: apiKey
- description: 'Alternative: In `STATIC_TOKEN` mode, the Partner API sends the configured static token in the `Authorization` header.'
  in: header
  name: WebhookKeyAuth
  parameter: Authorization
  sources:
  - openapi/pedidos-ya-openapi.yml
  type: apiKey
- description: DH Partner API uses OAuth2 with the Client Credentials flow
  flows:
  - flow: clientCredentials
    scopes: 0
    tokenUrl: /v2/oauth/token
  name: oAuth2ClientCredentials
  sources:
  - openapi/pedidos-ya-openapi.yml
  type: oauth2
slug: pedidos-ya-authentication
source_filename: pedidos-ya-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://developer.pedidosya.com/en/documentation/catalog-api-how-to-integrate\ndocs: https://developer.pedidosya.com/en/documentation/catalog-api-how-to-integrate\ndocs_additional:\n- https://developer.pedidosya.com/en/documentation/catalog-api-troubleshooting\nderived_from: openapi/pedidos-ya-openapi.yml\ndocs_notes:\n- Client ID and secret are generated in the Secret Management section of the Partner Portal (or via\n  the Account Manager); up to 10 client_id per chain.\n- Tokens come from POST https://pedidosya.partner.deliveryhero.io/v2/oauth/token (form-encoded grant_type,\n  client_id, client_secret) and expire in 2 hours; one token is valid for all stores under the chain.\n- 'Requests carry \"Authorization: Bearer <access_token>\".'\n- Sandbox credentials are separate and do not work in production.\n- Outbound webhooks are secured with HMAC_SIGNATURE (X-DH-Signature, recommended) or a STATIC_TOKEN;\n  securing the webhook\
  \ is mandatory.\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - clientCredentials\nschemes:\n- name: WebhookHmacAuth\n  type: apiKey\n  in: header\n  parameter: X-DH-Signature\n  description: 'Recommended: `HMAC_SIGNATURE` is the preferred, more secure option because it\n    authenticates the exact uncompressed request-body bytes. The `X-DH-Signature` header contains\n    the 64-character lowercase hexadecimal HMAC-SHA256 digest, keyed by the UTF-8 bytes of the\n    configured secret. Capture the raw body before parsing or re-serializing it (decompress\n    first if `Content-Encoding` is used), then compar'\n  sources:\n  - openapi/pedidos-ya-openapi.yml\n- name: WebhookKeyAuth\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: 'Alternative: In `STATIC_TOKEN` mode, the Partner API sends the configured static\n    token in the `Authorization` header.'\n  sources:\n  - openapi/pedidos-ya-openapi.yml\n- name: oAuth2ClientCredentials\n\
  \  type: oauth2\n  flows:\n  - flow: clientCredentials\n    tokenUrl: /v2/oauth/token\n    scopes: 0\n  description: DH Partner API uses OAuth2 with the Client Credentials flow\n  sources:\n  - openapi/pedidos-ya-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/pedidos-ya/authentication/pedidos-ya-authentication.yml
summary_line: apiKey/oauth2 · 3 schemes
tags:
- Company
- Food Delivery
- Quick Commerce
- Marketplace
- Order
- Catalog
- Promotions
- Latin America
---
