---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: hubla-co-productions-api-openapi.yml
  format: yaml
  label: Hubla Co Productions API
  slug: hubla-co-productions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubla/openapi/hubla-co-productions-api-openapi.yml
- filename: hubla-coupons-api-openapi.yml
  format: yaml
  label: Hubla Coupons API
  slug: hubla-coupons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubla/openapi/hubla-coupons-api-openapi.yml
- filename: hubla-financial-api-openapi.yml
  format: yaml
  label: Hubla Financial API
  slug: hubla-financial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubla/openapi/hubla-financial-api-openapi.yml
- filename: hubla-integrations-api-openapi.yml
  format: yaml
  label: Hubla Integrations API
  slug: hubla-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubla/openapi/hubla-integrations-api-openapi.yml
- filename: hubla-invoices-api-openapi.yml
  format: yaml
  label: Hubla Invoices API
  slug: hubla-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubla/openapi/hubla-invoices-api-openapi.yml
- filename: hubla-leads-api-openapi.yml
  format: yaml
  label: Hubla Leads API
  slug: hubla-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubla/openapi/hubla-leads-api-openapi.yml
- filename: hubla-members-api-openapi.yml
  format: yaml
  label: Hubla Members API
  slug: hubla-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubla/openapi/hubla-members-api-openapi.yml
- filename: hubla-offers-api-openapi.yml
  format: yaml
  label: Hubla Offers API
  slug: hubla-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubla/openapi/hubla-offers-api-openapi.yml
- filename: hubla-participants-api-openapi.yml
  format: yaml
  label: Hubla Participants API
  slug: hubla-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubla/openapi/hubla-participants-api-openapi.yml
- filename: hubla-products-api-openapi.yml
  format: yaml
  label: Hubla Products API
  slug: hubla-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubla/openapi/hubla-products-api-openapi.yml
- filename: hubla-refunds-api-openapi.yml
  format: yaml
  label: Hubla Refunds API
  slug: hubla-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubla/openapi/hubla-refunds-api-openapi.yml
- filename: hubla-smart-installments-api-openapi.yml
  format: yaml
  label: Hubla Smart Installments API
  slug: hubla-smart-installments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubla/openapi/hubla-smart-installments-api-openapi.yml
- filename: hubla-subscription-api-openapi.yml
  format: yaml
  label: Hubla Subscription API
  slug: hubla-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubla/openapi/hubla-subscription-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Hubla Authentication
name_suffix: Authentication
oauth_flows: []
overview: Hubla secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Hubla
provider_slug: hubla
scheme_count: 2
schemes:
- description: 'API key of the creator integration, sent raw: `Authorization: <api-key>`. Docs: "O cabeçalho `Authorization` recebe a chave crua, sem o prefixo `Bearer`." With the prefix the API answers 401.'
  in: header
  name: ApiKey
  parameter: Authorization
  provisioning: Created in the dashboard under Integrações > Criar nova integração > Tokens de API Pública. The key is shown once and only a hash is stored; limit of 5 active tokens.
  revocation: Revoked from the Tokens de API tab; takes effect on the next request (401).
  sources:
  - openapi/hubla-public-api-openapi.yml
  - https://hubla.gitbook.io/docs/api-publica/configuracao
  type: apiKey
- bearerFormat: hbl_pat_…
  description: 'Personal access token, sent with the `Bearer` scheme: `Authorization: Bearer hbl_pat_…`. Scoped and expiring: a route outside its scopes answers 403 public-api::api-key-scope-insufficient; an expired token answers 401 public-api::api-token-expired.'
  name: Bearer
  scheme: bearer
  scopes_published: false
  sources:
  - openapi/hubla-public-api-openapi.yml
  type: http
slug: hubla-authentication
source_filename: hubla-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://hubla.gitbook.io/docs/api-publica/configuracao\ndocs: https://hubla.gitbook.io/docs/api-publica/configuracao\ndocs_also:\n- https://hubla.gitbook.io/docs/api-publica/introducao\n- https://backend-bff-public-api.platform.hubla.com.br/swagger/v1\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKey\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: 'API key of the creator integration, sent raw: `Authorization: <api-key>`.\n    Docs: \"O cabeçalho `Authorization` recebe a chave crua, sem o prefixo `Bearer`.\" With the\n    prefix the API answers 401.'\n  provisioning: Created in the dashboard under Integrações > Criar nova integração > Tokens\n    de API Pública. The key is shown once and only a hash is stored; limit of 5 active tokens.\n  revocation: Revoked from the Tokens de API tab; takes effect on the next request (401).\n  sources:\n  - openapi/hubla-public-api-openapi.yml\n\
  \  - https://hubla.gitbook.io/docs/api-publica/configuracao\n- name: Bearer\n  type: http\n  scheme: bearer\n  bearerFormat: hbl_pat_…\n  description: 'Personal access token, sent with the `Bearer` scheme: `Authorization: Bearer\n    hbl_pat_…`. Scoped and expiring: a route outside its scopes answers 403 public-api::api-key-scope-insufficient;\n    an expired token answers 401 public-api::api-token-expired.'\n  scopes_published: false\n  sources:\n  - openapi/hubla-public-api-openapi.yml\nother_surfaces:\n- surface: Hubla MCP server (https://mcp-server.platform.hub.la/mcp)\n  description: Connected from the AI app, which opens Hubla's approval screen; the user's approval\n    creates the connection (consent flow documented, mechanism not named).\n  docs: https://hubla.gitbook.io/docs/hubla-mcp/configuracao\n- surface: Webhooks (outbound)\n  description: Each request carries the integration's token in the `x-hubla-token` header for the\n    receiver to verify authenticity.\n  docs: https://hubla.gitbook.io/docs/webhooks/proteja-seu-endpoint\n\
  - surface: Embedded page (iframe) in the members area\n  description: Optional member authentication via an ID token validated against Hubla's public\n    keys (JWKS).\n  docs: https://hubla.gitbook.io/docs/pagina-incorporada-iframe/autenticacao\n"
source_yaml_url: https://artifacts.apis.io/hubla/authentication/hubla-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Payments
- Checkout
- Creator Economy
- Membership
- Subscriptions
- Webhooks
- Brazil
---
