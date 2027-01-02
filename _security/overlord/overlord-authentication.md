---
anonymous_access: false
api_key_in: []
api_specs:
- filename: overlord-actions-api-openapi.yml
  format: yaml
  label: Forfeit Actions API
  slug: overlord-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overlord/openapi/overlord-actions-api-openapi.yml
- filename: overlord-ai-api-openapi.yml
  format: yaml
  label: Forfeit AI API
  slug: overlord-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overlord/openapi/overlord-ai-api-openapi.yml
- filename: overlord-capabilities-api-openapi.yml
  format: yaml
  label: Forfeit Capabilities API
  slug: overlord-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overlord/openapi/overlord-capabilities-api-openapi.yml
- filename: overlord-health-api-openapi.yml
  format: yaml
  label: Forfeit Health API
  slug: overlord-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overlord/openapi/overlord-health-api-openapi.yml
- filename: overlord-well-known-api-openapi.yml
  format: yaml
  label: Forfeit .well Known API
  slug: overlord-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overlord/openapi/overlord-well-known-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Forfeit Authentication
name_suffix: Authentication
oauth_flows: []
overview: Forfeit secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Forfeit
provider_slug: overlord
scheme_count: 2
schemes:
- bearerFormat: Personal access token or OAuth JWT
  header: 'Authorization: Bearer forfeit_pat_YOUR_TOKEN'
  name: bearerAuth
  note: Personal access tokens are created in Settings > MCP & API, shown once, carry a fixed permission set and expire after 1, 3, 7, 30, 60, 90, or 365 days; they never get offline_access and cannot refresh. Tokens must not be sent in a query parameter.
  scheme: bearer
  sources:
  - openapi/overlord-openapi.yml
  - https://www.forfeit.app/docs/developer-api
  type: http
- dynamic_client_registration: https://mcp.forfeit.app/register
  flows:
    authorizationCode:
      authorizationUrl: https://mcp.forfeit.app/authorize
      pkce: S256
      tokenUrl: https://mcp.forfeit.app/token
    deviceCode:
      deviceAuthorizationUrl: https://mcp.forfeit.app/device_authorization
      tokenUrl: https://mcp.forfeit.app/token
  issuer: https://mcp.forfeit.app
  metadata: https://mcp.forfeit.app/.well-known/oauth-authorization-server
  name: oauth2
  note: OAuth access tokens are bound to either MCP or the Developer API; refresh tokens rotate on every use and expire after a fixed 90-day family lifetime.
  revocation: https://mcp.forfeit.app/revoke
  sources:
  - https://mcp.forfeit.app/.well-known/oauth-authorization-server
  - https://api.forfeit.app/.well-known/oauth-protected-resource
  - https://www.forfeit.app/docs/api-security
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: overlord-authentication
source_filename: overlord-authentication.yml
source_heading: Authentication Profile
source_url: https://www.forfeit.app/docs/developer-api
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://www.forfeit.app/docs/developer-api\ndocs: https://www.forfeit.app/docs/developer-api\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: Personal access token or OAuth JWT\n  header: 'Authorization: Bearer forfeit_pat_YOUR_TOKEN'\n  sources:\n  - openapi/overlord-openapi.yml\n  - https://www.forfeit.app/docs/developer-api\n  note: Personal access tokens are created in Settings > MCP & API, shown once, carry a fixed permission set and expire after 1, 3, 7, 30, 60, 90, or 365 days; they never get offline_access and cannot refresh. Tokens must not be sent in a query parameter.\n- name: oauth2\n  type: oauth2\n  issuer: https://mcp.forfeit.app\n  metadata: https://mcp.forfeit.app/.well-known/oauth-authorization-server\n  flows:\n    authorizationCode:\n      authorizationUrl: https://mcp.forfeit.app/authorize\n      tokenUrl: https://mcp.forfeit.app/token\n\
  \      pkce: S256\n    deviceCode:\n      deviceAuthorizationUrl: https://mcp.forfeit.app/device_authorization\n      tokenUrl: https://mcp.forfeit.app/token\n  dynamic_client_registration: https://mcp.forfeit.app/register\n  revocation: https://mcp.forfeit.app/revoke\n  token_endpoint_auth_methods:\n  - none\n  sources:\n  - https://mcp.forfeit.app/.well-known/oauth-authorization-server\n  - https://api.forfeit.app/.well-known/oauth-protected-resource\n  - https://www.forfeit.app/docs/api-security\n  note: OAuth access tokens are bound to either MCP or the Developer API; refresh tokens rotate on every use and expire after a fixed 90-day family lifetime.\nsources:\n- https://www.forfeit.app/docs/developer-api\n- https://www.forfeit.app/docs/api-security\n- https://www.forfeit.app/docs/mcp\n"
source_yaml_url: https://artifacts.apis.io/overlord/authentication/overlord-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Habits
- Productivity
- Accountability
- Artificial Intelligence
- MCP
- Consumer
- Y Combinator
---
