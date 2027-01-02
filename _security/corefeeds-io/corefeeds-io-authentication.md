---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: CoreFeeds Authentication
name_suffix: Authentication
oauth_flows: []
overview: CoreFeeds declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: CoreFeeds
provider_slug: corefeeds-io
scheme_count: 2
schemes:
- applies_to: MCP server (https://mcp.corefeeds.io/mcp)
  authorization_endpoint: https://api.corefeeds.io/authorize
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://api.corefeeds.io/
  jwks_uri: https://api.corefeeds.io/oauth/jwks
  note: 'Used by ChatGPT and Claude connectors: "by signing in (no token to copy)". Introduced in CoreFeeds 1.17.'
  pkce: S256
  registration_endpoint: https://api.corefeeds.io/register
  scopes:
  - read
  - write
  - openid
  type: oauth2
- applies_to: MCP server and REST API
  expiry: 90 days by default
  header: 'Authorization: Bearer <your token>'
  name: Personal API token
  note: Created in My profile > API tokens, shown only once; changing your password or 2FA ends all tokens. "A token also reads the REST API, described in OpenAPI at the address linked in My profile > API tokens."
  prefix: cf_pat_
  scheme: bearer
  type: http
slug: corefeeds-io-authentication
source_filename: corefeeds-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: CoreFeeds authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource:\n- https://docs.corefeeds.io/ai/\n- https://api.corefeeds.io/.well-known/oauth-authorization-server\n- https://api.corefeeds.io/.well-known/oauth-protected-resource/mcp\ndocs: https://docs.corefeeds.io/ai/\nschemes:\n- type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  issuer: https://api.corefeeds.io/\n  authorization_endpoint: https://api.corefeeds.io/authorize\n  registration_endpoint: https://api.corefeeds.io/register\n  jwks_uri: https://api.corefeeds.io/oauth/jwks\n  grant_types:\n  - authorization_code\n  - refresh_token\n  scopes:\n  - read\n  - write\n  - openid\n  applies_to: MCP server (https://mcp.corefeeds.io/mcp)\n  note: 'Used by ChatGPT and Claude connectors: \"by signing in (no token to copy)\". Introduced in CoreFeeds 1.17.'\n- type: http\n  scheme: bearer\n  name: Personal API token\n  prefix: cf_pat_\n  header: 'Authorization: Bearer <your token>'\n  expiry: 90 days\
  \ by default\n  applies_to: MCP server and REST API\n  note: Created in My profile > API tokens, shown only once; changing your password or 2FA ends all tokens. \"A token also reads the REST API, described in OpenAPI at the address linked in My profile > API\n    tokens.\"\n"
source_yaml_url: https://artifacts.apis.io/corefeeds-io/authentication/corefeeds-io-authentication.yml
summary_line: 2 schemes
tags:
- Product Feeds
- E-Commerce
- Google Shopping
- Marketplace
- MCP
- Catalog Management
- AI Agents
- Marketing
---
