---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Caybl.ai Authentication
name_suffix: Authentication
oauth_flows: []
overview: Caybl.ai declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Caybl.ai
provider_slug: caybl-ai
scheme_count: 1
schemes:
- applies_to: https://api.caybl.ai/mcp
  dynamic_client_registration: https://api.caybl.ai/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://api.caybl.ai/oauth/authorize
      pkce:
      - S256
      refresh: true
      tokenUrl: https://api.caybl.ai/oauth/token
  issuer: https://api.caybl.ai
  name: Caybl OAuth 2.0
  protected_resource_metadata: https://api.caybl.ai/.well-known/oauth-protected-resource
  scopes_published: false
  token_endpoint_auth_methods:
  - none
  - client_secret_basic
  type: oauth2
slug: caybl-ai-authentication
source_filename: caybl-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: probed\nsource: https://api.caybl.ai/.well-known/oauth-authorization-server\nname: Caybl.ai authentication\ndocs: https://caybl.ai/security\nschemes:\n- type: oauth2\n  name: Caybl OAuth 2.0\n  applies_to: https://api.caybl.ai/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://api.caybl.ai/oauth/authorize\n      tokenUrl: https://api.caybl.ai/oauth/token\n      pkce:\n      - S256\n      refresh: true\n  dynamic_client_registration: https://api.caybl.ai/oauth/register\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_basic\n  issuer: https://api.caybl.ai\n  protected_resource_metadata: https://api.caybl.ai/.well-known/oauth-protected-resource\n  scopes_published: false\n"
source_yaml_url: https://artifacts.apis.io/caybl-ai/authentication/caybl-ai-authentication.yml
summary_line: 1 scheme
tags:
- Analytics
- Artificial Intelligence
- Marketing
- MCP
- Google
---
