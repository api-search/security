---
anonymous_access: false
api_key_in: []
api_specs:
- filename: leemu-io-openapi-generated.yml
  format: yaml
  label: Leemu OKRs API
  slug: leemu-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leemu-io/openapi/_ae-authored/leemu-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Leemu Authentication
name_suffix: Authentication
oauth_flows: []
overview: Leemu declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Leemu
provider_slug: leemu-io
scheme_count: 2
schemes:
- applies_to: Public API v1 (https://api.leemu.io)
  description: Token-based auth using Bearer tokens. Generate an API token from Settings → API → Generate Token. Include it in the Authorization header.
  evidence: https://leemu.io/docs/integrations
  name: bearerToken
  scheme: bearer
  token_endpoint_documented: POST /api/v1/token
  type: http
- applies_to: MCP server https://app.leemu.io/api/mcp
  dynamic_client_registration: https://app.leemu.io/api/mcp/oauth/register
  evidence:
  - https://app.leemu.io/.well-known/oauth-authorization-server
  - https://app.leemu.io/.well-known/oauth-protected-resource
  - https://leemu.io/docs/mcp
  flows:
    authorizationCode:
      authorizationUrl: https://app.leemu.io/mcp/authorize
      refreshUrl: https://app.leemu.io/api/mcp/oauth/token
      tokenUrl: https://app.leemu.io/api/mcp/oauth/token
  name: mcpOAuth
  pkce:
  - S256
  revocation: https://app.leemu.io/api/mcp/oauth/revoke
  scopes_ref: scopes/leemu-io-scopes.yml
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  type: oauth2
slug: leemu-io-authentication
source_filename: leemu-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://leemu.io/docs/integrations\ndocs: https://leemu.io/docs/integrations\nschemes:\n- name: bearerToken\n  type: http\n  scheme: bearer\n  applies_to: Public API v1 (https://api.leemu.io)\n  description: Token-based auth using Bearer tokens. Generate an API token from Settings → API → Generate Token. Include it\n    in the Authorization header.\n  token_endpoint_documented: POST /api/v1/token\n  evidence: https://leemu.io/docs/integrations\n- name: mcpOAuth\n  type: oauth2\n  applies_to: MCP server https://app.leemu.io/api/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.leemu.io/mcp/authorize\n      tokenUrl: https://app.leemu.io/api/mcp/oauth/token\n      refreshUrl: https://app.leemu.io/api/mcp/oauth/token\n  pkce:\n  - S256\n  dynamic_client_registration: https://app.leemu.io/api/mcp/oauth/register\n  revocation: https://app.leemu.io/api/mcp/oauth/revoke\n  token_endpoint_auth_methods:\n  -\
  \ none\n  - client_secret_post\n  scopes_ref: scopes/leemu-io-scopes.yml\n  evidence:\n  - https://app.leemu.io/.well-known/oauth-authorization-server\n  - https://app.leemu.io/.well-known/oauth-protected-resource\n  - https://leemu.io/docs/mcp\nnote: Custom OAuth apps for the REST API are \"Coming Soon\" per the docs.\n"
source_yaml_url: https://artifacts.apis.io/leemu-io/authentication/leemu-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- OKRs
- Goal Management
- Productivity
- MCP
- Artificial Intelligence
- Performance Management
---
