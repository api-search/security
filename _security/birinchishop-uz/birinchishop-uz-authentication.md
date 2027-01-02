---
anonymous_access: false
api_key_in: []
api_specs:
- filename: birinchishop-uz-account-api-openapi.yml
  format: yaml
  label: Birinchi Shop Account API
  slug: birinchishop-uz-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birinchishop-uz/openapi/birinchishop-uz-account-api-openapi.yml
- filename: birinchishop-uz-ads-api-openapi.yml
  format: yaml
  label: Birinchi Shop Ads API
  slug: birinchishop-uz-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birinchishop-uz/openapi/birinchishop-uz-ads-api-openapi.yml
- filename: birinchishop-uz-ai-api-openapi.yml
  format: yaml
  label: Birinchi Shop AI API
  slug: birinchishop-uz-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birinchishop-uz/openapi/birinchishop-uz-ai-api-openapi.yml
- filename: birinchishop-uz-events-api-openapi.yml
  format: yaml
  label: Birinchi Shop Events API
  slug: birinchishop-uz-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birinchishop-uz/openapi/birinchishop-uz-events-api-openapi.yml
- filename: birinchishop-uz-links-api-openapi.yml
  format: yaml
  label: Birinchi Shop Links API
  slug: birinchishop-uz-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birinchishop-uz/openapi/birinchishop-uz-links-api-openapi.yml
- filename: birinchishop-uz-meta-api-openapi.yml
  format: yaml
  label: Birinchi Shop Meta API
  slug: birinchishop-uz-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birinchishop-uz/openapi/birinchishop-uz-meta-api-openapi.yml
- filename: birinchishop-uz-offers-api-openapi.yml
  format: yaml
  label: Birinchi Shop Offers API
  slug: birinchishop-uz-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birinchishop-uz/openapi/birinchishop-uz-offers-api-openapi.yml
- filename: birinchishop-uz-orders-api-openapi.yml
  format: yaml
  label: Birinchi Shop Orders API
  slug: birinchishop-uz-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birinchishop-uz/openapi/birinchishop-uz-orders-api-openapi.yml
- filename: birinchishop-uz-sandbox-api-openapi.yml
  format: yaml
  label: Birinchi Shop Sandbox API
  slug: birinchishop-uz-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birinchishop-uz/openapi/birinchishop-uz-sandbox-api-openapi.yml
- filename: birinchishop-uz-stats-api-openapi.yml
  format: yaml
  label: Birinchi Shop Stats API
  slug: birinchishop-uz-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birinchishop-uz/openapi/birinchishop-uz-stats-api-openapi.yml
- filename: birinchishop-uz-webhooks-api-openapi.yml
  format: yaml
  label: Birinchi Shop Webhooks API
  slug: birinchishop-uz-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birinchishop-uz/openapi/birinchishop-uz-webhooks-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Birinchi Shop Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Birinchi Shop secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Birinchi Shop
provider_slug: birinchishop-uz
scheme_count: 2
schemes:
- bearerFormat: bsk_live_<id>_<secret> | bsk_test_<id>_<secret>
  description: 'Test keys (bsk_test_) never create orders/links. Scopes: account:read (Read profile and balance); offers:read (Read the offers catalog); links:read (Read tracking links); links:write (Create tracking links); orders:read (Read orders and their statuses); orders:write (Submit orders (leads)); stats:read (Read statistics); events:read (Read the event feed (order status changes)); webhooks:manage (Man'
  name: ApiKey
  scheme: bearer
  sources:
  - openapi/birinchishop-uz-openapi.yml
  type: http
- description: 'For MCP clients (Claude.ai, ChatGPT...) only: tokens are accepted on /api/v1/mcp, not on REST endpoints. PKCE S256 required; dynamic client registration at /api/v1/oauth/register.'
  flows:
  - authorizationUrl: https://birinchishop.uz/api/v1/oauth/authorize
    flow: authorizationCode
    scopes: 13
    tokenUrl: https://birinchishop.uz/api/v1/oauth/token
  name: OAuth2
  sources:
  - openapi/birinchishop-uz-openapi.yml
  type: oauth2
slug: birinchishop-uz-authentication
source_filename: birinchishop-uz-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://birinchishop.uz/api/v1/guide.md\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: ApiKey\n  type: http\n  scheme: bearer\n  bearerFormat: bsk_live_<id>_<secret> | bsk_test_<id>_<secret>\n  description: 'Test keys (bsk_test_) never create orders/links. Scopes: account:read (Read profile and balance); offers:read (Read the offers catalog); links:read (Read tracking links); links:write (Create tracking links); orders:read (Read orders and their statuses); orders:write (Submit orders (leads)); stats:read (Read statistics); events:read (Read the event feed (order status changes)); webhooks:manage (Man'\n  sources:\n  - openapi/birinchishop-uz-openapi.yml\n- name: OAuth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://birinchishop.uz/api/v1/oauth/authorize\n    tokenUrl: https://birinchishop.uz/api/v1/oauth/token\n    scopes: 13\n  description:\
  \ 'For MCP clients (Claude.ai, ChatGPT...) only: tokens are accepted on /api/v1/mcp, not on REST endpoints. PKCE S256 required; dynamic client registration at /api/v1/oauth/register.'\n  sources:\n  - openapi/birinchishop-uz-openapi.yml\ndocs: https://birinchishop.uz/api/v1/guide.md\nnotes:\n- 'REST and MCP: header \"Authorization: Bearer bsk_live_<id>_<secret>\" (or X-API-Key). Keys are created in the partner panel (Dashboard -> API) with chosen scopes, optional IP allowlist and expiry.'\n- Test keys (bsk_test_<id>_<secret>) work the same way but never create anything; the mode is fixed when the key is created.\n- 'MCP only (Claude.ai / ChatGPT connectors): OAuth 2.1 authorization code + PKCE S256. Access token 1 hour, rotating refresh tokens, connection valid up to 180 days, revocable in the panel.'\n- OAuth tokens are rejected on REST endpoints with error oauth_token_not_allowed; use an API key for REST.\n- The API key is a server-side secret and must never be used from a browser or\
  \ mobile app.\noauth_metadata:\n  protected_resource: https://birinchishop.uz/.well-known/oauth-protected-resource/api/v1/mcp\n  authorization_server: https://birinchishop.uz/.well-known/oauth-authorization-server/api/v1/oauth\n  dynamic_client_registration: https://birinchishop.uz/api/v1/oauth/register\nkey_prefixes:\n  live: bsk_live_\n  test: bsk_test_\n  webhook_secret: whsec_\nenv_vars:\n- BSK_KEY\n- BSK_TEST_KEY\n- BSK_WEBHOOK_SECRET\n"
source_yaml_url: https://artifacts.apis.io/birinchishop-uz/authentication/birinchishop-uz-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Affiliate Marketing
- CPA Network
- E-Commerce
- Cash on Delivery
- Uzbekistan
- Webhook
- MCP
- A2A
- Lead Generation
- Company
---
