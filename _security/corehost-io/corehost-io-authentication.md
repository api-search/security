---
anonymous_access: false
api_key_in: []
api_specs:
- filename: corehost-io-account-api-openapi.yml
  format: yaml
  label: CoreHost Account API
  slug: corehost-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corehost-io/openapi/corehost-io-account-api-openapi.yml
- filename: corehost-io-apps-api-openapi.yml
  format: yaml
  label: CoreHost Apps API
  slug: corehost-io-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corehost-io/openapi/corehost-io-apps-api-openapi.yml
- filename: corehost-io-backups-api-openapi.yml
  format: yaml
  label: CoreHost Backups API
  slug: corehost-io-backups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corehost-io/openapi/corehost-io-backups-api-openapi.yml
- filename: corehost-io-billing-api-openapi.yml
  format: yaml
  label: CoreHost Billing API
  slug: corehost-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corehost-io/openapi/corehost-io-billing-api-openapi.yml
- filename: corehost-io-public-api-openapi.yml
  format: yaml
  label: CoreHost Public API
  slug: corehost-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corehost-io/openapi/corehost-io-public-api-openapi.yml
- filename: corehost-io-requests-api-openapi.yml
  format: yaml
  label: CoreHost Requests API
  slug: corehost-io-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corehost-io/openapi/corehost-io-requests-api-openapi.yml
- filename: corehost-io-settings-api-openapi.yml
  format: yaml
  label: CoreHost Settings API
  slug: corehost-io-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corehost-io/openapi/corehost-io-settings-api-openapi.yml
- filename: corehost-io-token-management-api-openapi.yml
  format: yaml
  label: CoreHost Token management API
  slug: corehost-io-token-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corehost-io/openapi/corehost-io-token-management-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: CoreHost Authentication
name_suffix: Authentication
oauth_flows: []
overview: CoreHost secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: CoreHost
provider_slug: corehost-io
scheme_count: 2
schemes:
- bearerFormat: chk_ API token
  description: 'An API token from Settings > API tokens, sent as `Authorization: Bearer chk_...`.'
  name: bearerToken
  scheme: bearer
  sources:
  - openapi/corehost-io-openapi.yml
  type: http
- description: OAuth 2.1 with PKCE (S256) on https://mcp.corehost.io/mcp; client ID metadata documents and dynamic client registration; access tokens last an hour and refresh tokens rotate.
  name: mcpOAuth
  sources:
  - https://corehost.io/developers/mcp
  - https://mcp.corehost.io/.well-known/oauth-authorization-server
  type: oauth2
slug: corehost-io-authentication
source_filename: corehost-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://corehost.io/developers/api\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerToken\n  type: http\n  scheme: bearer\n  bearerFormat: chk_ API token\n  description: 'An API token from Settings > API tokens, sent as `Authorization: Bearer chk_...`.'\n  sources:\n  - openapi/corehost-io-openapi.yml\n- name: mcpOAuth\n  type: oauth2\n  description: OAuth 2.1 with PKCE (S256) on https://mcp.corehost.io/mcp; client ID metadata documents and dynamic client registration; access tokens last an hour and refresh tokens rotate.\n  sources:\n  - https://corehost.io/developers/mcp\n  - https://mcp.corehost.io/.well-known/oauth-authorization-server\ndocs: https://corehost.io/developers/api\ntoken_policy:\n  prefix: chk_\n  max_active: 5\n  expiry_options: 30, 90 or 365 days, or never\n  revocation: within 60 seconds\n  access_levels:\n  - read\n  - request\n  - full\n"
source_yaml_url: https://artifacts.apis.io/corehost-io/authentication/corehost-io-authentication.yml
summary_line: http · 2 schemes
tags:
- Company
- Hosting
- Managed Hosting
- Open Source
- Self-Hosting
- Cloud
- MCP
- Backups
---
