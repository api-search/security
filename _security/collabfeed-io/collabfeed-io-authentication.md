---
anonymous_access: false
api_key_in: []
api_specs:
- filename: collabfeed-io-openapi-generated.yml
  format: yaml
  label: CollabFeed API
  slug: collabfeed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/collabfeed-io/openapi/_ae-authored/collabfeed-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: CollabFeed Authentication
name_suffix: Authentication
oauth_flows: []
overview: CollabFeed declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: CollabFeed
provider_slug: collabfeed-io
scheme_count: 2
schemes:
- alternate_header: X-API-Key
  applies_to: CollabFeed API
  description: Send your API key as a bearer token. X-API-Key also works. Mint or rotate your key from Account Settings. The raw key is only shown once.
  key_prefix: cf_live_
  name: bearer
  scheme: bearer
  type: http
- applies_to: CollabFeed MCP
  dynamic_client_registration: https://collabfeed.io/mcp/register
  flows:
    authorizationCode:
      authorizationUrl: https://collabfeed.io/mcp/authorize
      scopes:
        mcp: access to the CollabFeed MCP server
      tokenUrl: https://collabfeed.io/mcp/token
  name: mcp-oauth
  pkce: S256
  token_lifetime: Access tokens expire within an hour and are not renewed after that.
  type: oauth2
slug: collabfeed-io-authentication
source_filename: collabfeed-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://collabfeed.io/docs/collabfeed-api-beta\n- https://collabfeed.io/docs/collabfeed-mcp\n- https://collabfeed.io/.well-known/oauth-authorization-server\ndocs: https://collabfeed.io/docs/collabfeed-api-beta\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  applies_to: CollabFeed API\n  key_prefix: cf_live_\n  alternate_header: X-API-Key\n  description: Send your API key as a bearer token. X-API-Key also works. Mint or rotate your key from Account Settings. The raw key is only shown once.\n- name: mcp-oauth\n  type: oauth2\n  applies_to: CollabFeed MCP\n  flows:\n    authorizationCode:\n      authorizationUrl: https://collabfeed.io/mcp/authorize\n      tokenUrl: https://collabfeed.io/mcp/token\n      scopes:\n        mcp: access to the CollabFeed MCP server\n  pkce: S256\n  dynamic_client_registration: https://collabfeed.io/mcp/register\n  token_lifetime: Access tokens expire within an hour and are not renewed\
  \ after that.\nsummary:\n  api: bearer API key (cf_live_ prefix)\n  mcp: OAuth 2.0 authorization code + PKCE with dynamic client registration\n"
source_yaml_url: https://artifacts.apis.io/collabfeed-io/authentication/collabfeed-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Creator Economy
- Influencer Marketing
- Brand Partnerships
- Social Media
- Marketing Data
- MCP
---
