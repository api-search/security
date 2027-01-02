---
anonymous_access: false
api_key_in: []
api_specs:
- filename: opentweet-io-accounts-api-openapi.yml
  format: yaml
  label: OpenTweet Accounts API
  slug: opentweet-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentweet-io/openapi/opentweet-io-accounts-api-openapi.yml
- filename: opentweet-io-analytics-api-openapi.yml
  format: yaml
  label: OpenTweet Analytics API
  slug: opentweet-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentweet-io/openapi/opentweet-io-analytics-api-openapi.yml
- filename: opentweet-io-articles-api-openapi.yml
  format: yaml
  label: OpenTweet Articles API
  slug: opentweet-io-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentweet-io/openapi/opentweet-io-articles-api-openapi.yml
- filename: opentweet-io-cross-posting-api-openapi.yml
  format: yaml
  label: OpenTweet Cross Posting API
  slug: opentweet-io-cross-posting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentweet-io/openapi/opentweet-io-cross-posting-api-openapi.yml
- filename: opentweet-io-media-api-openapi.yml
  format: yaml
  label: OpenTweet Media API
  slug: opentweet-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentweet-io/openapi/opentweet-io-media-api-openapi.yml
- filename: opentweet-io-posts-api-openapi.yml
  format: yaml
  label: OpenTweet Posts API
  slug: opentweet-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentweet-io/openapi/opentweet-io-posts-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: OpenTweet Authentication
name_suffix: Authentication
oauth_flows: []
overview: OpenTweet secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: OpenTweet
provider_slug: opentweet-io
scheme_count: 2
schemes:
- alternatives:
  - 'X-API-Key header: "If a Bearer header is awkward in your setup, you can send the same key in the generic X-API-Key header instead"'
  bearerFormat: ot_ API key
  description: Your OpenTweet API key (prefix ot_). Create one at https://opentweet.io/developer.
  key_prefix: ot_
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/opentweet-io-openapi.yml
  surfaces:
  - REST https://opentweet.io/api/v1
  - MCP https://mcp.opentweet.io/mcp
  - CLI
  type: http
- applies_to: MCP server only
  dynamic_client_registration: https://opentweet.io/api/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://opentweet.io/oauth/authorize
      scopes:
        mcp: Access the OpenTweet MCP server
      tokenUrl: https://opentweet.io/api/oauth/token
  name: mcpOAuth
  pkce: S256
  sources:
  - https://mcp.opentweet.io/.well-known/oauth-authorization-server
  type: oauth2
slug: opentweet-io-authentication
source_filename: opentweet-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://opentweet.io/docs/authentication\n- openapi/opentweet-io-openapi.yml\n- https://mcp.opentweet.io/.well-known/oauth-authorization-server\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: ot_ API key\n  description: Your OpenTweet API key (prefix ot_). Create one at https://opentweet.io/developer.\n  sources:\n  - openapi/opentweet-io-openapi.yml\n  alternatives:\n  - 'X-API-Key header: \"If a Bearer header is awkward in your setup, you can send the same key in the generic X-API-Key header instead\"'\n  key_prefix: ot_\n  surfaces:\n  - REST https://opentweet.io/api/v1\n  - MCP https://mcp.opentweet.io/mcp\n  - CLI\n- name: mcpOAuth\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://opentweet.io/oauth/authorize\n      tokenUrl: https://opentweet.io/api/oauth/token\n      scopes:\n        mcp: Access the OpenTweet\
  \ MCP server\n  pkce: S256\n  dynamic_client_registration: https://opentweet.io/api/oauth/register\n  applies_to: MCP server only\n  sources:\n  - https://mcp.opentweet.io/.well-known/oauth-authorization-server\ndocs: https://opentweet.io/docs/authentication\nrotation: To rotate, create a new key, deploy it to your app, then revoke the old one.\n"
source_yaml_url: https://artifacts.apis.io/opentweet-io/authentication/opentweet-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Social Media
- Twitter
- X
- Scheduling
- Bluesky
- LinkedIn
- MCP
- AI Agents
- Content Automation
- Analytics
---
