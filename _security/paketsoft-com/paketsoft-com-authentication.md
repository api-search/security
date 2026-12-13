---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: paketsoft-com-katalog-api-openapi.yml
  format: yaml
  label: PaketSoft Katalog API
  slug: paketsoft-com-katalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paketsoft-com/openapi/paketsoft-com-katalog-api-openapi.yml
- filename: paketsoft-com-kuponlar-api-openapi.yml
  format: yaml
  label: PaketSoft Kuponlar API
  slug: paketsoft-com-kuponlar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paketsoft-com/openapi/paketsoft-com-kuponlar-api-openapi.yml
- filename: paketsoft-com-m-teriler-api-openapi.yml
  format: yaml
  label: PaketSoft Müşteriler API
  slug: paketsoft-com-m-teriler-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paketsoft-com/openapi/paketsoft-com-m-teriler-api-openapi.yml
- filename: paketsoft-com-r-nler-api-openapi.yml
  format: yaml
  label: PaketSoft Ürünler API
  slug: paketsoft-com-r-nler-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paketsoft-com/openapi/paketsoft-com-r-nler-api-openapi.yml
- filename: paketsoft-com-rapor-api-openapi.yml
  format: yaml
  label: PaketSoft Rapor API
  slug: paketsoft-com-rapor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paketsoft-com/openapi/paketsoft-com-rapor-api-openapi.yml
- filename: paketsoft-com-sipari-ler-api-openapi.yml
  format: yaml
  label: PaketSoft Siparişler API
  slug: paketsoft-com-sipari-ler-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paketsoft-com/openapi/paketsoft-com-sipari-ler-api-openapi.yml
- filename: paketsoft-com-webhooklar-api-openapi.yml
  format: yaml
  label: PaketSoft Webhooklar API
  slug: paketsoft-com-webhooklar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paketsoft-com/openapi/paketsoft-com-webhooklar-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: PaketSoft Authentication
name_suffix: Authentication
oauth_flows: []
overview: PaketSoft secures its APIs with apiKey and http across 4 declared security schemes, as derived from its OpenAPI definitions.
provider_name: PaketSoft
provider_slug: paketsoft-com
scheme_count: 4
schemes:
- description: pk_ ile başlayan anahtar
  in: header
  name: apiKey
  parameter: X-Api-Key
  sources:
  - openapi/paketsoft-com-katalog-api-openapi.yml
  - openapi/paketsoft-com-kuponlar-api-openapi.yml
  - openapi/paketsoft-com-m-teriler-api-openapi.yml
  - openapi/paketsoft-com-r-nler-api-openapi.yml
  - openapi/paketsoft-com-rapor-api-openapi.yml
  - openapi/paketsoft-com-sipari-ler-api-openapi.yml
  - openapi/paketsoft-com-webhooklar-api-openapi.yml
  type: apiKey
- description: sk_ ile başlayan gizli anahtar
  in: header
  name: apiSecret
  parameter: X-Api-Secret
  sources:
  - openapi/paketsoft-com-katalog-api-openapi.yml
  - openapi/paketsoft-com-kuponlar-api-openapi.yml
  - openapi/paketsoft-com-m-teriler-api-openapi.yml
  - openapi/paketsoft-com-r-nler-api-openapi.yml
  - openapi/paketsoft-com-rapor-api-openapi.yml
  - openapi/paketsoft-com-sipari-ler-api-openapi.yml
  - openapi/paketsoft-com-webhooklar-api-openapi.yml
  type: apiKey
- description: base64(anahtar:gizli)
  name: basic
  scheme: basic
  sources:
  - openapi/paketsoft-com-katalog-api-openapi.yml
  - openapi/paketsoft-com-kuponlar-api-openapi.yml
  - openapi/paketsoft-com-m-teriler-api-openapi.yml
  - openapi/paketsoft-com-r-nler-api-openapi.yml
  - openapi/paketsoft-com-rapor-api-openapi.yml
  - openapi/paketsoft-com-sipari-ler-api-openapi.yml
  - openapi/paketsoft-com-webhooklar-api-openapi.yml
  type: http
