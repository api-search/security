---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Pluto.markets Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pluto.markets declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Pluto.markets
provider_slug: plutomarkets
scheme_count: 1
schemes:
- applies_to: https://mcp.prod.pluto.markets/mcp
  authorization_endpoint: https://mcp.prod.pluto.markets/oauth/authorize
  bearer_methods:
  - header
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://mcp.prod.pluto.markets
  name: pluto-mcp-oauth
  note: Endpoints read from published metadata only; none of them were called.
  pkce:
  - S256
  registration_endpoint: https://mcp.prod.pluto.markets/oauth/register
  response_types:
  - code
  revocation_endpoint: https://mcp.prod.pluto.markets/oauth/revoke
  scopes:
  - mcp:read
  - mcp:trade
  token_endpoint: https://mcp.prod.pluto.markets/oauth/token
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: plutomarkets-authentication
source_filename: plutomarkets-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: https://mcp.prod.pluto.markets/.well-known/oauth-authorization-server\ndocs: https://pluto.markets/produkter/mcp\nsummary: >-\n  The only public machine surface, the Pluto MCP server, is protected by OAuth 2 authorization\n  code with PKCE (S256) and dynamic client registration; clients are public (token endpoint auth\n  method none). End users sign in with their Pluto account (MitID) and approve the connection.\nschemes:\n- name: pluto-mcp-oauth\n  type: oauth2\n  applies_to: https://mcp.prod.pluto.markets/mcp\n  issuer: https://mcp.prod.pluto.markets\n  authorization_endpoint: https://mcp.prod.pluto.markets/oauth/authorize\n  token_endpoint: https://mcp.prod.pluto.markets/oauth/token\n  revocation_endpoint: https://mcp.prod.pluto.markets/oauth/revoke\n  registration_endpoint: https://mcp.prod.pluto.markets/oauth/register\n  grant_types: [authorization_code, refresh_token]\n  response_types: [code]\n  pkce: [S256]\n  token_endpoint_auth_methods:\
  \ [none]\n  bearer_methods: [header]\n  scopes: [mcp:read, mcp:trade]\n  note: Endpoints read from published metadata only; none of them were called.\n"
source_yaml_url: https://artifacts.apis.io/plutomarkets/authentication/plutomarkets-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Investing
- Brokerage
- Stocks
- ETFs
- Cryptocurrency
- Fintech
- MCP
- Denmark
- Agentic Investing
---
