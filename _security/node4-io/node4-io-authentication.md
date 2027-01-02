---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: node4-io-account-api-openapi.yml
  format: yaml
  label: Node4 Account API
  slug: node4-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/node4-io/openapi/node4-io-account-api-openapi.yml
- filename: node4-io-billing-api-openapi.yml
  format: yaml
  label: Node4 Billing API
  slug: node4-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/node4-io/openapi/node4-io-billing-api-openapi.yml
- filename: node4-io-credentials-api-openapi.yml
  format: yaml
  label: Node4 Credentials API
  slug: node4-io-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/node4-io/openapi/node4-io-credentials-api-openapi.yml
- filename: node4-io-gateways-api-openapi.yml
  format: yaml
  label: Node4 Gateways API
  slug: node4-io-gateways-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/node4-io/openapi/node4-io-gateways-api-openapi.yml
- filename: node4-io-geo-api-openapi.yml
  format: yaml
  label: Node4 Geo API
  slug: node4-io-geo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/node4-io/openapi/node4-io-geo-api-openapi.yml
- filename: node4-io-ip-whitelist-api-openapi.yml
  format: yaml
  label: Node4 IP whitelist API
  slug: node4-io-ip-whitelist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/node4-io/openapi/node4-io-ip-whitelist-api-openapi.yml
- filename: node4-io-proxies-api-openapi.yml
  format: yaml
  label: Node4 Proxies API
  slug: node4-io-proxies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/node4-io/openapi/node4-io-proxies-api-openapi.yml
- filename: node4-io-purchasing-api-openapi.yml
  format: yaml
  label: Node4 Purchasing API
  slug: node4-io-purchasing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/node4-io/openapi/node4-io-purchasing-api-openapi.yml
- filename: node4-io-sub-users-api-openapi.yml
  format: yaml
  label: Node4 Sub Users API
  slug: node4-io-sub-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/node4-io/openapi/node4-io-sub-users-api-openapi.yml
- filename: node4-io-support-restricted-api-openapi.yml
  format: yaml
  label: Node4 Support (restricted) API
  slug: node4-io-support-restricted-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/node4-io/openapi/node4-io-support-restricted-api-openapi.yml
- filename: node4-io-usage-api-openapi.yml
  format: yaml
  label: Node4 Usage API
  slug: node4-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/node4-io/openapi/node4-io-usage-api-openapi.yml
- filename: node4-io-webhooks-api-openapi.yml
  format: yaml
  label: Node4 Webhooks API
  slug: node4-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/node4-io/openapi/node4-io-webhooks-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Node4 Authentication
name_suffix: Authentication
oauth_flows: []
overview: Node4 secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Node4
provider_slug: node4-io
scheme_count: 3
schemes:
- description: 'Authorization: Bearer n4k_...'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/node4-io-openapi.yml
  type: http
- in: header
  name: apiKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/node4-io-openapi.yml
  type: apiKey
- applies_to: https://node4.io/mcp
  authorization_url: https://node4.io/oauth/authorize
  flows:
  - authorization_code
  - refresh_token
  name: mcpOAuth
  scopes:
  - node4:read
  - node4:write
  sources:
  - https://node4.io/.well-known/oauth-authorization-server
  token_url: https://node4.io/oauth/token
  type: oauth2
slug: node4-io-authentication
source_filename: node4-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://node4.io/help/getting-started-with-the-node4-api\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'Authorization: Bearer n4k_...'\n  sources:\n  - openapi/node4-io-openapi.yml\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/node4-io-openapi.yml\n- name: mcpOAuth\n  type: oauth2\n  flows:\n  - authorization_code\n  - refresh_token\n  authorization_url: https://node4.io/oauth/authorize\n  token_url: https://node4.io/oauth/token\n  scopes:\n  - node4:read\n  - node4:write\n  applies_to: https://node4.io/mcp\n  sources:\n  - https://node4.io/.well-known/oauth-authorization-server\ndocs: https://node4.io/help/authentication\nkey_prefix: n4k_\nnotes:\n- Management API keys authenticate the REST API only and are not accepted as a proxy password.\n- Proxies authenticate with\
  \ username and password or IP whitelisting, separate from the API.\n- The MCP connector uses OAuth 2.0 authorization code with dynamic client registration (issuer https://node4.io).\n"
source_yaml_url: https://artifacts.apis.io/node4-io/authentication/node4-io-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Company
- Proxies
- Web Scraping
- Datacenter Proxies
- Residential Proxies
- Networking
- MCP
- Data Collection
---
