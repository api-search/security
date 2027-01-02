---
anonymous_access: false
api_key_in: []
api_specs:
- filename: take-app-categories-api-openapi.yml
  format: yaml
  label: Take App Categories API
  slug: take-app-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/take-app/openapi/take-app-categories-api-openapi.yml
- filename: take-app-customers-api-openapi.yml
  format: yaml
  label: Take App Customers API
  slug: take-app-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/take-app/openapi/take-app-customers-api-openapi.yml
- filename: take-app-inventory-api-openapi.yml
  format: yaml
  label: Take App Inventory API
  slug: take-app-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/take-app/openapi/take-app-inventory-api-openapi.yml
- filename: take-app-me-api-openapi.yml
  format: yaml
  label: Take App Me API
  slug: take-app-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/take-app/openapi/take-app-me-api-openapi.yml
- filename: take-app-message-templates-api-openapi.yml
  format: yaml
  label: Take App Message templates API
  slug: take-app-message-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/take-app/openapi/take-app-message-templates-api-openapi.yml
- filename: take-app-messages-api-openapi.yml
  format: yaml
  label: Take App Messages API
  slug: take-app-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/take-app/openapi/take-app-messages-api-openapi.yml
- filename: take-app-orders-api-openapi.yml
  format: yaml
  label: Take App Orders API
  slug: take-app-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/take-app/openapi/take-app-orders-api-openapi.yml
- filename: take-app-products-api-openapi.yml
  format: yaml
  label: Take App Products API
  slug: take-app-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/take-app/openapi/take-app-products-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Take App Authentication
name_suffix: Authentication
oauth_flows: []
overview: Take App secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Take App
provider_slug: take-app
scheme_count: 2
schemes:
- applies_to: Merchant API V2
  description: 'Merchant API V2 token. Pass as `Authorization: Bearer <token>`.'
  errors:
    '401': authentication_error — missing or invalid token
    '403': permission_error — reserved for future scope checks
  management: Admin dashboard Settings -> Integrations -> API keys
  name: bearerAuth
  requirement: Business plan or higher
  scheme: bearer
  sources:
  - openapi/take-app-openapi.yml
  - https://platform.take.app/api-reference/v2/introduction
  type: http
- applies_to: MCP server https://take.app/api/mcp
  dynamic_client_registration: true
  flows:
    authorizationCode:
      authorizationUrl: https://take.app/admin/mcp/authorize
      pkce: S256
      scopes:
        all: full store access
      tokenUrl: https://take.app/api/mcp/oauth/token
  name: mcpOAuth
  registration_endpoint: https://take.app/api/mcp/oauth/register
  sources:
  - https://platform.take.app/mcp/authentication
  - https://take.app/.well-known/oauth-authorization-server
  type: oauth2
slug: take-app-authentication
source_filename: take-app-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://platform.take.app/api-reference/v2/introduction\ndocs: https://platform.take.app/api-reference/v2/introduction\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  applies_to: Merchant API V2\n  description: 'Merchant API V2 token. Pass as `Authorization: Bearer <token>`.'\n  errors:\n    '401': authentication_error — missing or invalid token\n    '403': permission_error — reserved for future scope checks\n  management: Admin dashboard Settings -> Integrations -> API keys\n  requirement: Business plan or higher\n  sources:\n  - openapi/take-app-openapi.yml\n  - https://platform.take.app/api-reference/v2/introduction\n- name: mcpOAuth\n  type: oauth2\n  applies_to: MCP server https://take.app/api/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://take.app/admin/mcp/authorize\n      tokenUrl: https://take.app/api/mcp/oauth/token\n      pkce: S256\n\
  \      scopes:\n        all: full store access\n  registration_endpoint: https://take.app/api/mcp/oauth/register\n  dynamic_client_registration: true\n  sources:\n  - https://platform.take.app/mcp/authentication\n  - https://take.app/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/take-app/authentication/take-app-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Commerce
- WhatsApp
- Online Store
- Order
- Payments
- Point-of-Sale
- MCP
---
