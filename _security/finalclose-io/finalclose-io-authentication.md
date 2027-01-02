---
anonymous_access: false
api_key_in: []
api_specs:
- filename: finalclose-io-funds-api-openapi.yml
  format: yaml
  label: Final Close Funds API
  slug: finalclose-io-funds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finalclose-io/openapi/finalclose-io-funds-api-openapi.yml
- filename: finalclose-io-lps-api-openapi.yml
  format: yaml
  label: Final Close Lps API
  slug: finalclose-io-lps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finalclose-io/openapi/finalclose-io-lps-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Final Close Authentication
name_suffix: Authentication
oauth_flows: []
overview: Final Close secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Final Close
provider_slug: finalclose-io
scheme_count: 2
schemes:
- applies_to: REST API https://www.finalclose.io/api/v1
  description: A Final Close API key
  docs_text: 'Every request needs an API key: on Starter, Pro and Team, create one at https://www.finalclose.io/app/settings/mcp and send it as `Authorization: Bearer <key>`.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/finalclose-io-openapi.yml
  - https://www.finalclose.io/docs.md
  type: http
- applies_to: MCP server https://www.finalclose.io/api/mcp
  description: 'OAuth 2.1 with dynamic client registration: no API keys. The agent opens a sign-in page, the user signs in with a work email (magic link) and approves access once.'
  flows:
    authorizationCode:
      authorizationUrl: https://www.finalclose.io/api/auth/mcp/authorize
      pkce: S256
      tokenUrl: https://www.finalclose.io/api/auth/mcp/token
  name: mcpOAuth
  registration_endpoint: https://www.finalclose.io/api/auth/mcp/register
  scopes:
  - openid
  - profile
  - email
  - offline_access
  - lps:read
  - pipeline:write
  sources:
  - https://www.finalclose.io/docs.md
  - https://www.finalclose.io/.well-known/oauth-authorization-server
  - https://www.finalclose.io/.well-known/oauth-protected-resource
  type: oauth2
slug: finalclose-io-authentication
source_filename: finalclose-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://www.finalclose.io/openapi.json\n- https://www.finalclose.io/docs.md\ndocs: https://www.finalclose.io/docs#connect\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: A Final Close API key\n  applies_to: REST API https://www.finalclose.io/api/v1\n  docs_text: 'Every request needs an API key: on Starter, Pro and Team, create one at https://www.finalclose.io/app/settings/mcp and send it as `Authorization: Bearer <key>`.'\n  sources:\n  - openapi/finalclose-io-openapi.yml\n  - https://www.finalclose.io/docs.md\n- name: mcpOAuth\n  type: oauth2\n  applies_to: MCP server https://www.finalclose.io/api/mcp\n  description: 'OAuth 2.1 with dynamic client registration: no API keys. The agent opens a sign-in page, the user signs in with a work email (magic link) and approves access once.'\n  flows:\n    authorizationCode:\n      authorizationUrl: https://www.finalclose.io/api/auth/mcp/authorize\n\
  \      tokenUrl: https://www.finalclose.io/api/auth/mcp/token\n      pkce: S256\n  registration_endpoint: https://www.finalclose.io/api/auth/mcp/register\n  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n  - lps:read\n  - pipeline:write\n  sources:\n  - https://www.finalclose.io/docs.md\n  - https://www.finalclose.io/.well-known/oauth-authorization-server\n  - https://www.finalclose.io/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/finalclose-io/authentication/finalclose-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Venture Capital
- Limited Partners
- Fundraising
- Private Equity
- Investor Data
- MCP
---
