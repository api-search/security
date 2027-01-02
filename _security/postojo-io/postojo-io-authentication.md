---
anonymous_access: false
api_key_in: []
api_specs:
- filename: postojo-io-openapi-generated.yml
  format: yaml
  label: Postojo Developer API
  slug: postojo-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postojo-io/openapi/_ae-authored/postojo-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Postojo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Postojo declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Postojo
provider_slug: postojo-io
scheme_count: 3
schemes:
- applies_to: Postojo Developer API (https://postojo.io/v1)
  description: Every /v1 request needs an API key. Keys always start with ak_live_. If both headers are present, Authorization is used.
  format: 'Authorization: Bearer ak_live_...'
  header: Authorization
  in: header
  key_prefix: ak_live_
  name: bearerApiKey
  scheme: bearer
  type: http
- applies_to: Postojo Developer API (https://postojo.io/v1)
  header: X-API-Key
  in: header
  key_prefix: ak_live_
  name: apiKeyHeader
  type: apiKey
- applies_to: Postojo MCP Server (https://mcp.postojo.io/mcp)
  authorization_url: https://postojo.io/api/mcp/oauth/authorize
  client_id_metadata_document_supported: true
  flow: authorizationCode
  name: mcpOAuth
  pkce: S256
  revocation_url: https://postojo.io/api/mcp/oauth/revoke
  scopes:
  - postojo.read
  - postojo.generate
  source: https://postojo.io/.well-known/oauth-authorization-server
  token_endpoint_auth_methods:
  - none
  token_url: https://postojo.io/api/mcp/oauth/token
  type: oauth2
slug: postojo-io-authentication
source_filename: postojo-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Postojo authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://postojo.io/docs/api/api-authentication\ndocs: https://postojo.io/docs/api/api-authentication\nschemes:\n- name: bearerApiKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer ak_live_...'\n  key_prefix: ak_live_\n  applies_to: Postojo Developer API (https://postojo.io/v1)\n  description: Every /v1 request needs an API key. Keys always start with ak_live_. If both headers are present, Authorization\n    is used.\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  header: X-API-Key\n  key_prefix: ak_live_\n  applies_to: Postojo Developer API (https://postojo.io/v1)\n- name: mcpOAuth\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  authorization_url: https://postojo.io/api/mcp/oauth/authorize\n  token_url: https://postojo.io/api/mcp/oauth/token\n  revocation_url: https://postojo.io/api/mcp/oauth/revoke\n  scopes:\n  - postojo.read\n\
  \  - postojo.generate\n  token_endpoint_auth_methods:\n  - none\n  client_id_metadata_document_supported: true\n  applies_to: Postojo MCP Server (https://mcp.postojo.io/mcp)\n  source: https://postojo.io/.well-known/oauth-authorization-server\nkey_management:\n  create: Wallets & connections, API-purpose key; the full key is shown once\n  purpose_fixed: true\n  revocation: Revocation takes effect on the next request.\n  limit: up to five active connections and API keys combined (https://postojo.io/mcp)\ntest_vs_live: Only live keys are documented (ak_live_); no test-mode key or sandbox is published.\nerrors:\n- status: 401\n  meaning: Key missing, malformed, revoked or expired, or the account is not active and verified.\n- status: 403\n  meaning: 'The key cannot be used: an older website-credit key without a paid membership, or a model you have no rights to\n    use.'\n- status: 429\n  meaning: More than 60 requests in a minute on this key.\n- status: 503\n  meaning: Key checks are briefly\
  \ unavailable.\n"
source_yaml_url: https://artifacts.apis.io/postojo-io/authentication/postojo-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Artificial Intelligence
- Generative AI
- Video Generation
- Image Generation
- Audio
- 3D Models
- MCP
- Media
- Creators
---
