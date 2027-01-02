---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Fortunest Authentication
name_suffix: Authentication
oauth_flows: []
overview: Fortunest declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Fortunest
provider_slug: fortunest-ai
scheme_count: 2
schemes:
- applies_to:
  - https://app.fortunest.ai/mcp
  - https://app.fortunest.ai/mcp/mini
  bearer_methods:
  - header
  description: 'OAuth 2.1 with PKCE on /mcp and /mcp/mini . Clients register themselves (dynamic client registration): no client ID, secret or token to paste.'
  flows:
    authorizationCode:
      authorizationUrl: https://app.fortunest.ai/authorize
      refreshUrl: https://app.fortunest.ai/token
      scopes:
      - assistant:spend
      - connectors:sync
      - context:read
      - dashboard:control
      - dashboard:read
      - memory:write
      - notes:write
      - portfolio:read
      - portfolio:write
      - settings:write
      - social:read
      - social:write
      tokenUrl: https://app.fortunest.ai/token
  name: oauth2
  pkce: S256
  registration_endpoint: https://app.fortunest.ai/register
  revocation_endpoint: https://app.fortunest.ai/revoke
  token_endpoint_auth_methods:
  - client_secret_post
  - client_secret_basic
  type: oauth2
- applies_to:
  - https://app.fortunest.ai/mcp/demo
  description: 'No authentication on /mcp/demo : it holds nothing of anybody’s.'
  name: none
  type: none
slug: fortunest-ai-authentication
source_filename: fortunest-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://fortunest.ai/docs/mcp.html\n- https://app.fortunest.ai/.well-known/oauth-authorization-server\n- https://app.fortunest.ai/.well-known/oauth-protected-resource/mcp\ndocs: https://fortunest.ai/docs/mcp.html\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to:\n  - https://app.fortunest.ai/mcp\n  - https://app.fortunest.ai/mcp/mini\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.fortunest.ai/authorize\n      tokenUrl: https://app.fortunest.ai/token\n      refreshUrl: https://app.fortunest.ai/token\n      scopes:\n      - assistant:spend\n      - connectors:sync\n      - context:read\n      - dashboard:control\n      - dashboard:read\n      - memory:write\n      - notes:write\n      - portfolio:read\n      - portfolio:write\n      - settings:write\n      - social:read\n      - social:write\n  pkce: S256\n  registration_endpoint: https://app.fortunest.ai/register\n  revocation_endpoint: https://app.fortunest.ai/revoke\n\
  \  token_endpoint_auth_methods:\n  - client_secret_post\n  - client_secret_basic\n  bearer_methods:\n  - header\n  description: 'OAuth 2.1 with PKCE on /mcp and /mcp/mini . Clients register themselves (dynamic client registration):\n    no client ID, secret or token to paste.'\n- name: none\n  type: none\n  applies_to:\n  - https://app.fortunest.ai/mcp/demo\n  description: 'No authentication on /mcp/demo : it holds nothing of anybody’s.'\nsummary:\n  token_lifetime: access tokens last 10 minutes and refresh tokens rotate; each connection is a grant that expires\n    after 30 days\n  revocation: Settings → Assistant → External agents\n"
source_yaml_url: https://artifacts.apis.io/fortunest-ai/authentication/fortunest-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Portfolio Tracking
- Investing
- Personal Finance
- Artificial Intelligence
- MCP
- Cryptocurrency
- Fintech
---
