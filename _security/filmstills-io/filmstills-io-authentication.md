---
anonymous_access: false
api_key_in: []
api_specs:
- filename: filmstills-io-clips-api-openapi.yml
  format: yaml
  label: filmstills Clips API
  slug: filmstills-io-clips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filmstills-io/openapi/filmstills-io-clips-api-openapi.yml
- filename: filmstills-io-films-api-openapi.yml
  format: yaml
  label: filmstills Films API
  slug: filmstills-io-films-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filmstills-io/openapi/filmstills-io-films-api-openapi.yml
- filename: filmstills-io-saved-api-openapi.yml
  format: yaml
  label: filmstills Saved API
  slug: filmstills-io-saved-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filmstills-io/openapi/filmstills-io-saved-api-openapi.yml
- filename: filmstills-io-search-api-openapi.yml
  format: yaml
  label: filmstills Search API
  slug: filmstills-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filmstills-io/openapi/filmstills-io-search-api-openapi.yml
- filename: filmstills-io-shots-api-openapi.yml
  format: yaml
  label: filmstills Shots API
  slug: filmstills-io-shots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filmstills-io/openapi/filmstills-io-shots-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: filmstills Authentication
name_suffix: Authentication
oauth_flows: []
overview: filmstills secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: filmstills
provider_slug: filmstills-io
scheme_count: 2
schemes:
- bearerFormat: fs_…
  description: Your key from the account page, up to 5 keys.
  name: key
  scheme: bearer
  sources:
  - openapi/filmstills-io-openapi.yml
  type: http
- dynamic_client_registration: https://filmstills.io/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://filmstills.io/oauth/authorize
      scopes:
        mcp:use: Use the MCP server
      tokenUrl: https://filmstills.io/oauth/token
  name: mcp-oauth
  pkce: S256
  sources:
  - https://filmstills.io/.well-known/oauth-authorization-server
  surface: MCP (https://filmstills.io/mcp)
  type: oauth2
slug: filmstills-io-authentication
source_filename: filmstills-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- openapi/filmstills-io-openapi.yml\n- https://filmstills.io/api\n- https://filmstills.io/.well-known/oauth-authorization-server\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: key\n  type: http\n  scheme: bearer\n  bearerFormat: fs_…\n  description: Your key from the account page, up to 5 keys.\n  sources:\n  - openapi/filmstills-io-openapi.yml\n- name: mcp-oauth\n  type: oauth2\n  surface: MCP (https://filmstills.io/mcp)\n  flows:\n    authorizationCode:\n      authorizationUrl: https://filmstills.io/oauth/authorize\n      tokenUrl: https://filmstills.io/oauth/token\n      scopes:\n        mcp:use: Use the MCP server\n  pkce: S256\n  dynamic_client_registration: https://filmstills.io/oauth/register\n  sources:\n  - https://filmstills.io/.well-known/oauth-authorization-server\ndocs: https://filmstills.io/api\nkey_management: Keys are created and revoked in your account, up to 5 per account; connected apps count\
  \ against the same quota.\n"
source_yaml_url: https://artifacts.apis.io/filmstills-io/authentication/filmstills-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Film
- Image
- Search
- Media
- Video
- MCP
- Creative Tools
- Reference Images
---
