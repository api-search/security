---
anonymous_access: false
api_key_in: []
api_specs:
- filename: phonekit-io-allowance-api-openapi.yml
  format: yaml
  label: Phonekit Allowance API
  slug: phonekit-io-allowance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-allowance-api-openapi.yml
- filename: phonekit-io-deliveries-api-openapi.yml
  format: yaml
  label: Phonekit Deliveries API
  slug: phonekit-io-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-deliveries-api-openapi.yml
- filename: phonekit-io-inventory-api-openapi.yml
  format: yaml
  label: Phonekit Inventory API
  slug: phonekit-io-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-inventory-api-openapi.yml
- filename: phonekit-io-me-api-openapi.yml
  format: yaml
  label: Phonekit Me API
  slug: phonekit-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-me-api-openapi.yml
- filename: phonekit-io-members-api-openapi.yml
  format: yaml
  label: Phonekit Members API
  slug: phonekit-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-members-api-openapi.yml
- filename: phonekit-io-messages-api-openapi.yml
  format: yaml
  label: Phonekit Messages API
  slug: phonekit-io-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-messages-api-openapi.yml
- filename: phonekit-io-number-types-api-openapi.yml
  format: yaml
  label: Phonekit Number Types API
  slug: phonekit-io-number-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-number-types-api-openapi.yml
- filename: phonekit-io-numbers-api-openapi.yml
  format: yaml
  label: Phonekit Numbers API
  slug: phonekit-io-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-numbers-api-openapi.yml
- filename: phonekit-io-operations-api-openapi.yml
  format: yaml
  label: Phonekit Operations API
  slug: phonekit-io-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-operations-api-openapi.yml
- filename: phonekit-io-product-numbers-api-openapi.yml
  format: yaml
  label: Phonekit Product Numbers API
  slug: phonekit-io-product-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-product-numbers-api-openapi.yml
- filename: phonekit-io-sent-messages-api-openapi.yml
  format: yaml
  label: Phonekit Sent Messages API
  slug: phonekit-io-sent-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-sent-messages-api-openapi.yml
- filename: phonekit-io-webhooks-api-openapi.yml
  format: yaml
  label: Phonekit Webhooks API
  slug: phonekit-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonekit-io/openapi/phonekit-io-webhooks-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Phonekit Authentication
name_suffix: Authentication
oauth_flows: []
overview: Phonekit secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Phonekit
provider_slug: phonekit-io
scheme_count: 2
schemes:
- bearerFormat: Phonekit API key
  description: Selected workspace and line grants with explicit action permissions. Existing credentials remain messages:read only. Hosted MCP uses separate OAuth resource-bound tokens.
  key_management: Credentials are created in Settings → Automation in the web app; no credential administration API is required (docs/api).
  name: PhonekitKey
  scheme: bearer
  sources:
  - openapi/phonekit-io-openapi.yml
  - https://www.phonekit.io/docs/api
  type: http
- applies_to: https://www.phonekit.io/api/mcp
  description: Hosted MCP connections use OAuth authorization-code flow with S256 PKCE, authorization/resource discovery and resource-bound tokens; sign-in is by Phonekit passkey.
  dynamic_client_registration: https://www.phonekit.io/api/auth/oauth2/register
  flows:
    authorizationCode:
      authorizationUrl: https://www.phonekit.io/api/auth/oauth2/authorize
      refreshUrl: https://www.phonekit.io/api/auth/oauth2/token
      tokenUrl: https://www.phonekit.io/api/auth/oauth2/token
  name: PhonekitMCPOAuth
  pkce: S256
  protected_resource_metadata: https://www.phonekit.io/.well-known/oauth-protected-resource
  sources:
  - https://www.phonekit.io/docs/mcp
  - https://www.phonekit.io/.well-known/oauth-authorization-server
  type: oauth2
slug: phonekit-io-authentication
source_filename: phonekit-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- openapi/phonekit-io-openapi.yml\n- https://www.phonekit.io/docs/api\n- https://www.phonekit.io/docs/mcp\n- https://www.phonekit.io/.well-known/oauth-authorization-server\ndocs: https://www.phonekit.io/docs/api\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: PhonekitKey\n  type: http\n  scheme: bearer\n  bearerFormat: Phonekit API key\n  description: Selected workspace and line grants with explicit action permissions. Existing\n    credentials remain messages:read only. Hosted MCP uses separate OAuth resource-bound tokens.\n  key_management: Credentials are created in Settings → Automation in the web app; no credential administration API is required (docs/api).\n  sources:\n  - openapi/phonekit-io-openapi.yml\n  - https://www.phonekit.io/docs/api\n- name: PhonekitMCPOAuth\n  type: oauth2\n  applies_to: https://www.phonekit.io/api/mcp\n  description: Hosted MCP connections use OAuth authorization-code flow with\
  \ S256 PKCE, authorization/resource discovery and resource-bound tokens; sign-in is by Phonekit passkey.\n  flows:\n    authorizationCode:\n      authorizationUrl: https://www.phonekit.io/api/auth/oauth2/authorize\n      tokenUrl: https://www.phonekit.io/api/auth/oauth2/token\n      refreshUrl: https://www.phonekit.io/api/auth/oauth2/token\n  pkce: S256\n  dynamic_client_registration: https://www.phonekit.io/api/auth/oauth2/register\n  protected_resource_metadata: https://www.phonekit.io/.well-known/oauth-protected-resource\n  sources:\n  - https://www.phonekit.io/docs/mcp\n  - https://www.phonekit.io/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/phonekit-io/authentication/phonekit-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- SMS
- Phone Numbers
- Testing
- Two-Factor Authentication
- Verification Codes
- MCP
- Agents
- Webhook
---
