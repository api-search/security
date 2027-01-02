---
anonymous_access: false
api_key_in: []
api_specs:
- filename: convika-com-openapi-generated.yml
  format: yaml
  label: Convika API
  slug: convika-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convika-com/openapi/_ae-authored/convika-com-openapi-generated.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Convika Authentication
name_suffix: Authentication
oauth_flows: []
overview: Convika secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Convika
provider_slug: convika-com
scheme_count: 2
schemes:
- applies_to: https://api.convika.com/v1/api
  env_var: CONVIKA_API_KEY
  evidence: https://convika.com/docs/api/
  header: 'Authorization: Bearer cvk_...'
  key_prefix: cvk_
  name: convika-api-key
  obtain: https://app.convika.com/settings#api-keys
  revocation: Revoke a key in Settings and it stops working at once. The pages it published stay live.
  scheme: bearer
  scope: A key works in the workspace it was made in and acts as the member who made it. A key opens the publishing API only.
  type: http
- applies_to: https://mcp.convika.com/mcp
  bearer_methods:
  - header
  dynamic_client_registration: https://mcp.convika.com/register
  evidence: https://mcp.convika.com/.well-known/oauth-authorization-server
  flows:
    authorizationCode:
      authorizationUrl: https://mcp.convika.com/authorize
      scopes:
        mcp:connect: Connect an MCP client to Convika
        offline_access: Refresh tokens
      tokenUrl: https://mcp.convika.com/token
  jwks_uri: https://mcp.convika.com/jwks
  name: convika-oauth
  pkce: S256
  revocation_endpoint: https://mcp.convika.com/revoke
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
slug: convika-com-authentication
source_filename: convika-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://convika.com/docs/api/\n- https://convika.com/docs/\ndocs: https://convika.com/docs/api/\nsummary: The REST API (https://api.convika.com/v1/api) takes a workspace API key as a bearer token. The MCP server\n  (https://mcp.convika.com/mcp) uses OAuth 2.1 sign-in and needs no API key.\nschemes:\n- name: convika-api-key\n  type: http\n  scheme: bearer\n  applies_to: https://api.convika.com/v1/api\n  key_prefix: cvk_\n  header: 'Authorization: Bearer cvk_...'\n  env_var: CONVIKA_API_KEY\n  obtain: https://app.convika.com/settings#api-keys\n  scope: A key works in the workspace it was made in and acts as the member who made it. A key opens the publishing\n    API only.\n  revocation: Revoke a key in Settings and it stops working at once. The pages it published stay live.\n  evidence: https://convika.com/docs/api/\n- name: convika-oauth\n  type: oauth2\n  applies_to: https://mcp.convika.com/mcp\n  flows:\n    authorizationCode:\n\
  \      authorizationUrl: https://mcp.convika.com/authorize\n      tokenUrl: https://mcp.convika.com/token\n      scopes:\n        mcp:connect: Connect an MCP client to Convika\n        offline_access: Refresh tokens\n  pkce: S256\n  dynamic_client_registration: https://mcp.convika.com/register\n  revocation_endpoint: https://mcp.convika.com/revoke\n  jwks_uri: https://mcp.convika.com/jwks\n  token_endpoint_auth_methods:\n  - client_secret_basic\n  - client_secret_post\n  - none\n  bearer_methods:\n  - header\n  evidence: https://mcp.convika.com/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/convika-com/authentication/convika-com-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Web Hosting
- HTML Publishing
- Landing Pages
- MCP
- Artificial Intelligence
- Forms
- Analytics
---
