---
anonymous_access: false
api_key_in:
- cookie
api_specs:
- filename: tokolaku-id-channels-api-openapi.yml
  format: yaml
  label: Tokolaku Channels API
  slug: tokolaku-id-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokolaku-id/openapi/tokolaku-id-channels-api-openapi.yml
- filename: tokolaku-id-mcp-api-openapi.yml
  format: yaml
  label: Tokolaku MCP API
  slug: tokolaku-id-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokolaku-id/openapi/tokolaku-id-mcp-api-openapi.yml
- filename: tokolaku-id-messaging-api-openapi.yml
  format: yaml
  label: Tokolaku Messaging API
  slug: tokolaku-id-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokolaku-id/openapi/tokolaku-id-messaging-api-openapi.yml
- filename: tokolaku-id-sub-accounts-keys-api-openapi.yml
  format: yaml
  label: Tokolaku Sub-accounts & Keys API
  slug: tokolaku-id-sub-accounts-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokolaku-id/openapi/tokolaku-id-sub-accounts-keys-api-openapi.yml
- filename: tokolaku-id-subscription-api-openapi.yml
  format: yaml
  label: Tokolaku Subscription API
  slug: tokolaku-id-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokolaku-id/openapi/tokolaku-id-subscription-api-openapi.yml
- filename: tokolaku-id-webhooks-api-openapi.yml
  format: yaml
  label: Tokolaku Webhooks API
  slug: tokolaku-id-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokolaku-id/openapi/tokolaku-id-webhooks-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Tokolaku Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tokolaku secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Tokolaku
provider_slug: tokolaku-id
scheme_count: 2
schemes:
- description: 'Secret key developer, format `tk_live_sk_...` (produksi) atau `tk_test_sk_...` (sandbox). Kirim via header `Authorization: Bearer <key>` (atau `X-API-Key: <key>`).'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/tokolaku-id-openapi.yml
  type: http
- description: Endpoint dashboard `/api/dev/*` diautentikasi via sesi login developer (cookie), bukan API key — dipanggil dari aplikasi/dashboard kamu sendiri saat sudah login.
  in: cookie
  name: sessionAuth
  parameter: session
  sources:
  - openapi/tokolaku-id-openapi.yml
  type: apiKey
slug: tokolaku-id-authentication
source_filename: tokolaku-id-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/tokolaku-id-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - cookie\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'Secret key developer, format `tk_live_sk_...` (produksi) atau `tk_test_sk_...`\n    (sandbox). Kirim via header `Authorization: Bearer <key>` (atau `X-API-Key: <key>`).'\n  sources:\n  - openapi/tokolaku-id-openapi.yml\n- name: sessionAuth\n  type: apiKey\n  in: cookie\n  parameter: session\n  description: Endpoint dashboard `/api/dev/*` diautentikasi via sesi login developer (cookie),\n    bukan API key — dipanggil dari aplikasi/dashboard kamu sendiri saat sudah login.\n  sources:\n  - openapi/tokolaku-id-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/tokolaku-id/authentication/tokolaku-id-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Chatbots
- Omnichannel
- UMKM
- Indonesia
- Automation
---
