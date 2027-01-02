---
anonymous_access: false
api_key_in: []
api_specs:
- filename: litehost-io-authentication-api-openapi.yml
  format: yaml
  label: Litehost Authentication API
  slug: litehost-io-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litehost-io/openapi/litehost-io-authentication-api-openapi.yml
- filename: litehost-io-domains-api-openapi.yml
  format: yaml
  label: Litehost Domains API
  slug: litehost-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litehost-io/openapi/litehost-io-domains-api-openapi.yml
- filename: litehost-io-projects-api-openapi.yml
  format: yaml
  label: Litehost Projects API
  slug: litehost-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litehost-io/openapi/litehost-io-projects-api-openapi.yml
- filename: litehost-io-system-api-openapi.yml
  format: yaml
  label: Litehost System API
  slug: litehost-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litehost-io/openapi/litehost-io-system-api-openapi.yml
- filename: litehost-io-user-api-openapi.yml
  format: yaml
  label: Litehost User API
  slug: litehost-io-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litehost-io/openapi/litehost-io-user-api-openapi.yml
- filename: litehost-io-workspaces-api-openapi.yml
  format: yaml
  label: Litehost Workspaces API
  slug: litehost-io-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litehost-io/openapi/litehost-io-workspaces-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Litehost Authentication
name_suffix: Authentication
oauth_flows: []
overview: Litehost secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Litehost
provider_slug: litehost-io
scheme_count: 2
schemes:
- bearerFormat: API Key
  description: 'A Litehost API key in the format `lh_live_xxx`.


    **Dashboard keys** — created in the Integrations section, never expire, revocable at any time.


    **Sign-in keys** — returned by `POST /v1/auth/otp/verify`. They renew automatically while in use and expire after 90 days without use. Check one with `GET /v1/auth/session`.'
  name: ApiKeyAuth
  scheme: bearer
  sources:
  - openapi/litehost-io-openapi.yml
  type: http
- applies_to: https://connect.litehost.io/mcp
  authorization_endpoint: https://litehost.io/oauth/authorize
  flows:
  - authorization_code
  - refresh_token
  name: MCP OAuth 2.1
  pkce: S256
  registration_endpoint: https://connect.litehost.io/oauth/register
  revocation_endpoint: https://connect.litehost.io/oauth/revoke
  scopes:
  - projects
  sources:
  - https://connect.litehost.io/.well-known/oauth-authorization-server
  - https://connect.litehost.io/.well-known/oauth-protected-resource
  token_endpoint: https://connect.litehost.io/oauth/token
  type: oauth2
slug: litehost-io-authentication
source_filename: litehost-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- openapi/litehost-io-openapi.yml\n- https://connect.litehost.io/llms.txt\n- https://litehost.io/llms.txt\n- https://connect.litehost.io/.well-known/oauth-authorization-server\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: ApiKeyAuth\n  type: http\n  scheme: bearer\n  bearerFormat: API Key\n  description: 'A Litehost API key in the format `lh_live_xxx`.\n\n\n    **Dashboard keys** — created in the Integrations section, never expire, revocable at any time.\n\n\n    **Sign-in keys** — returned by `POST /v1/auth/otp/verify`. They renew automatically while in use and expire after 90 days without use. Check one with `GET /v1/auth/session`.'\n  sources:\n  - openapi/litehost-io-openapi.yml\n- name: MCP OAuth 2.1\n  type: oauth2\n  applies_to: https://connect.litehost.io/mcp\n  flows:\n  - authorization_code\n  - refresh_token\n  pkce: S256\n  authorization_endpoint: https://litehost.io/oauth/authorize\n  token_endpoint:\
  \ https://connect.litehost.io/oauth/token\n  registration_endpoint: https://connect.litehost.io/oauth/register\n  revocation_endpoint: https://connect.litehost.io/oauth/revoke\n  scopes:\n  - projects\n  sources:\n  - https://connect.litehost.io/.well-known/oauth-authorization-server\n  - https://connect.litehost.io/.well-known/oauth-protected-resource\ndocs: https://api-docs.litehost.io/verify-otp-and-get-api-key-32397160e0\nkey_acquisition:\n- method: dashboard\n  note: Generate a key in the Integrations section of the Litehost dashboard at https://litehost.io/dashboard. These keys do not expire and suit CI/CD pipelines and server-to-server integrations.\n- method: otp\n  note: POST /v1/auth/otp/request emails a 6-digit code; POST /v1/auth/otp/verify returns the key. Sign-in keys renew automatically while in use and expire after 90 days without use.\nkey_prefix: lh_live_\ntransport: Authorization header only — never in a query string, a repository or client-side code.\n"
source_yaml_url: https://artifacts.apis.io/litehost-io/authentication/litehost-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Hosting
- Static Sites
- File Sharing
- Link Sharing
- QR Codes
- MCP
- AI Agents
- Deployment
---
