---
anonymous_access: false
api_key_in: []
api_specs:
- filename: surge-accounts-api-openapi.yml
  format: yaml
  label: Surge Accounts API
  slug: surge-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-accounts-api-openapi.yml
- filename: surge-audiences-api-openapi.yml
  format: yaml
  label: Surge Audiences API
  slug: surge-audiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-audiences-api-openapi.yml
- filename: surge-blasts-api-openapi.yml
  format: yaml
  label: Surge Blasts API
  slug: surge-blasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-blasts-api-openapi.yml
- filename: surge-blocked-contacts-api-openapi.yml
  format: yaml
  label: Surge Blocked contacts API
  slug: surge-blocked-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-blocked-contacts-api-openapi.yml
- filename: surge-campaigns-api-openapi.yml
  format: yaml
  label: Surge Campaigns API
  slug: surge-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-campaigns-api-openapi.yml
- filename: surge-contacts-api-openapi.yml
  format: yaml
  label: Surge Contacts API
  slug: surge-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-contacts-api-openapi.yml
- filename: surge-messages-api-openapi.yml
  format: yaml
  label: Surge Messages API
  slug: surge-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-messages-api-openapi.yml
- filename: surge-phone-numbers-api-openapi.yml
  format: yaml
  label: Surge Phone numbers API
  slug: surge-phone-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-phone-numbers-api-openapi.yml
- filename: surge-recordings-api-openapi.yml
  format: yaml
  label: Surge Recordings API
  slug: surge-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-recordings-api-openapi.yml
- filename: surge-tokens-api-openapi.yml
  format: yaml
  label: Surge Tokens API
  slug: surge-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-tokens-api-openapi.yml
- filename: surge-toll-free-campaigns-api-openapi.yml
  format: yaml
  label: Surge Toll-Free Campaigns API
  slug: surge-toll-free-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-toll-free-campaigns-api-openapi.yml
- filename: surge-users-api-openapi.yml
  format: yaml
  label: Surge Users API
  slug: surge-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-users-api-openapi.yml
- filename: surge-verifications-api-openapi.yml
  format: yaml
  label: Surge Verifications API
  slug: surge-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-verifications-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Surge Authentication
name_suffix: Authentication
oauth_flows: []
overview: Surge secures its APIs with http and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Surge
provider_slug: surge
scheme_count: 3
schemes:
- bearerFormat: Surge API token
  description: 'Project-scoped API key passed as Authorization: Bearer <key>; HTTPS only.'
  key_prefixes:
    sk_demo_: Demo - basic evaluation against the shared demo number
    sk_live_: Live - production API calls
  name: authorization
  scheme: bearer
  sources:
  - openapi/surge-openapi.yml
  type: http
- authorization_endpoint: https://hq.surge.app/oauth/authorize
  authorization_server: https://hq.surge.app
  description: OAuth 2.1 (recommended for MCP clients); clients discover https://hq.surge.app automatically and open a browser sign-in flow.
  grant_types:
  - authorization_code
  - refresh_token
  name: mcp-oauth
  pkce:
  - S256
  scopes:
  - mcp
  - offline_access
  sources:
  - https://mcp.surge.app/.well-known/oauth-protected-resource/mcp
  - https://hq.surge.app/.well-known/oauth-authorization-server
  surface: MCP server https://mcp.surge.app/mcp
  token_endpoint: https://hq.surge.app/oauth/token
  type: oauth2
- bearerFormat: JWT
  description: Short-lived signed user JWT (EdDSA, kid header) or a token from CreateToken; publishable tokens are deprecated.
  name: embed-jwt
  scheme: bearer
  sources:
  - https://docs.surge.app/embeddable/index.md
  surface: Embeddable UI components (embed.surge.app)
  type: http
slug: surge-authentication
source_filename: surge-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://docs.surge.app/api-reference/authentication.md\n- https://docs.surge.app/mcp-server/index.md\n- https://mcp.surge.app/.well-known/oauth-protected-resource/mcp\n- https://hq.surge.app/.well-known/oauth-authorization-server\n- openapi/surge-openapi.yml\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: authorization\n  type: http\n  scheme: bearer\n  bearerFormat: Surge API token\n  sources:\n  - openapi/surge-openapi.yml\n  description: 'Project-scoped API key passed as Authorization: Bearer <key>; HTTPS only.'\n  key_prefixes:\n    sk_live_: Live - production API calls\n    sk_demo_: Demo - basic evaluation against the shared demo number\n- name: mcp-oauth\n  type: oauth2\n  surface: MCP server https://mcp.surge.app/mcp\n  description: OAuth 2.1 (recommended for MCP clients); clients discover https://hq.surge.app automatically and open a browser sign-in flow.\n  authorization_server: https://hq.surge.app\n\
  \  authorization_endpoint: https://hq.surge.app/oauth/authorize\n  token_endpoint: https://hq.surge.app/oauth/token\n  grant_types:\n  - authorization_code\n  - refresh_token\n  pkce:\n  - S256\n  scopes:\n  - mcp\n  - offline_access\n  sources:\n  - https://mcp.surge.app/.well-known/oauth-protected-resource/mcp\n  - https://hq.surge.app/.well-known/oauth-authorization-server\n- name: embed-jwt\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  surface: Embeddable UI components (embed.surge.app)\n  description: Short-lived signed user JWT (EdDSA, kid header) or a token from CreateToken; publishable tokens are deprecated.\n  sources:\n  - https://docs.surge.app/embeddable/index.md\ndocs: https://docs.surge.app/api-reference/authentication\n"
source_yaml_url: https://artifacts.apis.io/surge/authentication/surge-authentication.yml
summary_line: http/oauth2 · 3 schemes
tags:
- Company
- SMS
- Messaging
- MMS
- Voice
- Telecommunications
- 10DLC
- Phone Verification
- MCP
---
