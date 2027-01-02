---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: MotionTransfer.net Authentication
name_suffix: Authentication
oauth_flows: []
overview: MotionTransfer.net declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: MotionTransfer.net
provider_slug: motiontransfer-net
scheme_count: 1
schemes:
- authorization_url: https://motiontransfer.net/api/auth/mcp/authorize
  client_registration:
  - client-id-metadata-document
  - dynamic-client-registration
  evidence: https://motiontransfer.net/.well-known/oauth-authorization-server (HTTP 200, probed 2026-12-24)
  flow: authorization_code
  pkce: S256
  refresh: true
  registration_endpoint: https://motiontransfer.net/api/auth/mcp/register
  revocation_endpoint: https://motiontransfer.net/api/auth/mcp/revoke
  surface: https://motiontransfer.net/mcp
  token_audience: https://motiontransfer.net/mcp
  token_url: https://motiontransfer.net/api/auth/mcp/token
  type: oauth2
slug: motiontransfer-net-authentication
source_filename: motiontransfer-net-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: MotionTransfer.net authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://motiontransfer.net/mcp-server\ndocs: https://motiontransfer.net/mcp-server\nschemes:\n- type: oauth2\n  flow: authorization_code\n  pkce: S256\n  surface: https://motiontransfer.net/mcp\n  authorization_url: https://motiontransfer.net/api/auth/mcp/authorize\n  token_url: https://motiontransfer.net/api/auth/mcp/token\n  registration_endpoint: https://motiontransfer.net/api/auth/mcp/register\n  revocation_endpoint: https://motiontransfer.net/api/auth/mcp/revoke\n  client_registration:\n  - client-id-metadata-document\n  - dynamic-client-registration\n  token_audience: https://motiontransfer.net/mcp\n  refresh: true\n  evidence: https://motiontransfer.net/.well-known/oauth-authorization-server (HTTP 200, probed 2026-12-24)\nsummary: OAuth only (authorization code + PKCE, dynamic or metadata-document client registration); tokens are valid\n  only for https://motiontransfer.net/mcp\
  \ and can be revoked in Settings. The docs state there are no API keys to\n  create.\n"
source_yaml_url: https://artifacts.apis.io/motiontransfer-net/authentication/motiontransfer-net-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Video Generation
- Motion Transfer
- Image Generation
- MCP
- Generative AI
---
