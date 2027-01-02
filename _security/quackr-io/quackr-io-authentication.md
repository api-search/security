---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: quackr-io-account-api-openapi.yml
  format: yaml
  label: Quackr Account API
  slug: quackr-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quackr-io/openapi/quackr-io-account-api-openapi.yml
- filename: quackr-io-inventory-api-openapi.yml
  format: yaml
  label: Quackr Inventory API
  slug: quackr-io-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quackr-io/openapi/quackr-io-inventory-api-openapi.yml
- filename: quackr-io-per-service-numbers-api-openapi.yml
  format: yaml
  label: Quackr Per-Service Numbers API
  slug: quackr-io-per-service-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quackr-io/openapi/quackr-io-per-service-numbers-api-openapi.yml
- filename: quackr-io-phone-numbers-unlimited-api-openapi.yml
  format: yaml
  label: Quackr Phone Numbers (Unlimited) API
  slug: quackr-io-phone-numbers-unlimited-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quackr-io/openapi/quackr-io-phone-numbers-unlimited-api-openapi.yml
- filename: quackr-io-proxy-sub-users-api-openapi.yml
  format: yaml
  label: Quackr Proxy Sub-users API
  slug: quackr-io-proxy-sub-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quackr-io/openapi/quackr-io-proxy-sub-users-api-openapi.yml
- filename: quackr-io-residential-proxies-api-openapi.yml
  format: yaml
  label: Quackr Residential Proxies API
  slug: quackr-io-residential-proxies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quackr-io/openapi/quackr-io-residential-proxies-api-openapi.yml
- filename: quackr-io-share-links-api-openapi.yml
  format: yaml
  label: Quackr Share Links API
  slug: quackr-io-share-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quackr-io/openapi/quackr-io-share-links-api-openapi.yml
- filename: quackr-io-virtual-cards-api-openapi.yml
  format: yaml
  label: Quackr Virtual Cards API
  slug: quackr-io-virtual-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quackr-io/openapi/quackr-io-virtual-cards-api-openapi.yml
- filename: quackr-io-webhooks-api-openapi.yml
  format: yaml
  label: Quackr Webhooks API
  slug: quackr-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quackr-io/openapi/quackr-io-webhooks-api-openapi.yml
auth_types:
- apiKey
- oauth2
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Quackr Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Quackr secures its APIs with apiKey, oauth2, and http across 3 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Quackr
provider_slug: quackr-io
scheme_count: 3
schemes:
- in: header
  name: ApiKeyAuth
  note: API keys start qk_live_. An account can block user-ID keys on sensitive endpoints, which then need an API key.
  parameter: x-api-key
  sources:
  - https://api.quackr.io/swagger.json
  surface: REST API
  type: apiKey
- flows:
  - authorizationUrl: https://mcp.quackr.io/authorize
    flow: authorizationCode
    pkce: S256
    scopes:
    - numbers:read
    - numbers:purchase
    tokenUrl: https://mcp.quackr.io/token
  name: QuackrOAuth
  sources:
  - https://mcp.quackr.io/.well-known/oauth-authorization-server
  surface: MCP server
  type: oauth2
- name: McpApiKey
  note: MCP key (qk_mcp_...), created in Dashboard > MCP.
  scheme: bearer
  sources:
  - https://quackr.io/mcp
  - https://quackr.io/ai-agent-phone-number/setup
  surface: MCP server
  type: http
slug: quackr-io-authentication
source_filename: quackr-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://api.quackr.io/swagger.json\n- https://quackr.io/ai-agent-phone-number/setup\n- https://mcp.quackr.io/.well-known/oauth-authorization-server\ndocs: https://api.quackr.io/\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  - http\n  api_key_in:\n  - header\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  surface: REST API\n  sources:\n  - https://api.quackr.io/swagger.json\n  note: API keys start qk_live_. An account can block user-ID keys on sensitive endpoints, which then need an API\n    key.\n- name: QuackrOAuth\n  type: oauth2\n  surface: MCP server\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://mcp.quackr.io/authorize\n    tokenUrl: https://mcp.quackr.io/token\n    scopes:\n    - numbers:read\n    - numbers:purchase\n    pkce: S256\n  sources:\n  - https://mcp.quackr.io/.well-known/oauth-authorization-server\n- name:\
  \ McpApiKey\n  type: http\n  scheme: bearer\n  surface: MCP server\n  note: MCP key (qk_mcp_...), created in Dashboard > MCP.\n  sources:\n  - https://quackr.io/mcp\n  - https://quackr.io/ai-agent-phone-number/setup\n"
source_yaml_url: https://artifacts.apis.io/quackr-io/authentication/quackr-io-authentication.yml
summary_line: apiKey/oauth2/http · 3 schemes
tags:
- Communications
- Privacy
- Virtual Numbers
- Telephony
- SMS
- Virtual Cards
- Proxies
---
