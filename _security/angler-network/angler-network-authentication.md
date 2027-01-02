---
anonymous_access: false
api_key_in: []
api_specs:
- filename: angler-network-account-api-openapi.yml
  format: yaml
  label: Angler Network Account API
  slug: angler-network-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angler-network/openapi/angler-network-account-api-openapi.yml
- filename: angler-network-account-feeds-api-openapi.yml
  format: yaml
  label: Angler Network Account Feeds API
  slug: angler-network-account-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angler-network/openapi/angler-network-account-feeds-api-openapi.yml
- filename: angler-network-account-webhooks-api-openapi.yml
  format: yaml
  label: Angler Network Account Webhooks API
  slug: angler-network-account-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angler-network/openapi/angler-network-account-webhooks-api-openapi.yml
- filename: angler-network-auth-api-openapi.yml
  format: yaml
  label: Angler Network Auth API
  slug: angler-network-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angler-network/openapi/angler-network-auth-api-openapi.yml
- filename: angler-network-coins-api-openapi.yml
  format: yaml
  label: Angler Network Coins API
  slug: angler-network-coins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angler-network/openapi/angler-network-coins-api-openapi.yml
- filename: angler-network-docs-api-openapi.yml
  format: yaml
  label: Angler Network Docs API
  slug: angler-network-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angler-network/openapi/angler-network-docs-api-openapi.yml
- filename: angler-network-health-api-openapi.yml
  format: yaml
  label: Angler Network Health API
  slug: angler-network-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angler-network/openapi/angler-network-health-api-openapi.yml
- filename: angler-network-news-api-openapi.yml
  format: yaml
  label: Angler Network News API
  slug: angler-network-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angler-network/openapi/angler-network-news-api-openapi.yml
- filename: angler-network-prices-api-openapi.yml
  format: yaml
  label: Angler Network Prices API
  slug: angler-network-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angler-network/openapi/angler-network-prices-api-openapi.yml
- filename: angler-network-sources-api-openapi.yml
  format: yaml
  label: Angler Network Sources API
  slug: angler-network-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angler-network/openapi/angler-network-sources-api-openapi.yml
- filename: angler-network-subdomain-watch-api-openapi.yml
  format: yaml
  label: Angler Network Subdomain Watch API
  slug: angler-network-subdomain-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angler-network/openapi/angler-network-subdomain-watch-api-openapi.yml
- filename: angler-network-ws-api-openapi.yml
  format: yaml
  label: Angler Network Ws API
  slug: angler-network-ws-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angler-network/openapi/angler-network-ws-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Angler Network Authentication
name_suffix: Authentication
oauth_flows: []
overview: Angler Network secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Angler Network
provider_slug: angler-network
scheme_count: 1
schemes:
- bearerFormat: API key
  description: 'The customer API key as `Authorization: Bearer <key>`.'
  name: APIKey
  scheme: bearer
  sources:
  - openapi/angler-network-openapi.yml
  type: http
slug: angler-network-authentication
source_filename: angler-network-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/angler-network-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: APIKey\n  type: http\n  scheme: bearer\n  bearerFormat: API key\n  description: 'The customer API key as `Authorization: Bearer <key>`.'\n  sources:\n  - openapi/angler-network-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/angler-network/authentication/angler-network-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- News
- Financial Data
- Cryptocurrency
- Market Data
- Sentiment Analysis
- MCP
- WebSocket
- Webhook
---
