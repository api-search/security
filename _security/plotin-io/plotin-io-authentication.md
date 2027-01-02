---
anonymous_access: false
api_key_in: []
api_specs:
- filename: plotin-io-openapi-generated.yml
  format: yaml
  label: Plotin Video API
  slug: plotin-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plotin-io/openapi/_ae-authored/plotin-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Plotin Authentication
name_suffix: Authentication
oauth_flows: []
overview: Plotin declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Plotin
provider_slug: plotin-io
scheme_count: 2
schemes:
- evidence: https://plotin.io/ui/developers
  header: 'Authorization: Bearer $PLOTIN_KEY'
  key_prefix_documented: plt_
  key_source: Settings → API keys
  name: bearer-api-key
  scheme: bearer
  surfaces:
  - REST https://api.plotin.io/v1
  - MCP https://api.plotin.io/mcp
  type: http
- dynamic_client_registration: https://api.plotin.io/oauth/register
  evidence: https://api.plotin.io/.well-known/oauth-authorization-server
  flows:
    authorizationCode:
      authorizationUrl: https://api.plotin.io/oauth/authorize
      pkce: S256
      scopes:
      - plotin
      tokenUrl: https://api.plotin.io/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  metadata:
  - https://api.plotin.io/.well-known/oauth-authorization-server
  - https://api.plotin.io/.well-known/oauth-protected-resource
  name: oauth2
  revocation: https://api.plotin.io/oauth/revoke
  surfaces:
  - MCP https://api.plotin.io/mcp
  type: oauth2
slug: plotin-io-authentication
source_filename: plotin-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://plotin.io/ui/developers\ndocs: https://plotin.io/ui/developers\nschemes:\n- name: bearer-api-key\n  type: http\n  scheme: bearer\n  surfaces:\n  - REST https://api.plotin.io/v1\n  - MCP https://api.plotin.io/mcp\n  header: 'Authorization: Bearer $PLOTIN_KEY'\n  key_source: Settings → API keys\n  key_prefix_documented: plt_\n  evidence: https://plotin.io/ui/developers\n- name: oauth2\n  type: oauth2\n  surfaces:\n  - MCP https://api.plotin.io/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://api.plotin.io/oauth/authorize\n      tokenUrl: https://api.plotin.io/oauth/token\n      pkce: S256\n      scopes:\n      - plotin\n  dynamic_client_registration: https://api.plotin.io/oauth/register\n  revocation: https://api.plotin.io/oauth/revoke\n  grant_types:\n  - authorization_code\n  - refresh_token\n  metadata:\n  - https://api.plotin.io/.well-known/oauth-authorization-server\n  - https://api.plotin.io/.well-known/oauth-protected-resource\n\
  \  evidence: https://api.plotin.io/.well-known/oauth-authorization-server\nnote: Developers dashboard placeholder shows a key rendered as sk_live_...; the MCP\n  401 message documents keys as plt_...\ndocs_additional:\n- https://plotin.io/mcp\n"
source_yaml_url: https://artifacts.apis.io/plotin-io/authentication/plotin-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Video
- Generative AI
- Advertising
- Marketing
- MCP
- Content Creation
---
