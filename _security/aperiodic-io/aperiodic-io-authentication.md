---
anonymous_access: false
api_key_in: []
api_specs:
- filename: aperiodic-io-live-feed-asyncapi.yml
  format: yaml
  label: Aperiodic Live Feed
  slug: aperiodic-live-feed
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/aperiodic-io/asyncapi/aperiodic-io-live-feed-asyncapi.yml
- filename: aperiodic-io-derivatives-api-openapi.yml
  format: yaml
  label: Aperiodic Derivatives API
  slug: aperiodic-io-derivatives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aperiodic-io/openapi/aperiodic-io-derivatives-api-openapi.yml
- filename: aperiodic-io-indices-api-openapi.yml
  format: yaml
  label: Aperiodic Indices API
  slug: aperiodic-io-indices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aperiodic-io/openapi/aperiodic-io-indices-api-openapi.yml
- filename: aperiodic-io-l1-top-of-book-api-openapi.yml
  format: yaml
  label: Aperiodic L1 (Top of Book) API
  slug: aperiodic-io-l1-top-of-book-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aperiodic-io/openapi/aperiodic-io-l1-top-of-book-api-openapi.yml
- filename: aperiodic-io-l2-order-book-api-openapi.yml
  format: yaml
  label: Aperiodic L2 (Order Book) API
  slug: aperiodic-io-l2-order-book-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aperiodic-io/openapi/aperiodic-io-l2-order-book-api-openapi.yml
- filename: aperiodic-io-market-data-api-openapi.yml
  format: yaml
  label: Aperiodic Market Data API
  slug: aperiodic-io-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aperiodic-io/openapi/aperiodic-io-market-data-api-openapi.yml
- filename: aperiodic-io-metadata-api-openapi.yml
  format: yaml
  label: Aperiodic Metadata API
  slug: aperiodic-io-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aperiodic-io/openapi/aperiodic-io-metadata-api-openapi.yml
- filename: aperiodic-io-trades-api-openapi.yml
  format: yaml
  label: Aperiodic Trades API
  slug: aperiodic-io-trades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aperiodic-io/openapi/aperiodic-io-trades-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Aperiodic Authentication
name_suffix: Authentication
oauth_flows: []
overview: Aperiodic declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Aperiodic
provider_slug: aperiodic-io
scheme_count: 2
schemes:
- applies_to:
  - REST
  - WebSocket
  - MCP
  description: API key from account settings (https://aperiodic.io/home/api); used by REST, WebSocket live feed and MCP.
  header: X-API-KEY
  in: header
  name: apiKey
  type: apiKey
- applies_to:
  - MCP
  authorization_url: https://aperiodic.io/oauth/authorize
  dynamic_client_registration: https://aperiodic.io/oauth/register
  flows:
  - authorization_code
  name: mcp-oauth
  note: OAuth sign-ins do not work on the WebSocket stream.
  pkce: S256
  scopes:
  - mcp:read
  - offline_access
  token_url: https://aperiodic.io/oauth/token
  type: oauth2
slug: aperiodic-io-authentication
source_filename: aperiodic-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: openapi/aperiodic-io-openapi.yml; https://aperiodic.io/llms-full.txt; https://aperiodic.io/.well-known/oauth-authorization-server\ndocs: https://aperiodic.io/llms-full.txt\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  header: X-API-KEY\n  description: API key from account settings (https://aperiodic.io/home/api); used by REST, WebSocket live feed and MCP.\n  applies_to:\n  - REST\n  - WebSocket\n  - MCP\n- name: mcp-oauth\n  type: oauth2\n  flows:\n  - authorization_code\n  pkce: S256\n  authorization_url: https://aperiodic.io/oauth/authorize\n  token_url: https://aperiodic.io/oauth/token\n  dynamic_client_registration: https://aperiodic.io/oauth/register\n  scopes:\n  - mcp:read\n  - offline_access\n  applies_to:\n  - MCP\n  note: OAuth sign-ins do not work on the WebSocket stream.\npreview_key: DEMO-KEY (preview slice only)\n"
source_yaml_url: https://artifacts.apis.io/aperiodic-io/authentication/aperiodic-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Market Data
- Cryptocurrency
- Tokenized Assets
- Derivatives
- Market Microstructure
- Financial Data
- MCP
---
