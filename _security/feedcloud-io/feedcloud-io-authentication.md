---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Feed Cloud Authentication
name_suffix: Authentication
oauth_flows: []
overview: Feed Cloud declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Feed Cloud
provider_slug: feedcloud-io
scheme_count: 2
schemes:
- authorization_url: https://feedcloud.io/oauth/authorize
  discovery:
  - https://feedcloud.io/.well-known/oauth-protected-resource
  - https://feedcloud.io/.well-known/oauth-authorization-server
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://feedcloud.io
  name: oauth2
  pkce: S256
  registration_url: https://feedcloud.io/oauth/register
  scopes:
  - mcp:use
  - offline_access
  token_endpoint_auth_methods:
  - none
  token_url: https://feedcloud.io/oauth/token
  type: oauth2
- header: 'Authorization: Bearer YOUR_KEY'
  issued_at: Settings -> AI Access (in the app)
  name: personalAccessKey
  revocable: true
  scheme: bearer
  scopes:
  - account:read
  - streams:read
  - streams:write
  - outputs:write
  - team:manage
  - billing:read
  - support:write
  type: http
slug: feedcloud-io-authentication
source_filename: feedcloud-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://feedcloud.io/llms.txt\n- https://feedcloud.io/ai\n- https://feedcloud.io/.well-known/oauth-authorization-server\n- https://feedcloud.io/.well-known/oauth-protected-resource/mcp\ndocs: https://feedcloud.io/ai\nsummary: The Feed Cloud MCP server accepts OAuth 2.1 one-click sign-in (authorization code + PKCE, dynamic client registration, public clients) or a scoped, revocable personal access key sent as Authorization Bearer.\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  issuer: https://feedcloud.io\n  authorization_url: https://feedcloud.io/oauth/authorize\n  token_url: https://feedcloud.io/oauth/token\n  registration_url: https://feedcloud.io/oauth/register\n  grant_types: [authorization_code, refresh_token]\n  token_endpoint_auth_methods: [none]\n  scopes: [mcp:use, offline_access]\n  discovery: [https://feedcloud.io/.well-known/oauth-protected-resource, https://feedcloud.io/.well-known/oauth-authorization-server]\n\
  - name: personalAccessKey\n  type: http\n  scheme: bearer\n  header: 'Authorization: Bearer YOUR_KEY'\n  issued_at: Settings -> AI Access (in the app)\n  scopes: [account:read, streams:read, streams:write, outputs:write, team:manage, billing:read, support:write]\n  revocable: true\n"
source_yaml_url: https://artifacts.apis.io/feedcloud-io/authentication/feedcloud-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- SRT
- Live Streaming
- Broadcast
- Video Distribution
- Streaming
- MCP
- AI Agents
---
