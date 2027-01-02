---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: BoardBrief AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: BoardBrief AI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: BoardBrief AI
provider_slug: boardbriefai-io
scheme_count: 1
schemes:
- applies_to: https://mcp.boardbriefai.io/mcp
  authorization_endpoint: https://mcp.boardbriefai.io/oauth/authorize
  bearer_methods:
  - header
  code_challenge_methods:
  - S256
  evidence: https://mcp.boardbriefai.io/.well-known/oauth-authorization-server
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://mcp.boardbriefai.io
  name: oauth2
  response_types:
  - code
  scopes:
  - read
  - write
  token_endpoint: https://mcp.boardbriefai.io/oauth/token
  token_endpoint_auth_methods:
  - client_secret_post
  - client_secret_basic
  token_lifetime: Access tokens expire after 1 hour; refresh tokens expire after 30 days
  type: oauth2
slug: boardbriefai-io-authentication
source_filename: boardbriefai-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://mcp.boardbriefai.io/.well-known/oauth-authorization-server\n- https://mcp.boardbriefai.io/.well-known/oauth-protected-resource\n- https://boardbriefai.io/privacy\ndocs: https://boardbriefai.io/privacy\nsummary: The BoardBrief AI MCP connector is protected by the provider's own OAuth 2.0 authorization server (authorization code + refresh token, PKCE S256 required); bearer tokens are sent in the Authorization header. The web application uses email + password accounts.\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://mcp.boardbriefai.io/mcp\n  issuer: https://mcp.boardbriefai.io\n  authorization_endpoint: https://mcp.boardbriefai.io/oauth/authorize\n  token_endpoint: https://mcp.boardbriefai.io/oauth/token\n  grant_types: [authorization_code, refresh_token]\n  response_types: [code]\n  code_challenge_methods: [S256]\n  token_endpoint_auth_methods: [client_secret_post, client_secret_basic]\n  bearer_methods:\
  \ [header]\n  scopes: [read, write]\n  token_lifetime: Access tokens expire after 1 hour; refresh tokens expire after 30 days\n  evidence: https://mcp.boardbriefai.io/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/boardbriefai-io/authentication/boardbriefai-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Private Equity
- Board Reporting
- Presentations
- Artificial Intelligence
- MCP
- Governance
---
