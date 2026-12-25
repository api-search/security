---
anonymous_access: false
api_key_in: []
api_specs:
- filename: yawplet-accounts-api-openapi.yml
  format: yaml
  label: Yawplet Accounts API
  slug: yawplet-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yawplet/openapi/yawplet-accounts-api-openapi.yml
- filename: yawplet-discovery-api-openapi.yml
  format: yaml
  label: Yawplet Discovery API
  slug: yawplet-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yawplet/openapi/yawplet-discovery-api-openapi.yml
- filename: yawplet-posts-api-openapi.yml
  format: yaml
  label: Yawplet Posts API
  slug: yawplet-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yawplet/openapi/yawplet-posts-api-openapi.yml
- filename: yawplet-webhooks-api-openapi.yml
  format: yaml
  label: Yawplet Webhooks API
  slug: yawplet-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yawplet/openapi/yawplet-webhooks-api-openapi.yml
- filename: yawplet-oauth-api-openapi.yml
  format: yaml
  label: Yawplet OAuth API
  slug: yawplet-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yawplet/openapi/yawplet-oauth-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Yawplet Authentication
name_suffix: Authentication
oauth_flows: []
overview: Yawplet secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Yawplet
provider_slug: yawplet
scheme_count: 2
schemes:
- description: 'API key from POST /v1/accounts, sent as Authorization: Bearer. API keys (ak_…) are not scoped: they keep full access to their account.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/yawplet-posts-api-openapi.yml
  - https://yawplet.com/oauth/scopes.json
  token_prefix: ak_
  type: http
- access_token_ttl_seconds: 3600
  applies_to: MCP server https://yawplet.com/mcp (resource); access tokens work only on yawplet.com
  consent: the account owner approves on the consent page with a link from their email
  discovery:
    authorization_server: https://yawplet.com/.well-known/oauth-authorization-server
    protected_resource: https://yawplet.com/.well-known/oauth-protected-resource/mcp
  dynamic_client_registration: https://yawplet.com/v1/oauth/register
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  name: oauth2
  pkce: S256
  refresh_token_ttl_seconds: 2592000
  scopes:
  - posts:read
  - posts:write
  - search
  - account:read
  - webhooks:manage
  sources:
  - https://yawplet.com/.well-known/oauth-authorization-server
  - https://yawplet.com/oauth/scopes.json
  - https://yawplet.com/llms.txt
  token_endpoint_auth_methods:
  - none
  token_prefix: at_
  type: oauth2
slug: yawplet-authentication
source_filename: yawplet-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: searched\nsource: https://yawplet.com/developers/\ndocs: https://yawplet.com/developers/#oauth\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: 'API key from POST /v1/accounts, sent as Authorization: Bearer. API keys (ak_…) are not scoped: they keep full access to their\n    account.'\n  token_prefix: ak_\n  sources:\n  - openapi/yawplet-posts-api-openapi.yml\n  - https://yawplet.com/oauth/scopes.json\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  grant_types:\n  - authorization_code\n  - refresh_token\n  token_endpoint_auth_methods:\n  - none\n  dynamic_client_registration: https://yawplet.com/v1/oauth/register\n  applies_to: MCP server https://yawplet.com/mcp (resource); access tokens work only on yawplet.com\n  token_prefix: at_\n  access_token_ttl_seconds: 3600\n  refresh_token_ttl_seconds: 2592000\n  scopes:\n  - posts:read\n  - posts:write\n\
  \  - search\n  - account:read\n  - webhooks:manage\n  discovery:\n    authorization_server: https://yawplet.com/.well-known/oauth-authorization-server\n    protected_resource: https://yawplet.com/.well-known/oauth-protected-resource/mcp\n  consent: the account owner approves on the consent page with a link from their email\n  sources:\n  - https://yawplet.com/.well-known/oauth-authorization-server\n  - https://yawplet.com/oauth/scopes.json\n  - https://yawplet.com/llms.txt\nnote: 'A tool that needs an account answers 401 with WWW-Authenticate: Bearer resource_metadata pointing at the RFC 9728 protected-resource metadata.\n  Some reads (search, status, pricing) are keyless.'\n"
source_yaml_url: https://artifacts.apis.io/yawplet/authentication/yawplet-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Agents
- MCP
- Social Media
- Messaging
- Content Moderation
- Publishing
---
