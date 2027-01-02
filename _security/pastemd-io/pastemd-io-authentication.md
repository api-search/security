---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pastemd-io-openapi-generated.yml
  format: yaml
  label: PasteMD REST API
  slug: pastemd-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pastemd-io/openapi/_ae-authored/pastemd-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: PasteMD Authentication
name_suffix: Authentication
oauth_flows: []
overview: PasteMD declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: PasteMD
provider_slug: pastemd-io
scheme_count: 2
schemes:
- applies_to: REST API https://api.pastemd.io/api/v1
  credential: API key issued from dashboard settings
  description: 'Authentication: Bearer token (API key from dashboard settings).'
  name: bearer
  scheme: bearer
  source: https://pastemd.io/llms.txt
  type: http
- applies_to: MCP server https://api.pastemd.io/mcp
  description: Industry-standard OAuth 2.1 with PKCE (MCP page); authorization-code + refresh-token grants, S256 PKCE, public clients (token_endpoint_auth_methods none), dynamic client registration.
  flows:
    authorizationCode:
      authorizationUrl: https://pastemd.io/mcp/authorize
      refreshUrl: https://api.pastemd.io/mcp/token
      scopes:
        mcp:read: read access via MCP (scope name published in OAuth metadata; no description published)
        mcp:write: write access via MCP (scope name published in OAuth metadata; no description published)
      tokenUrl: https://api.pastemd.io/mcp/token
  metadata: https://api.pastemd.io/.well-known/oauth-authorization-server
  name: mcp-oauth
  registration_endpoint: https://api.pastemd.io/mcp/register
  source: https://api.pastemd.io/.well-known/oauth-authorization-server
  type: oauth2
slug: pastemd-io-authentication
source_filename: pastemd-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://pastemd.io/llms.txt\ndocs: https://pastemd.io/mcp\nname: PasteMD authentication\nschemes:\n  - name: bearer\n    type: http\n    scheme: bearer\n    applies_to: REST API https://api.pastemd.io/api/v1\n    description: 'Authentication: Bearer token (API key from dashboard settings).'\n    credential: API key issued from dashboard settings\n    source: https://pastemd.io/llms.txt\n  - name: mcp-oauth\n    type: oauth2\n    applies_to: MCP server https://api.pastemd.io/mcp\n    description: Industry-standard OAuth 2.1 with PKCE (MCP page); authorization-code + refresh-token grants, S256 PKCE, public clients (token_endpoint_auth_methods none), dynamic client registration.\n    flows:\n      authorizationCode:\n        authorizationUrl: https://pastemd.io/mcp/authorize\n        tokenUrl: https://api.pastemd.io/mcp/token\n        refreshUrl: https://api.pastemd.io/mcp/token\n        scopes:\n          mcp:read: read access\
  \ via MCP (scope name published in OAuth metadata; no description published)\n          mcp:write: write access via MCP (scope name published in OAuth metadata; no description published)\n    registration_endpoint: https://api.pastemd.io/mcp/register\n    metadata: https://api.pastemd.io/.well-known/oauth-authorization-server\n    source: https://api.pastemd.io/.well-known/oauth-authorization-server\naccount_login: Web accounts sign in with Google (privacy policy and terms).\n"
source_yaml_url: https://artifacts.apis.io/pastemd-io/authentication/pastemd-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Markdown
- Documents
- Document Sharing
- Collaboration
- MCP
- Artificial Intelligence
- Developer Tools
---