- applies_to: MCP /api/mcp only
  discovery: store /.well-known/oauth-protected-resource
  flow: authorization_code + PKCE (OAuth 2.1), dynamic client registration
  lifetimes:
    access_token: 1 saat
    code: 5 dakika
    refresh_token: 60 gün
  name: mcpOAuth
  source: https://developer.paketsoft.com/mcp-oauth
  token_format: Bearer psm_…
  type: oauth2
slug: paketsoft-com-authentication
source_filename: paketsoft-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: searched\nsource: https://developer.paketsoft.com/kimlik\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  description: pk_ ile başlayan anahtar\n  sources:\n  - openapi/paketsoft-com-katalog-api-openapi.yml\n  - openapi/paketsoft-com-kuponlar-api-openapi.yml\n  - openapi/paketsoft-com-m-teriler-api-openapi.yml\n  - openapi/paketsoft-com-r-nler-api-openapi.yml\n  - openapi/paketsoft-com-rapor-api-openapi.yml\n  - openapi/paketsoft-com-sipari-ler-api-openapi.yml\n  - openapi/paketsoft-com-webhooklar-api-openapi.yml\n- name: apiSecret\n  type: apiKey\n  in: header\n  parameter: X-Api-Secret\n  description: sk_ ile başlayan gizli anahtar\n  sources:\n  - openapi/paketsoft-com-katalog-api-openapi.yml\n  - openapi/paketsoft-com-kuponlar-api-openapi.yml\n  - openapi/paketsoft-com-m-teriler-api-openapi.yml\n  - openapi/paketsoft-com-r-nler-api-openapi.yml\n\
  \  - openapi/paketsoft-com-rapor-api-openapi.yml\n  - openapi/paketsoft-com-sipari-ler-api-openapi.yml\n  - openapi/paketsoft-com-webhooklar-api-openapi.yml\n- name: basic\n  type: http\n  scheme: basic\n  description: base64(anahtar:gizli)\n  sources:\n  - openapi/paketsoft-com-katalog-api-openapi.yml\n  - openapi/paketsoft-com-kuponlar-api-openapi.yml\n  - openapi/paketsoft-com-m-teriler-api-openapi.yml\n  - openapi/paketsoft-com-r-nler-api-openapi.yml\n  - openapi/paketsoft-com-rapor-api-openapi.yml\n  - openapi/paketsoft-com-sipari-ler-api-openapi.yml\n  - openapi/paketsoft-com-webhooklar-api-openapi.yml\n- name: mcpOAuth\n  type: oauth2\n  flow: authorization_code + PKCE (OAuth 2.1), dynamic client registration\n  applies_to: MCP /api/mcp only\n  token_format: Bearer psm_…\n  lifetimes:\n    code: 5 dakika\n    access_token: 1 saat\n    refresh_token: 60 gün\n  discovery: store /.well-known/oauth-protected-resource\n  source: https://developer.paketsoft.com/mcp-oauth\ndocs: https://developer.paketsoft.com/kimlik\n\
  notes:\n- 'Key prefixes: API Key pk_, Secret sk_. Precedence: Basic -> X-Api-Key/X-Api-Secret -> legacy Bearer.'\n- 'Keys: scope okuma|yazma, expiry 0/30/90/365 days, optional exact-match IP allow list; up to 20 active keys; managed by the store owner (Palet\n  and above).'\ndocs_also:\n- https://developer.paketsoft.com/mcp-oauth\n"
source_yaml_url: https://artifacts.apis.io/paketsoft-com/authentication/paketsoft-com-authentication.yml
summary_line: apiKey/http · 4 schemes
tags:
- E-Commerce
- Turkish
- Store
- Webhook
- MCP
- Order
- Inventory
---
