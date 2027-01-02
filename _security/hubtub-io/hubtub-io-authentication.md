---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: HubTub Authentication
name_suffix: Authentication
oauth_flows: []
overview: HubTub declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: HubTub
provider_slug: hubtub-io
scheme_count: 1
schemes:
- applies_to: HubTub Pulse MCP server (https://app.hubtub.io/api/mcp)
  bearer_methods:
  - header
  description: OAuth 2.1 authorization code with PKCE; the user signs in to HubTub with Google and approves each assistant on a HubTub page. Access tokens last an hour.
  discovery:
  - https://hubtub.io/.well-known/oauth-authorization-server
  - https://app.hubtub.io/.well-known/oauth-protected-resource/api/mcp
  dynamic_client_registration: https://app.hubtub.io/api/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://app.hubtub.io/api/oauth/authorize
      refreshUrl: https://app.hubtub.io/api/oauth/token
      scopes:
        pulse:read: Read the Pulse reports of channels the user connected (or shared with AI access allowed)
      tokenUrl: https://app.hubtub.io/api/oauth/token
  name: oauth2
  pkce: S256
  revocation_endpoint: https://app.hubtub.io/api/oauth/revoke
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  type: oauth2
slug: hubtub-io-authentication
source_filename: hubtub-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://hubtub.io/pulse/ai\ndocs: https://hubtub.io/pulse/ai\nname: HubTub authentication\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: HubTub Pulse MCP server (https://app.hubtub.io/api/mcp)\n  description: OAuth 2.1 authorization code with PKCE; the user signs in to HubTub with Google and approves each assistant on a HubTub page. Access tokens last an hour.\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.hubtub.io/api/oauth/authorize\n      tokenUrl: https://app.hubtub.io/api/oauth/token\n      refreshUrl: https://app.hubtub.io/api/oauth/token\n      scopes:\n        pulse:read: Read the Pulse reports of channels the user connected (or shared with AI access allowed)\n  pkce: S256\n  dynamic_client_registration: https://app.hubtub.io/api/oauth/register\n  revocation_endpoint: https://app.hubtub.io/api/oauth/revoke\n  token_endpoint_auth_methods: [none, client_secret_post, client_secret_basic]\n\
  \  bearer_methods: [header]\n  discovery:\n  - https://hubtub.io/.well-known/oauth-authorization-server\n  - https://app.hubtub.io/.well-known/oauth-protected-resource/api/mcp\napi_keys: none\nnote: No API keys; the docs state \"No API keys, no Google Cloud project, nothing to install.\"\n"
source_yaml_url: https://artifacts.apis.io/hubtub-io/authentication/hubtub-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- YouTube
- Creator Economy
- Analytics
- MCP
- Multi-Channel Network
- Payouts
- Content ID
---
