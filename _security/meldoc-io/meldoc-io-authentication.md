---
anonymous_access: false
api_key_in: []
api_specs:
- filename: meldoc-io-openapi-generated.yml
  format: yaml
  label: Meldoc REST API
  slug: meldoc-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meldoc-io/openapi/_ae-authored/meldoc-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Meldoc Authentication
name_suffix: Authentication
oauth_flows: []
overview: Meldoc declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Meldoc
provider_slug: meldoc-io
scheme_count: 4
schemes:
- companion_header: X-Project-Alias
  evidence: https://meldoc.io/docs/api
  header: X-Cli-Secret
  in: header
  name: X-Cli-Secret
  note: Every request requires X-Cli-Secret (integration token) and X-Project-Alias. A token cannot do more than its creator can.
  surface: REST API
  token_prefix: mdc_
  type: apiKey
- env_vars:
  - MELDOC_ACCESS_TOKEN
  - MELDOC_MCP_TOKEN
  evidence: https://meldoc.io/docs/authentication
  header: 'Authorization: Bearer mdc_...'
  name: Bearer integration token
  scheme: bearer
  surface: MCP server
  type: http
- evidence: https://meldoc.io/docs/authentication
  flows:
    authorizationCode:
      authorizationUrl: https://api.meldoc.io/mcp/oauth/authorize
      pkce: S256
      tokenUrl: https://api.meldoc.io/mcp/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  metadata: https://api.meldoc.io/.well-known/oauth-authorization-server
  name: OAuth 2.1
  protected_resource_metadata: https://api.meldoc.io/.well-known/oauth-protected-resource/mcp
  registration_endpoint: https://api.meldoc.io/mcp/oauth/register
  surface: MCP server
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  type: oauth2
- evidence: https://meldoc.io/docs/authentication
  name: Device flow
  note: 'For headless environments; the assistant calls auth_login_instructions for step-by-step device code instructions. CLI: meldoc auth login.'
  surface: MCP server / CLI
  type: device_code
slug: meldoc-io-authentication
source_filename: meldoc-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://meldoc.io/docs/api\n- https://meldoc.io/docs/integration-tokens\n- https://meldoc.io/docs/authentication\n- https://api.meldoc.io/.well-known/oauth-authorization-server\ndocs: https://meldoc.io/docs/authentication\nsummary: REST API calls carry an integration token (prefix mdc_) in the X-Cli-Secret header plus X-Project-Alias naming the project. The MCP server accepts OAuth 2.1 (authorization code + PKCE S256, dynamic client registration) or the same integration token as a Bearer header; a token can also act as an OAuth client (Client ID + mdc_ secret) for scoped Claude connectors. A device flow exists for headless environments.\nschemes:\n- name: X-Cli-Secret\n  type: apiKey\n  in: header\n  header: X-Cli-Secret\n  surface: REST API\n  token_prefix: mdc_\n  companion_header: X-Project-Alias\n  note: Every request requires X-Cli-Secret (integration token) and X-Project-Alias. A token cannot do more than its creator\
  \ can.\n  evidence: https://meldoc.io/docs/api\n- name: Bearer integration token\n  type: http\n  scheme: bearer\n  surface: MCP server\n  header: 'Authorization: Bearer mdc_...'\n  env_vars:\n  - MELDOC_ACCESS_TOKEN\n  - MELDOC_MCP_TOKEN\n  evidence: https://meldoc.io/docs/authentication\n- name: OAuth 2.1\n  type: oauth2\n  surface: MCP server\n  flows:\n    authorizationCode:\n      authorizationUrl: https://api.meldoc.io/mcp/oauth/authorize\n      tokenUrl: https://api.meldoc.io/mcp/oauth/token\n      pkce: S256\n  registration_endpoint: https://api.meldoc.io/mcp/oauth/register\n  grant_types:\n  - authorization_code\n  - refresh_token\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_post\n  - client_secret_basic\n  metadata: https://api.meldoc.io/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://api.meldoc.io/.well-known/oauth-protected-resource/mcp\n  evidence: https://meldoc.io/docs/authentication\n- name: Device flow\n  type: device_code\n\
  \  surface: MCP server / CLI\n  note: 'For headless environments; the assistant calls auth_login_instructions for step-by-step device code instructions. CLI: meldoc auth login.'\n  evidence: https://meldoc.io/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/meldoc-io/authentication/meldoc-io-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Documentation
- Docs as Code
- Knowledge Management
- MCP
- Version Control
- Developer Tools
- Technical Writing
---
