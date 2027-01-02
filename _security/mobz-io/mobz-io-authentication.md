---
anonymous_access: false
api_key_in: []
api_specs:
- filename: mobz-io-public-api-openapi-generated.yml
  format: yaml
  label: Mobzio Public API
  slug: public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobz-io/openapi/_ae-authored/mobz-io-public-api-openapi-generated.yml
- filename: mobz-io-ai-api-openapi-generated.yml
  format: yaml
  label: Mobzio AI API
  slug: ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobz-io/openapi/_ae-authored/mobz-io-ai-api-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: Mobzio Authentication
name_suffix: Authentication
oauth_flows: []
overview: Mobzio declares 5 security scheme(s) across its OpenAPI definitions.
provider_name: Mobzio
provider_slug: mobz-io
scheme_count: 5
schemes:
- api: Mobzio Public API
  docs: https://app.mobz.io/docs/api
  format: 'Authorization: YOUR_KEY or Authorization: Bearer YOUR_KEY'
  header_names:
  - Authorization
  - X-Api-Key
  in: header
  name: public_api_key
  note: 'Ключ создаётся в кабинете: диплинк → Интеграции → Public API. Один ключ привязан к одному диплинку. Keys only in headers, not URL or query.'
  scope: one deeplink workspace
  type: apiKey
- api: Mobzio AI API
  docs: https://app.mobz.io/docs/ai-api
  header_names:
  - Authorization
  - X-Api-Key
  in:
  - query
  - body
  - header
  name: ai_api_key
  note: One key per account; may be passed as query parameter api_key, api_key in the JSON body, Authorization or X-Api-Key header.
  query_param: api_key
  scope: account
  type: apiKey
- api: Mobzio MCP Server
  authorization_url: https://app.mobz.io/oauth/authorize
  docs: https://app.mobz.io/docs/mcp
  flows:
  - authorization_code
  name: mcp_oauth
  pkce: S256
  registration_url: https://app.mobz.io/oauth/register
  scopes:
  - read
  - write
  token_lifetimes:
    access: 1 hour
    refresh: 30 days, rotated on every refresh
  token_url: https://app.mobz.io/oauth/token
  type: oauth2
- api: Mobzio MCP Server
  docs: https://app.mobz.io/docs/mcp
  key_prefix: mcp_
  name: mcp_key
  note: Account key from Profile → AI agents (MCP); shown once, stored only as a hash; up to 10 active keys per account.
  scheme: bearer
  type: http
- api: Mobzio Public API
  docs: https://app.mobz.io/docs/api
  header_names:
  - Authorization
  - X-Mobzio-Webhook-Secret
  in: header
  name: site_orders_webhook_secret
  note: Secret for POST /webhooks/site-orders, created in Integrations → Metrika → Webhook.
  type: apiKey
slug: mobz-io-authentication
source_filename: mobz-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://app.mobz.io/docs/api\n- https://app.mobz.io/docs/ai-api\n- https://app.mobz.io/docs/mcp\ndocs: https://app.mobz.io/docs/api\nschemes:\n- name: public_api_key\n  api: Mobzio Public API\n  type: apiKey\n  in: header\n  header_names:\n  - Authorization\n  - X-Api-Key\n  format: 'Authorization: YOUR_KEY or Authorization: Bearer YOUR_KEY'\n  scope: one deeplink workspace\n  note: 'Ключ создаётся в кабинете: диплинк → Интеграции → Public API. Один ключ привязан к одному диплинку. Keys only in headers, not URL or query.'\n  docs: https://app.mobz.io/docs/api\n- name: ai_api_key\n  api: Mobzio AI API\n  type: apiKey\n  in:\n  - query\n  - body\n  - header\n  header_names:\n  - Authorization\n  - X-Api-Key\n  query_param: api_key\n  scope: account\n  note: One key per account; may be passed as query parameter api_key, api_key in the JSON body, Authorization or X-Api-Key header.\n  docs: https://app.mobz.io/docs/ai-api\n-\
  \ name: mcp_oauth\n  api: Mobzio MCP Server\n  type: oauth2\n  flows:\n  - authorization_code\n  pkce: S256\n  authorization_url: https://app.mobz.io/oauth/authorize\n  token_url: https://app.mobz.io/oauth/token\n  registration_url: https://app.mobz.io/oauth/register\n  scopes:\n  - read\n  - write\n  token_lifetimes:\n    access: 1 hour\n    refresh: 30 days, rotated on every refresh\n  docs: https://app.mobz.io/docs/mcp\n- name: mcp_key\n  api: Mobzio MCP Server\n  type: http\n  scheme: bearer\n  key_prefix: mcp_\n  note: Account key from Profile → AI agents (MCP); shown once, stored only as a hash; up to 10 active keys per account.\n  docs: https://app.mobz.io/docs/mcp\n- name: site_orders_webhook_secret\n  api: Mobzio Public API\n  type: apiKey\n  in: header\n  header_names:\n  - Authorization\n  - X-Mobzio-Webhook-Secret\n  note: Secret for POST /webhooks/site-orders, created in Integrations → Metrika → Webhook.\n  docs: https://app.mobz.io/docs/api\nsummary: Header API keys for the\
  \ Public API (per workspace) and AI API (per account); OAuth 2.1 with PKCE or a Bearer mcp_ key for the MCP server.\n"
source_yaml_url: https://artifacts.apis.io/mobz-io/authentication/mobz-io-authentication.yml
summary_line: 5 schemes
tags:
- Company
- Deep Linking
- Link Shortening
- Marketing Analytics
- Attribution
- Marketplace
- E-Commerce
- MCP
- Artificial Intelligence
- Russia
---
